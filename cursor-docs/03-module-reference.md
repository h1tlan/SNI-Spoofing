# 03 - Module Reference

## `main.py`

### Responsibility

`main.py` is the orchestration layer. It loads configuration, initializes packet injection, accepts local client connections, coordinates per-connection bypass handshake behavior, then relays traffic.

### Key globals/constants

- `LISTEN_HOST`, `LISTEN_PORT`: local listener endpoint.
- `CONNECT_IP`, `CONNECT_PORT`: remote destination endpoint.
- `FAKE_SNI`: configured fake SNI bytes.
- `INTERFACE_IPV4`: locally detected source interface IP.
- `DATA_MODE`: currently hard-coded `"tls"`.
- `BYPASS_METHOD`: currently hard-coded `"wrong_seq"`.
- `fake_injective_connections`: shared map used by async and packet thread.

### Functions

#### `get_exe_dir()`

Resolves directory containing either:

- PyInstaller executable (`sys.frozen` path), or
- normal script file.

This allows `config.json` lookup relative to the binary/script location.

#### `async relay_main_loop(sock_1, sock_2, peer_task, first_prefix_data)`

Generic one-direction relay loop:

- receive from `sock_1`,
- prepend `first_prefix_data` once (if provided),
- send to `sock_2`.

On any exception/EOF, both sockets are closed and peer task cancelled.

#### `async handle(incoming_sock, incoming_remote_addr)`

Per-client connection lifecycle:

1. Build fake TLS data via `ClientHelloMaker`.
2. Create/bind/configure outbound socket.
3. Create/register `FakeInjectiveConnection`.
4. Connect outbound socket.
5. Wait for packet-thread success event.
6. If successful, disable monitoring/remove map entry.
7. Start bidirectional relay loops.

Large commented sections indicate planned VLESS parsing and multi-mode behavior, but they are currently inactive.

#### `async main()`

Listener lifecycle:

- creates non-blocking listening socket with keepalive tuning,
- accepts clients forever,
- spawns `handle` task per connection.

### `__main__` block

- Builds WinDivert filter string targeting configured IP pair.
- Starts `FakeTcpInjector` in a daemon thread.
- Prints informational text and donation links.
- Runs asyncio listener loop.

---

## `fake_tcp.py`

### Responsibility

Contains connection-specific packet injection logic and handshake validation state machine.

### `FakeInjectiveConnection(MonitorConnection)`

Extends base metadata with injection-specific state:

- `fake_data`: bytes to inject.
- `sch_fake_sent`: whether fake-send thread has been scheduled.
- `fake_sent`: whether fake packet actually sent.
- `t2a_event`: asyncio event for thread-to-async signaling.
- `t2a_msg`: result channel (`"fake_data_ack_recv"` / `"unexpected_close"`).
- `bypass_method`: method selector (`"wrong_seq"`).
- `peer_sock`: inbound socket paired with outbound sock.
- `running_loop`: event loop for thread-safe notifications.

### `FakeTcpInjector(TcpInjector)`

Uses WinDivert receive loop inherited from `TcpInjector`, and implements packet handling pipeline.

#### `fake_send_thread(packet, connection)`

Sends mutated version of outbound ACK packet with fake payload. For `wrong_seq`, it intentionally rewrites sequence number to:

`syn_seq + 1 - len(fake_payload)` (modulo 32-bit).

#### `on_unexpected_packet(packet, connection, info_m)`

Failure path:

- logs reason,
- closes both sockets,
- disables monitoring,
- signals async side (`unexpected_close`),
- forwards packet unchanged.

#### `on_inbound_packet(packet, connection)`

Validates inbound state transitions:

- SYN-ACK validation and sequence capture.
- ACK-after-fake validation signaling success.

Any mismatch goes to failure path.

#### `on_outbound_packet(packet, connection)`

Validates outbound state transitions:

- initial SYN validation/capture.
- ACK validation, then schedules fake-send thread.

Any mismatch goes to failure path.

#### `inject(packet)`

Top-level dispatch:

- determines connection tuple by direction,
- if tracked and monitored: process with lock,
- otherwise pass packet through unchanged.

---

## `injecter.py`

### Responsibility

Defines abstract packet injector foundation around WinDivert.

### `TcpInjector(ABC)`

- Initializes `self.w = WinDivert(w_filter)`.
- Requires subclass to implement `inject(packet)`.
- `run()` opens WinDivert handle and loops:
  - receive packet,
  - call subclass `inject`.

This module isolates WinDivert loop boilerplate from specific state machine logic.

---

## `monitor_connection.py`

### Responsibility

Provides basic tracked-connection state shared by monitor/inject classes.

### `MonitorConnection`

Fields:

- `monitor`: active tracking flag.
- `syn_seq`, `syn_ack_seq`: handshake sequence memory.
- `src_ip`, `src_port`, `dst_ip`, `dst_port`.
- `id`: tuple key `(src_ip, src_port, dst_ip, dst_port)`.
- `thread_lock`: per-connection synchronization primitive.
- `sock`: associated outbound socket reference.

---

## `utils/network_tools.py`

### Responsibility

Discovers default local interface addresses by opening UDP sockets to known remote addresses.

### Functions

- `get_default_interface_ipv4(addr="8.8.8.8")`
- `get_default_interface_ipv6(addr="2001:4860:4860::8888")`

Mechanism:

1. create UDP socket,
2. connect to remote,
3. read local bound address via `getsockname()`.

Returns empty string on failure.

---

## `utils/packet_templates.py`

### Responsibility

Encapsulates TLS record/handshake byte templates and helper construction/parsing functions.

### `ClientHelloMaker`

- stores a long static TLS ClientHello template.
- `get_client_hello_with(rnd, sess_id, target_sni, key_share)`:
  - injects dynamic fields into template,
  - adjusts server_name extension and padding lengths.
- parse helpers validate round-trip reconstruction.
- includes utility for TLS ChangeCipherSpec + ApplicationData framing.

### `ServerHelloMaker`

- same concept for server-side hello bytes,
- can construct/parse based on dynamic fields.

In current runtime path, only `ClientHelloMaker.get_client_hello_with(...)` is used by `main.py`.

