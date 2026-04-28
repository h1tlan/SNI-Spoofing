# Architecture and runtime flow

## Components

The program has two cooperating execution paths:

1. **Async TCP proxy path**
   - Runs in the main `asyncio` event loop.
   - Accepts clients on `LISTEN_HOST:LISTEN_PORT`.
   - Creates one outbound TCP connection per accepted inbound connection.
   - Waits for packet-monitor confirmation that the fake TLS payload has been acknowledged.
   - Relays application bytes in both directions after the injection phase.

2. **Packet interception/injection path**
   - Runs in a daemon thread through `FakeTcpInjector.run()`.
   - Uses `pydivert.WinDivert` with a TCP/IP filter limited to traffic between the local interface IP and configured remote IP.
   - Tracks TCP handshake packets for outbound connections known to `fake_injective_connections`.
   - Re-injects normal packets and, at the chosen moment, sends an additional forged packet with fake TLS ClientHello bytes.

These paths share connection state through the global dictionary in `main.py`:

```python
fake_injective_connections: dict[tuple, FakeInjectiveConnection] = {}
```

The dictionary key is a four-tuple:

```text
(source_ip, source_port, destination_ip, destination_port)
```

For an outbound connection, this is:

```text
(INTERFACE_IPV4, ephemeral_source_port, CONNECT_IP, CONNECT_PORT)
```

## Startup sequence

When `main.py` is executed:

1. `config.json` is loaded from the script/executable directory.
2. Configuration values are assigned:
   - `LISTEN_HOST`
   - `LISTEN_PORT`
   - `CONNECT_IP`
   - `CONNECT_PORT`
   - `FAKE_SNI`
3. `get_default_interface_ipv4(CONNECT_IP)` determines the local IPv4 address used to reach `CONNECT_IP`.
4. A WinDivert filter string is built:

   ```text
   tcp and (
     (ip.SrcAddr == INTERFACE_IPV4 and ip.DstAddr == CONNECT_IP)
     or
     (ip.SrcAddr == CONNECT_IP and ip.DstAddr == INTERFACE_IPV4)
   )
   ```

5. `FakeTcpInjector` is started in a daemon thread.
6. The async server starts listening on the configured host and port.

## Per-connection sequence

For each accepted client socket:

1. `handle()` builds a fake TLS ClientHello:

   ```python
   fake_data = ClientHelloMaker.get_client_hello_with(
       os.urandom(32),
       os.urandom(32),
       FAKE_SNI,
       os.urandom(32),
   )
   ```

   The random values fill the ClientHello random, session ID, and key share fields.

2. An outbound non-blocking TCP socket is created and bound to `INTERFACE_IPV4` with an ephemeral port.

3. A `FakeInjectiveConnection` object is created with:
   - outbound socket
   - local IP
   - remote IP
   - local source port
   - remote destination port
   - fake TLS bytes
   - bypass method (`wrong_seq`)
   - peer inbound socket

4. The connection object is inserted into `fake_injective_connections`.

5. The async path calls `loop.sock_connect()` to start the real TCP connection to `CONNECT_IP:CONNECT_PORT`.

6. The WinDivert thread sees the packets for this connection and drives the low-level state machine.

7. For the active `wrong_seq` method, `handle()` waits up to 2 seconds for `fake_injective_conn.t2a_event`.

8. If the fake data acknowledgement condition is observed, the connection is removed from monitoring and normal bidirectional relay begins.

9. If the condition is not observed or an unexpected packet appears, both sockets are closed and the connection is removed from the monitor dictionary.

## Packet-level state machine

The state machine lives mostly in `FakeTcpInjector`.

### Outbound SYN

`on_outbound_packet()` expects the first outbound packet to be a SYN without ACK, RST, FIN, or payload.

Expected properties:

- `packet.tcp.syn == True`
- `packet.tcp.ack == False`
- `len(packet.tcp.payload) == 0`
- `packet.tcp.ack_num == 0`

The injector records:

```python
connection.syn_seq = packet.tcp.seq_num
```

Then it forwards the packet normally:

```python
self.w.send(packet, False)
```

### Inbound SYN-ACK

`on_inbound_packet()` expects an inbound SYN-ACK with no payload.

It validates:

- the inbound ACK equals `connection.syn_seq + 1`
- the inbound sequence is stable if already observed

It records:

```python
connection.syn_ack_seq = packet.tcp.seq_num
```

Then it forwards the packet normally.

### Outbound ACK

After SYN and SYN-ACK, the injector expects the normal outbound ACK completing the TCP three-way handshake.

It validates:

- outbound sequence equals `connection.syn_seq + 1`
- outbound ACK equals `connection.syn_ack_seq + 1`

It forwards the ACK, marks a fake-send as scheduled, and starts a daemon thread:

```python
threading.Thread(
    target=self.fake_send_thread,
    args=(packet, connection),
    daemon=True,
).start()
```

### Fake send

`fake_send_thread()` sleeps briefly, then mutates a copy/reference of the outbound ACK packet into a PSH packet containing the fake ClientHello:

```python
packet.tcp.psh = True
packet.ip.packet_len = packet.ip.packet_len + len(connection.fake_data)
packet.tcp.payload = connection.fake_data
```

For the active `wrong_seq` method, it sets:

```python
packet.tcp.seq_num = (
    connection.syn_seq + 1 - len(packet.tcp.payload)
) & 0xffffffff
```

That makes the fake payload use a deliberately shifted sequence number. The intent is that some middleboxes may inspect or react to the injected payload while the real remote TCP endpoint treats it differently because it does not match the expected stream position.

The packet is sent with recalculation enabled:

```python
self.w.send(packet, True)
```

### Inbound ACK after fake packet

When an inbound pure ACK appears after fake injection, `on_inbound_packet()` validates:

- inbound sequence equals `connection.syn_ack_seq + 1`
- inbound ACK still equals `connection.syn_seq + 1`

If those checks pass, it treats the fake injection phase as complete:

```python
connection.monitor = False
connection.t2a_msg = "fake_data_ack_recv"
connection.running_loop.call_soon_threadsafe(connection.t2a_event.set)
```

The async connection handler then stops monitoring that flow and begins normal socket relay.

## Byte relay

After the injection phase, `handle()` starts two relay loops:

```python
oti_task = asyncio.create_task(
    relay_main_loop(outgoing_sock, incoming_sock, asyncio.current_task(), b"")
)
await relay_main_loop(incoming_sock, outgoing_sock, oti_task, b"")
```

One loop copies bytes from outbound remote socket to inbound client socket. The other copies bytes from inbound client socket to outbound remote socket.

If either side closes or raises an exception:

- both sockets are closed
- the peer task is cancelled
- the connection handler returns

## Threading and synchronization

The design mixes:

- the `asyncio` event loop for socket I/O
- a daemon WinDivert thread for packet interception
- short-lived daemon fake-send threads

Each `MonitorConnection` owns a `threading.Lock` used by `FakeTcpInjector.inject()` and `fake_send_thread()` to serialize packet-state changes for that connection.

Events are passed from the packet thread back to the async loop with:

```python
connection.running_loop.call_soon_threadsafe(connection.t2a_event.set)
```

This is important because `asyncio.Event` must be set from the owning event loop thread.

## Data flow diagram

```text
Client application
      |
      | TCP to LISTEN_HOST:LISTEN_PORT
      v
main.py asyncio listener
      |
      | creates outbound socket
      v
Remote CONNECT_IP:CONNECT_PORT

In parallel:

Outbound/inbound TCP packets for the remote flow
      |
      v
WinDivert filter
      |
      v
FakeTcpInjector
      |
      +--> forwards normal SYN / SYN-ACK / ACK packets
      |
      +--> injects fake TLS ClientHello packet
      |
      +--> signals asyncio handler when fake injection phase completes
```
