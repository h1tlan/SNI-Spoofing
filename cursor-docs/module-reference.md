# Module reference

This document explains each source file in the repository and the important
classes/functions inside it.

## Repository files

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── config.json
├── main.py
├── fake_tcp.py
├── monitor_connection.py
├── injecter.py
└── utils/
    ├── network_tools.py
    └── packet_templates.py
```

## `main.py`

`main.py` is the executable entry point.

### Configuration loading

```python
config_path = os.path.join(get_exe_dir(), 'config.json')
with open(config_path, 'r') as f:
    config = json.load(f)
```

The file uses `get_exe_dir()` so the same code can run either:

- as a normal Python script, where `config.json` is resolved relative to
  `main.py`;
- as a PyInstaller-frozen executable, where `config.json` is resolved relative
  to the executable path.

The module-level constants are initialized immediately at import time:

- `LISTEN_HOST`
- `LISTEN_PORT`
- `FAKE_SNI`
- `CONNECT_IP`
- `CONNECT_PORT`
- `INTERFACE_IPV4`
- `DATA_MODE`
- `BYPASS_METHOD`

`FAKE_SNI` is converted to bytes because the TLS ClientHello builder works with
raw byte strings.

### `get_exe_dir()`

Returns the directory containing the running executable or script.

This is a small packaging helper for deployments that bundle the project into a
standalone executable.

### `fake_injective_connections`

```python
fake_injective_connections: dict[tuple, FakeInjectiveConnection] = {}
```

This process-wide dictionary is the shared registry between:

- the asyncio connection handler in the main thread; and
- the `FakeTcpInjector` running in a background thread.

Each key is a connection tuple:

```text
(source_ip, source_port, destination_ip, destination_port)
```

For outbound packets, the injector derives the key from the outbound packet's
source/destination fields. For inbound packets, it reverses the direction so the
same key is used.

### `relay_main_loop(sock_1, sock_2, peer_task, first_prefix_data)`

This coroutine forwards bytes from `sock_1` to `sock_2`.

Behavior:

1. reads up to `65575` bytes from `sock_1`;
2. optionally prepends `first_prefix_data` once;
3. sends the data to `sock_2`;
4. repeats until EOF or an exception;
5. closes both sockets and cancels the peer relay task on termination.

The relay is used in both directions after fake-data injection has completed.

The current code checks:

```python
sent_len = await loop.sock_sendall(sock_2, data)
if sent_len != len(data):
    raise ValueError("incomplete send")
```

In Python, `loop.sock_sendall()` returns `None` on success. This means the
comparison is always true (`None != len(data)`) and would raise
`ValueError("incomplete send")` after a successful send. That behavior is worth
reviewing if this project is actively maintained.

### `handle(incoming_sock, incoming_remote_addr)`

Handles one accepted local client connection.

Current active flow:

1. Creates a fake TLS ClientHello if `DATA_MODE == "tls"`.
2. Creates a nonblocking outbound TCP socket.
3. Binds the outbound socket to `INTERFACE_IPV4`.
4. Enables TCP keepalive settings.
5. Creates a `FakeInjectiveConnection` containing:
   - socket metadata;
   - fake data;
   - bypass method;
   - peer socket;
   - event used to signal injection completion.
6. Registers the connection in `fake_injective_connections`.
7. Connects to `(CONNECT_IP, CONNECT_PORT)`.
8. Waits up to 2 seconds for the packet injector to report
   `fake_data_ack_recv`.
9. Removes the connection from the monitored registry.
10. Starts bidirectional relay between inbound and outbound sockets.

Large sections are commented out for VLESS protocol parsing and per-client
mapping. Those comments suggest an intended future mode where the local inbound
request would determine target address, fake SNI, data mode, and bypass method.
In the current code, those values are fixed process-wide.

### `main()`

Creates and listens on the local TCP server socket.

Important socket behavior:

- nonblocking socket;
- `SO_REUSEADDR`;
- TCP keepalive enabled;
- accepts connections forever;
- starts one `asyncio` task per connection.

### `if __name__ == "__main__"`

This block starts the full application:

1. Builds a WinDivert filter for TCP packets flowing between
   `INTERFACE_IPV4` and `CONNECT_IP`.
2. Creates a `FakeTcpInjector`.
3. Starts the injector in a daemon thread.
4. Prints donation/project messages.
5. Runs the asyncio server.

## `fake_tcp.py`

This file contains the project-specific packet injection logic.

### `FakeInjectiveConnection`

```python
class FakeInjectiveConnection(MonitorConnection):
```

Extends `MonitorConnection` with injection-specific state.

Fields:

- `fake_data`: crafted bytes to inject.
- `sch_fake_sent`: whether fake sending has been scheduled.
- `fake_sent`: whether fake data has actually been sent.
- `t2a_event`: asyncio event used for thread-to-async notification.
- `t2a_msg`: message associated with the event.
- `bypass_method`: currently expected to be `"wrong_seq"`.
- `peer_sock`: inbound client socket paired with the outbound socket.
- `running_loop`: event loop captured when the object is created.

`t2a` appears to mean "thread to asyncio": the packet injector thread uses
`running_loop.call_soon_threadsafe(...)` to wake the async handler.

### `FakeTcpInjector`

```python
class FakeTcpInjector(TcpInjector):
```

Subclasses `TcpInjector` and implements `inject(packet)`.

#### `fake_send_thread(packet, connection)`

Creates and sends the fake-data TCP packet.

It mutates a packet captured from the real handshake:

- sets TCP PSH;
- increases IP packet length by the fake payload length;
- replaces TCP payload with `connection.fake_data`;
- increments the IPv4 identification field;
- for `wrong_seq`, rewrites the TCP sequence number to:

  ```python
  connection.syn_seq + 1 - len(packet.tcp.payload)
  ```

That sequence number places the payload before the next expected byte from the
real stream. This is the core "wrong sequence" behavior.

#### `on_unexpected_packet(packet, connection, info_m)`

Handles packets that do not match the expected handshake/injection sequence.

It:

- prints diagnostic information;
- closes both sockets;
- disables monitoring;
- sets `t2a_msg` to `"unexpected_close"`;
- notifies the asyncio task;
- forwards the packet normally.

#### `on_inbound_packet(packet, connection)`

Handles packets arriving from the remote endpoint to the local machine.

Expected inbound states:

1. `SYN+ACK` with no payload after outbound SYN.
2. Plain `ACK` with no payload after fake data has been sent.

When the final ACK confirms the expected state, it:

- disables monitoring;
- sets `t2a_msg` to `"fake_data_ack_recv"`;
- wakes the async handler.

Any other inbound packet is considered unexpected.

#### `on_outbound_packet(packet, connection)`

Handles packets leaving the local machine toward the remote endpoint.

Expected outbound states:

1. Initial SYN with no payload.
2. Plain ACK with no payload completing the TCP handshake.

After forwarding the handshake-completing ACK, it marks fake injection as
scheduled and starts `fake_send_thread()` in a daemon thread.

Any outbound packet after fake sending has been scheduled is unexpected while
monitoring is still active.

#### `inject(packet)`

Dispatches each WinDivert packet based on direction.

- Inbound packet key:

  ```text
  (packet.ip.dst_addr, packet.tcp.dst_port, packet.ip.src_addr, packet.tcp.src_port)
  ```

- Outbound packet key:

  ```text
  (packet.ip.src_addr, packet.tcp.src_port, packet.ip.dst_addr, packet.tcp.dst_port)
  ```

If the key is not registered, the packet is immediately forwarded unchanged.

If the key is registered but monitoring has already ended, the packet is also
forwarded unchanged.

Otherwise, the packet is routed to `on_inbound_packet()` or
`on_outbound_packet()` while holding the connection's `thread_lock`.

## `monitor_connection.py`

Defines a simple state container for a monitored TCP connection.

### `MonitorConnection`

Fields:

- `monitor`: whether packet-level monitoring is active.
- `syn_seq`: outbound SYN sequence number, initialized to `-1`.
- `syn_ack_seq`: inbound SYN-ACK sequence number, initialized to `-1`.
- `src_ip`
- `dst_ip`
- `src_port`
- `dst_port`
- `id`: tuple key used in the connection registry.
- `thread_lock`: lock protecting state shared between injector threads.
- `sock`: associated socket.

This class contains no behavior beyond initialization.

## `injecter.py`

The name appears to be a misspelling of "injector"; the code imports it as
`injecter`.

### `TcpInjector`

Abstract base class for packet interception.

Constructor:

```python
self.w: WinDivert = WinDivert(w_filter)
```

`w_filter` is a WinDivert filter string.

### `inject(packet)`

Abstract method that subclasses must implement. `FakeTcpInjector` supplies the
implementation.

### `run()`

Main packet interception loop:

```python
with self.w:
    while True:
        packet = self.w.recv(65575)
        self.inject(packet)
```

This loop blocks waiting for packets. In `main.py`, it runs in a daemon thread
so the asyncio server can run at the same time.

## `utils/network_tools.py`

Contains helpers for discovering the local source address that the OS would use
to reach a destination.

### `get_default_interface_ipv4(addr="8.8.8.8")`

Creates a UDP IPv4 socket and connects it to `(addr, 53)`. No UDP packet needs
to be sent; the OS route lookup determines the local address.

Returns:

- local IPv4 address as a string on success;
- empty string on `OSError`.

In this project, `main.py` calls it with `CONNECT_IP` so packet filtering and
socket binding use the interface associated with the configured remote endpoint.

### `get_default_interface_ipv6(addr="2001:4860:4860::8888")`

IPv6 equivalent of the IPv4 helper. It is currently unused by active code.

## `utils/packet_templates.py`

Contains byte-level TLS packet builders/parsers.

### `ClientHelloMaker`

Builds and parses fixed-size TLS ClientHello records.

Important class attributes:

- `tls_ch_template_str`: hex-encoded base ClientHello.
- `tls_ch_template`: byte-decoded template.
- `template_sni`: original SNI in the template (`mci.ir`).
- `static1` through `static5`: static slices used to rebuild a ClientHello
  around dynamic random/session/SNI/key-share fields.
- `tls_change_cipher`
- `tls_app_data_header`

#### `get_client_hello_with(rnd, sess_id, target_sni, key_share)`

Builds a ClientHello with:

- `rnd`: 32 bytes.
- `sess_id`: 32 bytes.
- `target_sni`: arbitrary SNI bytes.
- `key_share`: 32 bytes.

The method constructs:

- a Server Name Indication extension containing `target_sni`;
- a padding extension sized as `219 - len(target_sni)`;
- a final byte string assembled from static template slices and dynamic fields.

The caller must ensure the SNI is short enough that `219 - len(target_sni)` is
not negative.

#### `parse_client_hello(client_hello_bytes)`

Parses a 517-byte ClientHello built by this class.

It extracts:

- random bytes;
- session ID;
- SNI;
- key share.

It then rebuilds the ClientHello and asserts that it matches the original bytes.

#### `get_client_response_with(app_data1)`

Builds a TLS ChangeCipherSpec record followed by a TLS application-data header
and `app_data1`.

#### `parse_client_response(client_response_bytes)`

Extracts application data from a response created by
`get_client_response_with()`.

### `ServerHelloMaker`

Builds and parses fixed-layout TLS ServerHello-like byte strings.

This class is not used by the active runtime path in `main.py`, but it mirrors
the `ClientHelloMaker` style and may be intended for future response-side
spoofing or testing.

#### `get_server_hello_with(rnd, sess_id, key_share, app_data1)`

Builds a server response from:

- server random bytes;
- session ID;
- key share;
- application data.

#### `parse_server_hello(server_hello_bytes)`

Extracts those fields from a response and asserts that rebuilding the response
produces identical bytes.

