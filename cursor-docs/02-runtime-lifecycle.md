# 02 - Runtime Lifecycle

## End-to-end flow at runtime

This section walks through exactly what happens from process start to steady-state relay.

## 1) Process startup (`main.py`, module scope + `__main__`)

At import/startup time:

1. `config.json` is loaded from executable/script directory (`get_exe_dir()`).
2. Key config values are extracted:
   - listener address/port,
   - remote connect IP/port,
   - fake SNI string.
3. `INTERFACE_IPV4` is auto-detected by attempting UDP connect to `CONNECT_IP:53` and reading local socket address.
4. Runtime constants are set:
   - `DATA_MODE = "tls"`
   - `BYPASS_METHOD = "wrong_seq"`
5. Shared map is initialized:
   - `fake_injective_connections: dict[tuple, FakeInjectiveConnection] = {}`

Then in `if __name__ == "__main__":`

6. WinDivert filter string is built for traffic between local interface IP and configured connect IP.
7. `FakeTcpInjector` is created with that filter and shared connection map.
8. Packet interception starts on a daemon thread (`fake_tcp_injector.run`).
9. Async listener loop starts via `asyncio.run(main())`.

## 2) Listener accept loop (`async def main()`)

`main()` creates a non-blocking TCP socket that:

- binds to `LISTEN_HOST:LISTEN_PORT`,
- enables keepalive options,
- listens forever.

For each accepted inbound socket:

1. sets non-blocking and keepalive options,
2. schedules `asyncio.create_task(handle(incoming_sock, addr))`.

Each client is handled independently in its own task.

## 3) Per-connection setup (`async def handle(...)`)

Inside `handle`:

1. A fake TLS ClientHello payload is generated if `DATA_MODE == "tls"`:
   - random 32-byte `rnd`,
   - random 32-byte `sess_id`,
   - random 32-byte `key_share`,
   - target SNI from config (`FAKE_SNI`).
2. Outgoing TCP socket is created, non-blocking, bound to `INTERFACE_IPV4` and ephemeral port.
3. `FakeInjectiveConnection` is instantiated with:
   - outgoing socket + 4-tuple identity,
   - generated fake payload,
   - bypass method (`wrong_seq`),
   - peer socket (incoming client socket).
4. This connection object is inserted into global `fake_injective_connections`.
5. Async connect is attempted to `(CONNECT_IP, CONNECT_PORT)`.
   - On connect failure: cleanup map entry + close sockets + return.

## 4) Handshake manipulation window

After outgoing connect, `handle` waits for packet-thread feedback:

- For `wrong_seq`, it awaits `fake_injective_conn.t2a_event` with 2-second timeout.
- Expected success message: `t2a_msg == "fake_data_ack_recv"`.
- Any other message/timeouts/exceptions trigger cleanup and close.

If success:

1. monitoring is disabled (`monitor = False`),
2. map entry is removed,
3. control transitions to plain relay mode.

## 5) Relay mode (`relay_main_loop`)

Two loop tasks are used for full-duplex forwarding:

- Task A: outbound -> inbound
- Task B: inbound -> outbound

Each loop:

1. receives bytes from source socket (`loop.sock_recv`),
2. optional prefix injection once (`first_prefix_data`, currently unused with `b""`),
3. forwards to destination socket (`loop.sock_sendall`),
4. on any error/EOF:
   - closes both sockets,
   - cancels peer relay task,
   - exits.

## Packet-thread state machine (`FakeTcpInjector`)

The packet injector runs in blocking mode in its own thread (`injecter.TcpInjector.run`):

1. recv packet from WinDivert,
2. classify as inbound/outbound,
3. derive connection tuple key,
4. if connection tracked and `monitor=True`, validate packet against expected state machine.

### Outbound expectations (`on_outbound_packet`)

Expected sequence:

1. SYN (no ACK, no payload)
   - capture/verify `syn_seq`
   - reinject packet unchanged
2. ACK after SYN-ACK (no payload)
   - validate seq/ack against captured values
   - reinject packet unchanged
   - schedule tiny-delay thread (`fake_send_thread`) to send fake payload

### Fake send (`fake_send_thread`)

After ~1ms sleep and lock acquisition:

1. clone/mutate packet fields:
   - set PSH,
   - set payload to fake TLS data,
   - adjust IPv4 ID,
   - for `wrong_seq`: set `seq_num = syn_seq + 1 - len(payload)` modulo 32-bit.
2. send packet with recalculation (`self.w.send(packet, True)`).
3. mark `fake_sent = True`.

### Inbound expectations (`on_inbound_packet`)

Expected inbound packets:

1. SYN-ACK (no payload):
   - validate ACK equals `syn_seq + 1`,
   - record `syn_ack_seq`,
   - reinject unchanged.
2. Pure ACK after fake send (no payload):
   - validate seq equals `syn_ack_seq + 1`,
   - validate ack equals `syn_seq + 1`,
   - on success:
     - `monitor = False`,
     - `t2a_msg = "fake_data_ack_recv"`,
     - set asyncio event thread-safely.

Unexpected packet at any stage:

- closes both sockets,
- marks connection failed (`t2a_msg = "unexpected_close"`),
- signals event,
- reinjects packet unchanged.

## Cleanup behavior

Cleanup can occur from:

- outbound connect failure,
- packet-thread unexpected packet,
- handshake wait timeout,
- relay I/O error/EOF.

Typical cleanup actions:

- disable monitor flag,
- remove tracked connection from dict,
- close incoming/outgoing sockets,
- cancel paired relay task when relevant.

## Concurrency model summary

- **Asyncio tasks**: listener + per-client handlers + relay loops.
- **Threading**:
  - one daemon thread for WinDivert packet loop,
  - transient daemon thread(s) for delayed fake packet send per connection.
- **Synchronization**:
  - per-connection `thread_lock`,
  - thread-safe event signaling via `call_soon_threadsafe`.
