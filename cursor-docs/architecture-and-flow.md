# Architecture and runtime flow

## Architectural summary

The project combines two different execution models:

- **asyncio-based socket I/O** for accepting clients and relaying traffic, and
- **thread-based packet interception** for observing and injecting TCP packets.

Those two halves communicate through shared connection objects stored in a
global dictionary and synchronized with thread locks plus an `asyncio.Event`.

In practical terms:

1. the asyncio side creates and owns sockets,
2. the packet interceptor watches raw packets related to those sockets,
3. the interceptor updates connection state and injects a crafted packet, and
4. the asyncio side waits for a signal that the injection step completed.

## Major components

### `main.py`

This is the runtime entry point and the highest-level coordinator.

Its responsibilities are:

- load config from `config.json`,
- derive the outbound interface IPv4 address,
- hold the global `fake_injective_connections` registry,
- start the packet injector thread,
- run the TCP listener,
- create one outbound socket per accepted client,
- wait for the bypass handshake step to finish, and
- relay bytes after setup.

### `monitor_connection.py`

This defines `MonitorConnection`, the base state holder for a monitored TCP
flow. It keeps:

- source and destination IP/port,
- an `id` tuple used as the dictionary key,
- the tracked handshake sequence numbers,
- a thread lock, and
- the underlying socket reference.

### `fake_tcp.py`

This contains the specialization that adds the fake TLS payload workflow.

- `FakeInjectiveConnection` extends `MonitorConnection` with:
  - `fake_data`,
  - booleans like `sch_fake_sent` and `fake_sent`,
  - an `asyncio.Event` for thread-to-async notification,
  - the bypass method name, and
  - a reference to the peer socket.

- `FakeTcpInjector` extends `TcpInjector` and implements:
  - matching packets to a connection object,
  - validating expected handshake transitions,
  - injecting the fake packet, and
  - notifying the asyncio task when the expected inbound ACK arrives.

### `injecter.py`

This file contains the abstract `TcpInjector` wrapper around `pydivert`.

It is intentionally small:

- create `WinDivert` with a caller-provided filter,
- repeatedly `recv()` packets,
- hand each packet to `inject()`.

The actual protocol logic is delegated to subclasses such as
`FakeTcpInjector`.

### `utils/packet_templates.py`

This file provides packet payload builders, especially `ClientHelloMaker`.

Instead of constructing TLS by using a general TLS library, the code uses a
fixed binary template and replaces selected variable sections:

- random bytes,
- session ID,
- SNI extension contents, and
- key-share bytes.

That makes the implementation compact, but it also means the TLS structure is
very template-driven and not flexible in a general sense.

### `utils/network_tools.py`

This provides utility functions for discovering which local address the OS would
use to reach a given remote address. The IPv4 function is actively used.

## Startup sequence

The program begins in the `if __name__ == "__main__":` block in `main.py`.

### Step 1: load configuration

At import time, `main.py`:

- determines the executable/script directory,
- builds a path to `config.json`,
- opens and parses the JSON config,
- extracts `LISTEN_HOST`, `LISTEN_PORT`, `CONNECT_IP`, `CONNECT_PORT`, and
  `FAKE_SNI`.

`FAKE_SNI` is immediately encoded to bytes because it is inserted directly into
the TLS ClientHello template.

### Step 2: determine the local outbound IPv4

`INTERFACE_IPV4 = get_default_interface_ipv4(CONNECT_IP)` determines which
source IP the OS would use to reach the configured upstream.

This matters because the packet filter and the outbound socket binding are both
based on that address.

### Step 3: build a WinDivert filter

The code constructs a filter string that matches TCP packets where:

- source is local interface IP and destination is `CONNECT_IP`, or
- source is `CONNECT_IP` and destination is local interface IP.

That narrows interception to one upstream destination pair rather than all TCP
traffic on the machine.

### Step 4: start the injector thread

`FakeTcpInjector.run()` is launched on a daemon thread.

Inside `run()`:

- the WinDivert handle is opened,
- packets are received in an infinite loop,
- each packet is passed into the subclass's `inject()` method.

### Step 5: start the asyncio TCP server loop

Finally, `asyncio.run(main())` starts the listener loop.

`main()`:

- creates a TCP listening socket,
- sets keepalive-related options,
- binds to `LISTEN_HOST:LISTEN_PORT`,
- listens forever,
- accepts clients asynchronously,
- spawns `handle()` as a task for each client.

## Per-connection flow

The most important logic lives in `handle()` in `main.py`.

### Step 1: create fake TLS payload

The current active mode is hard-coded as:

- `DATA_MODE = "tls"`
- `BYPASS_METHOD = "wrong_seq"`

So `handle()` always calls:

- `ClientHelloMaker.get_client_hello_with(...)`

It passes four variable pieces:

- 32 random bytes for the ClientHello random,
- 32 random bytes for the session ID,
- `FAKE_SNI`,
- 32 random bytes for key share.

This produces the payload later injected by the packet interceptor.

### Step 2: open and prepare outbound socket

`handle()` creates a non-blocking TCP socket and:

- binds it to `(INTERFACE_IPV4, 0)` so the source interface is explicit,
- enables TCP keepalive,
- connects it to `CONNECT_IP:CONNECT_PORT`.

Before the connect completes, the code creates a `FakeInjectiveConnection`
object and stores it in the global `fake_injective_connections` dictionary.

That registration is what allows the packet interceptor thread to associate raw
packets with the logical connection being established.

### Step 3: wait for the injection path

After the outbound connect, the asyncio task waits up to two seconds for:

- `fake_injective_conn.t2a_event`

The event is set by the injector thread after it has observed the expected ACK
for the injected fake payload.

If the event never arrives, or an unexpected packet pattern occurs, the code:

- disables monitoring,
- removes the connection from the global map,
- closes both sockets,
- returns without starting relay.

### Step 4: stop monitoring and begin relay

Once the event reports `fake_data_ack_recv`, `handle()`:

- disables monitoring,
- removes the connection from the global map,
- starts two relay directions.

One relay task copies outbound-to-inbound, and the current coroutine copies
inbound-to-outbound.

The relay loop is straightforward:

- `sock_recv`,
- prepend optional prefix bytes if needed,
- `sock_sendall`,
- on failure close both sockets and cancel the peer task.

## Handshake interception logic

The key TCP-state logic lives in `FakeTcpInjector`.

## Packet matching

`inject()` identifies a connection by a tuple of:

- source IP,
- source port,
- destination IP,
- destination port.

The tuple order differs for inbound vs outbound packets so that both directions
resolve to the same stored connection identity.

If no matching connection exists, the packet is simply re-injected without
modification.

## Outbound handshake expectations

`on_outbound_packet()` handles packets sent from the local machine to the
upstream destination.

### Outbound SYN

Expected first packet:

- SYN set,
- ACK/RST/FIN clear,
- empty payload.

The code records `connection.syn_seq` from this packet and forwards it.

### Outbound ACK after SYN-ACK

Expected next relevant packet:

- ACK set,
- SYN/RST/FIN clear,
- empty payload.

The code validates:

- sequence number equals `syn_seq + 1`,
- acknowledgment number equals `syn_ack_seq + 1`.

If valid:

- it forwards the ACK,
- marks `sch_fake_sent = True`,
- spawns a short-delay thread that calls `fake_send_thread(...)`.

## Fake packet injection

`fake_send_thread()` does the actual packet mutation and injection.

It:

- sleeps briefly (`0.001` seconds),
- checks the connection is still being monitored,
- sets the PSH flag,
- increases the IP packet length,
- replaces the TCP payload with `connection.fake_data`,
- increments IPv4 identification if IPv4 is in use,
- applies the `wrong_seq` sequence-number modification,
- sends the packet via WinDivert.

For `wrong_seq`, it sets:

- `packet.tcp.seq_num = syn_seq + 1 - len(payload)` modulo 32 bits

This is the central bypass technique implemented by the repository.

## Inbound packet expectations

`on_inbound_packet()` handles traffic coming back from the upstream destination.

### SYN-ACK

When it sees an inbound SYN-ACK, it verifies:

- `ack_num == syn_seq + 1`

If valid, it stores `connection.syn_ack_seq` and forwards the packet.

### ACK after fake data

After fake data has been sent, it expects an inbound ACK with:

- sequence number equal to `syn_ack_seq + 1`,
- acknowledgment number equal to `syn_seq + 1`.

If valid:

- monitoring is disabled,
- `t2a_msg` is set to `"fake_data_ack_recv"`,
- the asyncio event is set thread-safely.

That event is the green light for the main connection handler to proceed.

## Error handling model

The project mostly uses a strict packet expectation model.

If a packet arrives that does not match the expected handshake pattern:

- both sockets are closed,
- monitoring is disabled,
- the event is set with `"unexpected_close"` when relevant,
- the packet is re-sent unmodified in some cases,
- and the connection setup path aborts.

This makes the code easy to follow, but it also means the implementation is not
very tolerant of handshake variation or timing edge cases.

## Data structures and synchronization

The main shared structure is:

- `fake_injective_connections: dict[tuple, FakeInjectiveConnection]`

This is written by the asyncio connection handler and read by the packet
interceptor thread.

Synchronization is done per connection using:

- `threading.Lock` in `MonitorConnection`,
- `asyncio.Event` in `FakeInjectiveConnection`,
- `call_soon_threadsafe(...)` to notify the asyncio loop from the injector
  thread.

This hybrid design is simple and effective for a small codebase, but it assumes
careful discipline around connection lifecycle and dictionary cleanup.

## Inactive and partial features

There are several commented-out blocks in `main.py` that suggest earlier or
planned capabilities:

- parsing a VLESS protocol request,
- supporting hostname / IPv6 path decisions,
- mapping UUIDs to behavior,
- forwarding early data.

Because these sections are commented out, they do not participate in the
current runtime behavior. Any documentation of current behavior should treat
them as hints of future or abandoned design, not active features.
