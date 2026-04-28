# 3. Architecture

## 3.1 Threads and event loops

The program runs **two execution contexts** in the same Python process:

| Context | Driven by | Responsibilities |
|---------|-----------|------------------|
| asyncio loop | `asyncio.run(main())` in `main.py` | TCP accept, outbound `connect`, byte relay, lifecycle of `FakeInjectiveConnection` |
| WinDivert thread | `threading.Thread(target=fake_tcp_injector.run, daemon=True)` | Capture every TCP packet matching the filter, mutate / drop / inject, set asyncio events |

A `daemon=True` *fake_send_thread* is briefly spawned **per outbound
connection** to perform the 1 ms‑delayed forged packet injection.

## 3.2 Class hierarchy

```
TcpInjector            (abstract base, in injecter.py)
  └── FakeTcpInjector  (concrete, in fake_tcp.py)

MonitorConnection      (in monitor_connection.py)
  └── FakeInjectiveConnection
                       (in fake_tcp.py — adds fake_data, asyncio.Event,
                        sent flags, peer socket, running loop)
```

Both abstractions are deliberately thin so the same skeleton can be reused
to implement other bypass methods (e.g. `wrong_checksum`, mentioned in
commented code).

## 3.3 Data structures shared between threads

```
fake_injective_connections : dict[
    tuple(src_ip, src_port, dst_ip, dst_port),
    FakeInjectiveConnection
]
```

This dict is created in `main.py` and passed to `FakeTcpInjector`. Every
access from the WinDivert thread is guarded by `connection.thread_lock`
(a `threading.Lock`). The asyncio side only reads/writes the connection
when the WinDivert thread is not in the middle of a callback (and while
the connection is still in the dict), so the lock + the `monitor` flag
prevent races.

Cross‑thread signalling from the WinDivert thread back to the asyncio
loop uses:

```python
connection.running_loop.call_soon_threadsafe(connection.t2a_event.set)
```

`t2a_event` is an `asyncio.Event` and `t2a_msg` is a plain string used as a
status code (`"fake_data_ack_recv"` or `"unexpected_close"`).

## 3.4 Component diagram

```
                  ┌────────────────────────────────────────────────┐
                  │                  main.py                       │
                  │                                                │
                  │  asyncio: accept ──► handle ──► relay loops    │
                  │              │                                 │
                  │              ▼                                 │
                  │  fake_injective_connections (shared dict)      │
                  └─────────────┬──────────────────────────────────┘
                                │ shared, per‑conn lock
                                ▼
                  ┌────────────────────────────────────────────────┐
                  │             fake_tcp.py                        │
                  │  FakeInjectiveConnection (state per flow)      │
                  │  FakeTcpInjector (WinDivert callbacks)         │
                  └─────────────┬──────────────────────────────────┘
                                │ inherits
                                ▼
                  ┌────────────────────────────────────────────────┐
                  │             injecter.py                        │
                  │  TcpInjector (run loop on WinDivert handle)    │
                  └─────────────┬──────────────────────────────────┘
                                │ uses
                                ▼
                  ┌────────────────────────────────────────────────┐
                  │   pydivert / WinDivert kernel driver           │
                  └────────────────────────────────────────────────┘
```

`utils/network_tools.py` is used once at startup to discover the local
IPv4 used for outbound traffic. `utils/packet_templates.py` is used at the
beginning of every connection to build the forged ClientHello.

## 3.5 Lifetime of a single connection

```
1. accept()                                       (asyncio)
2. build fake ClientHello                          (asyncio)
3. create outgoing socket, bind to INTERFACE_IPV4 (asyncio)
4. add to fake_injective_connections              (asyncio)
5. sock_connect()                                  (asyncio waits)
6. SYN / SYN-ACK / ACK observed and validated     (WinDivert thread)
7. fake CH injected                                (helper thread)
8. post-fake server ACK observed                   (WinDivert thread)
9. asyncio resumes, monitor=False, removed from dict
10. relay loops start                              (asyncio)
11. either side EOF/error  ──► both sockets closed (asyncio)
```

## 3.6 Failure modes

| Where | What happens |
|-------|--------------|
| `sock_connect` raises | Cleanup, both sockets closed, connection dropped |
| `t2a_event.wait()` times out (2 s) | Same cleanup; this means the server never produced the expected post‑fake ACK |
| Any unexpected packet during monitored phase | `on_unexpected_packet` closes both sockets and forwards the offending packet so the kernel can RST |
| Relay error (EOF, send failure) | Peer task is cancelled, both sockets closed |

A noteworthy invariant: once `monitor` is `False`, all subsequent packets
for that 4‑tuple are passed through untouched — even if they hit the dict
lookup, the early `if not connection.monitor` branch in `inject()` simply
re‑injects them.
