# Module: `main.py`

**Role**: Application entry point. Loads configuration, starts the WinDivert injection thread, and runs the `asyncio` proxy server.

---

## Module-Level Initialization

When `main.py` is imported (or run), the following happens immediately at module scope:

1. `get_exe_dir()` determines the directory of the script or frozen executable.
2. `config.json` is loaded from that directory.
3. All config values are assigned to module-level constants.
4. `INTERFACE_IPV4` is resolved by calling `get_default_interface_ipv4(CONNECT_IP)`.
5. `fake_injective_connections` dict is created — shared with `FakeTcpInjector`.

---

## Constants

| Name | Type | Source | Description |
|------|------|--------|-------------|
| `LISTEN_HOST` | `str` | `config.json` | Bind address for the local proxy server |
| `LISTEN_PORT` | `int` | `config.json` | Bind port for the local proxy server |
| `FAKE_SNI` | `bytes` | `config.json` (encoded) | Decoy SNI hostname as bytes |
| `CONNECT_IP` | `str` | `config.json` | Upstream server IPv4 address |
| `CONNECT_PORT` | `int` | `config.json` | Upstream server TCP port |
| `INTERFACE_IPV4` | `str` | Resolved at startup | Local network interface IPv4 address |
| `DATA_MODE` | `str` | Hardcoded `"tls"` | How to construct fake payload |
| `BYPASS_METHOD` | `str` | Hardcoded `"wrong_seq"` | Injection bypass technique |
| `fake_injective_connections` | `dict[tuple, FakeInjectiveConnection]` | Module-level | Shared state between async loop and WinDivert thread |

---

## Functions

### `get_exe_dir() -> str`

Returns the directory containing the running script or frozen executable. Used to locate `config.json` in both development and PyInstaller-bundled deployments.

```python
def get_exe_dir():
    if getattr(sys, 'frozen', False):
        return os.path.dirname(sys.executable)
    else:
        return os.path.dirname(os.path.abspath(__file__))
```

---

### `async relay_main_loop(sock_1, sock_2, peer_task, first_prefix_data)`

Reads all data from `sock_1` and writes it to `sock_2` in a loop.

| Parameter | Type | Description |
|-----------|------|-------------|
| `sock_1` | `socket.socket` | Source socket (non-blocking) |
| `sock_2` | `socket.socket` | Destination socket (non-blocking) |
| `peer_task` | `asyncio.Task` | The mirror relay task (cancelled on teardown) |
| `first_prefix_data` | `bytes` | Optional bytes prepended to the first read chunk |

**Behavior**:
- Uses `loop.sock_recv(sock_1, 65575)` — reads up to ~64 KB at a time.
- On empty read (EOF) or any exception: closes both sockets, cancels `peer_task`, returns.
- An outer `try/except` calls `sys.exit()` if the function itself raises unexpectedly (considered a fatal bug).

---

### `async handle(incoming_sock, incoming_remote_addr)`

Manages the full lifecycle of a single proxied connection.

| Parameter | Type | Description |
|-----------|------|-------------|
| `incoming_sock` | `socket.socket` | Accepted client socket |
| `incoming_remote_addr` | `tuple` | Client's `(ip, port)` |

**Steps**:
1. Build `fake_data` (517-byte TLS ClientHello with `FAKE_SNI`).
2. Create non-blocking outgoing socket, bind to `(INTERFACE_IPV4, 0)`.
3. Configure TCP keepalive on the outgoing socket.
4. Instantiate `FakeInjectiveConnection` and register it in `fake_injective_connections`.
5. `await loop.sock_connect(outgoing_sock, (CONNECT_IP, CONNECT_PORT))` — triggers the TCP handshake that the WinDivert thread will intercept.
6. `await asyncio.wait_for(t2a_event.wait(), 2)` — suspends until WinDivert signals success or failure.
7. On success: disable monitoring, deregister, start bidirectional relay.
8. On failure (timeout, unexpected close): deregister, close both sockets.

---

### `async main()`

Creates the listening server socket and loops indefinitely accepting connections.

**Socket options set on all sockets**:
```
SO_KEEPALIVE = 1
TCP_KEEPIDLE = 11   (seconds before first keepalive probe)
TCP_KEEPINTVL = 2   (seconds between keepalive probes)
TCP_KEEPCNT = 3     (number of probes before declaring dead)
```

For each accepted connection, creates a task: `asyncio.create_task(handle(sock, addr))`.

---

### `if __name__ == "__main__"` Block

```python
w_filter = "tcp and ((ip.SrcAddr == <INTERFACE_IPV4> and ip.DstAddr == <CONNECT_IP>) or ...)"
fake_tcp_injector = FakeTcpInjector(w_filter, fake_injective_connections)
threading.Thread(target=fake_tcp_injector.run, daemon=True).start()
# Print donation messages
asyncio.run(main())
```

---

## Commented-Out Code (Future / Experimental)

The `handle()` function contains a large commented-out block that shows planned features:

- **VLESS protocol parsing** (`parse_vless_protocol` from `utils.proxy_protocols`): Would parse an incoming VLESS proxy request to extract the real target IP, port, and UUID. Currently `utils/proxy_protocols.py` does not exist.
- **UUID → FAKE_SNI mapping** (`UUID_FAKE_MAP`): Would allow different fake SNIs per connected client based on their UUID credentials.
- **HTTP data mode**: Would construct an HTTP-shaped fake payload instead of TLS.
- **IPv6 support**: Would select `AF_INET6` and `INTERFACE_IPV6` based on the VLESS-reported address type.
- **wrong_checksum method**: Mentioned in comments; not implemented.
- **VLESS early data**: Would forward the VLESS payload bytes as the first real data chunk.
