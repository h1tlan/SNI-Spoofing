# 4. File reference

A guided tour of every Python source file in the repository.

## 4.1 `main.py` — entry point and async relay

Responsibilities:

1. Load `config.json` from the directory of the executable (works under
   PyInstaller via `sys.frozen`).
2. Discover the outbound IPv4 with `get_default_interface_ipv4(CONNECT_IP)`.
3. Build a WinDivert filter that captures **only** TCP packets between
   `INTERFACE_IPV4` and `CONNECT_IP`:

   ```text
   tcp and ((ip.SrcAddr == INTERFACE_IPV4 and ip.DstAddr == CONNECT_IP)
         or (ip.SrcAddr == CONNECT_IP    and ip.DstAddr == INTERFACE_IPV4))
   ```

4. Spawn the `FakeTcpInjector` thread (daemon).
5. Create an asyncio TCP listener on `LISTEN_HOST:LISTEN_PORT` and dispatch
   each accepted socket to `handle()`.

Key functions:

* `get_exe_dir()` — returns the directory of the running script or the
  bundled EXE, used to locate `config.json`.
* `relay_main_loop(sock_1, sock_2, peer_task, first_prefix_data)` — the
  bidirectional pump: read from `sock_1`, write to `sock_2`, with optional
  prefix bytes prepended on the very first chunk; cancels the peer task on
  EOF/error.
* `handle(incoming_sock, addr)` — the per‑connection coroutine described in
  detail in [`02-how-it-works.md`](./02-how-it-works.md).

Disabled / commented sections inside `handle()` reveal the original design
intent: parse a VLESS handshake to learn the remote address per
connection, and look up `(fake_sni, data_mode, bypass_method)` from a
UUID‑keyed map. In the current revision the destination and decoy are
fixed via `config.json`.

## 4.2 `injecter.py` — WinDivert run loop

Defines the abstract base class `TcpInjector`:

```python
class TcpInjector(ABC):
    def __init__(self, w_filter: str):
        self.w: WinDivert = WinDivert(w_filter)

    @abstractmethod
    def inject(self, packet: Packet): ...

    def run(self):
        with self.w:
            while True:
                packet = self.w.recv(65575)
                self.inject(packet)
```

`run()` is the thread main loop; everything interesting happens in the
`inject()` override.

## 4.3 `monitor_connection.py` — per‑connection state

`MonitorConnection` holds:

| Attribute | Meaning |
|-----------|---------|
| `monitor` | `True` while the connection is in the WinDivert‑managed phase |
| `syn_seq` | `seq` chosen by the local kernel for the outbound SYN |
| `syn_ack_seq` | `seq` chosen by the server for its SYN/ACK |
| `src_ip / dst_ip / src_port / dst_port` | 4‑tuple |
| `id` | tuple key used to find the connection in the shared dict |
| `thread_lock` | `threading.Lock`, taken by both the asyncio cleanup paths and the WinDivert callbacks |
| `sock` | the outbound socket; needed so `on_unexpected_packet` can close it |

It is intentionally a plain data class with no behaviour.

## 4.4 `fake_tcp.py` — the heart of the bypass

Defines:

### `FakeInjectiveConnection(MonitorConnection)`
Adds:

* `fake_data: bytes` — the forged TLS ClientHello (517 bytes).
* `sch_fake_sent`, `fake_sent` — booleans tracking the injection phases.
* `t2a_event: asyncio.Event` and `t2a_msg: str` — used to wake the asyncio
  side once monitoring is finished.
* `bypass_method: str` — currently always `"wrong_seq"`.
* `peer_sock` — the inbound (client‑facing) socket, so the WinDivert
  callbacks can close both ends on failure.
* `running_loop` — the asyncio loop, captured for
  `call_soon_threadsafe`.

### `FakeTcpInjector(TcpInjector)`
Implements `inject(packet)` plus three helpers:

* `on_outbound_packet` — validates the SYN and ACK steps of the handshake.
  When the post‑handshake ACK is observed it re‑injects the original ACK
  and spawns `fake_send_thread`.
* `on_inbound_packet` — validates the SYN/ACK and the post‑fake ACK, and
  signals success on the latter.
* `on_unexpected_packet` — uniform error path: closes both sockets, sets
  `t2a_msg = "unexpected_close"`, signals the asyncio event and forwards
  the offending packet to the kernel.
* `fake_send_thread` — sleeps 1 ms, then mutates the previously seen ACK
  packet into the forged ClientHello with the wrong sequence number, and
  injects it.

The dispatcher itself, `inject()`, picks the correct callback based on
`packet.is_inbound` / `packet.is_outbound` and looks up the connection in
the shared dict. If no connection matches (different flow), the packet is
forwarded untouched.

## 4.5 `utils/network_tools.py`

Two helpers:

* `get_default_interface_ipv4(addr="8.8.8.8")` — opens a non‑connecting UDP
  socket, calls `connect((addr, 53))`, then returns the chosen source IP
  via `getsockname()`. This is the standard cross‑platform trick for
  picking the "default outbound" IP without actually sending packets.
* `get_default_interface_ipv6(addr="2001:4860:4860::8888")` — same but for
  IPv6. Currently unused at runtime but kept for symmetry / future work.

## 4.6 `utils/packet_templates.py`

Holds two builders backed by hex‑encoded byte templates lifted from real
packet captures:

### `ClientHelloMaker`
* `get_client_hello_with(rnd, sess_id, target_sni, key_share)` — splices
  the dynamic fields into the static template and produces a 517‑byte
  ClientHello. The template was designed so that:

  * `rnd`         lives at offset `[11, 43)`
  * `sess_id`     lives at offset `[44, 76)`
  * `target_sni`  lives at offset `[127, 127 + len(target_sni))`
  * `key_share`   lives at offset `[262 + len(target_sni), 294 + len(target_sni))`

  A `padding` extension is added with length `219 − len(target_sni)` so
  the overall length stays constant regardless of the SNI length.

* `parse_client_hello(client_hello_bytes)` — round‑trips a 517‑byte
  ClientHello back into `(rnd, sess_id, tls_sni, key_share)` and asserts
  that re‑building yields exactly the original bytes.

* `get_client_response_with(app_data1)` /
  `parse_client_response(...)` — wrap/unwrap a TLS 1.3 *change‑cipher‑spec
  + application‑data* record. Only used by future / paired tooling.

### `ServerHelloMaker`
Symmetric counterpart for synthesising a fake ServerHello.

These builders are **deliberately schema‑locked**: by hard‑coding most of
the ClientHello, the resulting bytes look indistinguishable from a real
client (TLS 1.3, GREASE values, `key_share` curve `x25519`, ALPN
`h2`/`http/1.1`, etc.), which is exactly what fools fingerprint‑based
DPIs.

## 4.7 `config.json`

Plain JSON, see [`05-configuration.md`](./05-configuration.md).

## 4.8 `requirements.txt`

```
pydivert>=3.1.0
```

`pydivert` is the only third‑party dependency. Note that `pydivert` itself
ships the WinDivert DLLs and `.sys` driver — it does **not** work on Linux
or macOS.

## 4.9 `LICENSE`

GPL‑3.0 (35 KB, the standard text).
