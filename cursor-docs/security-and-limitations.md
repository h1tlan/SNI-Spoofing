# Security, safety, and limitations

## Privileged network behavior

This project performs packet interception and packet injection. That means it
operates below normal application-layer proxying and can affect live TCP packets
on the host.

Important implications:

- It needs privileges required by WinDivert/pydivert on the target system.
- A wrong filter or wrong configuration can interfere with unrelated
  connections.
- The code rewrites TCP packet fields and injects payload bytes. Bugs in this
  area can cause failed connections, connection resets, or difficult-to-debug
  network behavior.
- The program is designed around IPv4 TCP traffic in its active path.

Run it only in environments where you are authorized to inspect and manipulate
network traffic.

## Platform limitations

The runtime dependency is:

```text
pydivert>=3.1.0
```

`pydivert` is a Python wrapper around WinDivert, which is a Windows packet
capture/divert driver. The repository can be inspected on Linux or macOS, but
the packet injection path is meant for a Windows/WinDivert-capable environment.

The code imports `pydivert.WinDivert` and `pydivert.Packet` directly at module
import time. If pydivert or the WinDivert driver is unavailable, imports or
runtime startup will fail before the proxy can run.

## Scope of bypass implementation

Only one active data mode and bypass method are implemented:

- `DATA_MODE = "tls"`
- `BYPASS_METHOD = "wrong_seq"`

Commented sections mention possible VLESS parsing, HTTP mode, IPv6 handling,
and a `wrong_checksum` bypass method. Those paths are not active in the current
code.

## Configuration constraints

`config.json` must provide all required keys:

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 40443,
  "CONNECT_IP": "188.114.98.0",
  "CONNECT_PORT": 443,
  "FAKE_SNI": "auth.vercel.com"
}
```

The implementation does not validate the configuration beyond direct key
access and later socket operations. Missing keys, invalid types, invalid IP
addresses, or invalid port values can raise exceptions or prevent startup.

`FAKE_SNI` is inserted into a fixed TLS ClientHello template. Very long SNI
values are unsafe for this template because padding length is calculated as
`219 - len(target_sni)`. If `target_sni` is longer than 219 bytes, packet
construction will fail.

## Error handling limitations

The code is intentionally small and uses abrupt process exits in several
"should not happen" branches:

- unexpected mode or bypass method
- impossible packet direction
- unexpected exception in `handle`
- unexpected exception in the relay loop wrapper

Per-connection failures during connect or fake-injection wait generally close
the sockets and return. Unexpected packet sequences close both the outbound
socket and the peer socket, then allow the intercepted packet to continue.

There is no structured logging, metrics, health endpoint, graceful shutdown
handler, or retry strategy.

## Concurrency considerations

The project mixes two concurrency models:

- `asyncio` for socket accept/connect/relay operations.
- Threads for WinDivert packet capture and delayed fake packet injection.

Shared per-connection state is guarded by `threading.Lock` inside
`MonitorConnection`, and cross-thread signaling back into the asyncio event loop
uses `loop.call_soon_threadsafe(...)`.

The global `fake_injective_connections` dictionary is accessed from the asyncio
thread and from the WinDivert thread. Individual connection state is locked, but
dictionary insertions/deletions/lookups are not protected by an explicit lock.
In CPython, single dictionary operations are atomic, but there is still no
higher-level synchronization around connection lifecycle. This is acceptable for
a compact proof-of-concept but should be revisited before production hardening.

## Protocol assumptions

The active fake injection assumes a very specific packet sequence:

1. outbound SYN
2. inbound SYN-ACK
3. outbound final ACK
4. injected fake payload with manipulated sequence number
5. inbound ACK matching the expected sequence and acknowledgement values

Any unexpected payload, retransmission pattern, reset, fin, or sequence mismatch
causes the connection to be treated as unexpected.

This strictness keeps the state machine simple but makes it sensitive to
network conditions, TCP offload behavior, middleboxes, driver behavior, and OS
stack differences.

## Licensing

The repository includes a GPL-3.0 license file. Redistribution or modification
of the project should follow the terms in `LICENSE`.
