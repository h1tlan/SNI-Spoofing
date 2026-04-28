# Architecture

## Overview

SNI-Spoofing is composed of two concurrent execution contexts that cooperate through shared state:

1. **Async proxy server** — an `asyncio` event loop running in the main thread, accepting local TCP connections and relaying application data.
2. **WinDivert packet injection thread** — a daemon thread running a blocking receive loop on raw TCP packets, operating at the kernel/driver level.

These two contexts share a dictionary of active `FakeInjectiveConnection` objects. The WinDivert thread signals the async loop via `asyncio.Event` objects set with `call_soon_threadsafe`.

---

## Component Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Windows Machine                                                         │
│                                                                          │
│  ┌──────────────┐         ┌─────────────────────────────────────────┐   │
│  │  Local App   │──TCP───▶│  main.py  (asyncio server)              │   │
│  │  (browser,   │         │  LISTEN_HOST:LISTEN_PORT (e.g. :40443)  │   │
│  │   proxy      │         │                                          │   │
│  │   client…)   │         │  handle() coroutine per connection:     │   │
│  └──────────────┘         │  1. Build fake TLS ClientHello          │   │
│                           │  2. Create outgoing socket              │   │
│                           │  3. Register FakeInjectiveConnection    │   │
│                           │  4. TCP connect to CONNECT_IP           │   │
│                           │  5. Wait for t2a_event (≤2s)            │   │
│                           │  6. Bidirectional relay                 │   │
│                           └──────────────┬──────────────────────────┘   │
│                                          │ outgoing TCP socket           │
│                                          │ (bound to INTERFACE_IPV4)    │
│                                          ▼                               │
│                           ┌─────────────────────────────────────────┐   │
│                           │  WinDivert kernel driver                 │   │
│                           │  Filter: TCP between INTERFACE_IPV4     │   │
│                           │          and CONNECT_IP (both dirs)     │   │
│                           │                                          │   │
│                           │  ┌───────────────────────────────────┐  │   │
│                           │  │ FakeTcpInjector (daemon thread)   │  │   │
│                           │  │                                   │  │   │
│                           │  │  recv loop → inject(packet)       │  │   │
│                           │  │  ├─ outbound SYN  → record seq   │  │   │
│                           │  │  ├─ inbound SYN-ACK → record seq │  │   │
│                           │  │  ├─ outbound ACK  → spawn        │  │   │
│                           │  │  │                  fake_send_   │  │   │
│                           │  │  │                  thread        │  │   │
│                           │  │  └─ inbound ACK   → signal       │  │   │
│                           │  │                  t2a_event        │  │   │
│                           │  └───────────────────────────────────┘  │   │
│                           └──────────────┬──────────────────────────┘   │
│                                          │ real + injected packets       │
│                                          ▼                               │
│                           ┌─────────────────────────────────────────┐   │
│                           │  Network interface  →  Internet/VPN     │   │
│                           │  Destination: CONNECT_IP:CONNECT_PORT   │   │
│                           └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Module Dependency Graph

```
main.py
  ├── utils/network_tools.py   (get_default_interface_ipv4)
  ├── utils/packet_templates.py (ClientHelloMaker)
  └── fake_tcp.py
        ├── monitor_connection.py  (MonitorConnection base class)
        └── injecter.py            (TcpInjector ABC)
              └── pydivert         (WinDivert Python bindings)
```

---

## Threading Model

```
Main Thread
│
├─ Module-level code: load config.json, resolve INTERFACE_IPV4
│
├─ Create FakeTcpInjector(w_filter, fake_injective_connections)
│
├─ threading.Thread(target=fake_tcp_injector.run, daemon=True).start()
│   │
│   └─ [Daemon Thread: WinDivert recv loop]
│       Blocks on w.recv(65575)
│       For each packet → calls inject(packet)
│         → on_outbound_packet / on_inbound_packet
│         → may spawn additional short-lived daemon thread (fake_send_thread)
│         → signals asyncio via call_soon_threadsafe
│
└─ asyncio.run(main())
    │
    └─ [Event Loop: asyncio]
        Binds LISTEN_HOST:LISTEN_PORT
        Accepts connections → asyncio.create_task(handle(...))
          │
          ├─ Each handle() coroutine:
          │   - Builds fake_data (TLS ClientHello bytes)
          │   - Creates outgoing socket, registers connection
          │   - await sock_connect(...)
          │   - await t2a_event.wait(timeout=2s)   ← unblocked by WinDivert thread
          │   - Runs bidirectional relay tasks
          └─ relay_main_loop tasks (two per connection, symmetric)
```

### Synchronisation Points

| Mechanism | Where | Purpose |
|-----------|-------|---------|
| `dict[tuple, FakeInjectiveConnection]` | Shared between main thread and WinDivert thread | Maps active connections for packet lookup |
| `threading.Lock` (per connection) | `MonitorConnection.thread_lock` | Serialises access when `monitor` flag and state are read/written |
| `asyncio.Event` (`t2a_event`) | `FakeInjectiveConnection` | WinDivert thread notifies the async coroutine that the fake-send phase is complete |
| `call_soon_threadsafe` | `FakeTcpInjector` | Thread-safe way to set an asyncio Event from outside the event loop |

---

## Data Mode and Bypass Method (Compile-Time Constants)

Two constants in `main.py` select the operating mode. Both are currently hardcoded (not in `config.json`):

```python
DATA_MODE    = "tls"       # Only supported mode; builds a TLS ClientHello as fake payload
BYPASS_METHOD = "wrong_seq" # Only implemented method; injects with wrong TCP sequence number
```

Commented-out code in `main.py` and `fake_tcp.py` hints at two planned future modes:
- `"http"` — send an HTTP-style fake payload instead of TLS
- `"wrong_checksum"` — inject with a valid sequence but invalid TCP checksum

---

## State Lifecycle of a Single Connection

```
[asyncio creates FakeInjectiveConnection]
          │
          │  monitor = True
          │  syn_seq = -1, syn_ack_seq = -1
          │
          ▼
[OS sends SYN]  ──WinDivert──▶  on_outbound_packet: SYN
                                  records syn_seq, forwards
          │
          ▼
[OS receives SYN-ACK] ──WinDivert──▶ on_inbound_packet: SYN-ACK
                                       records syn_ack_seq, forwards
          │
          ▼
[OS sends ACK] ──WinDivert──▶ on_outbound_packet: ACK
                                forwards, sets sch_fake_sent=True
                                spawns fake_send_thread (1ms delay)
          │
          │  [fake_send_thread runs]
          ▼  Mutates packet: PSH=True, payload=fake_data,
             seq_num = syn_seq + 1 - len(fake_data)  ← wrong seq!
             w.send(packet, reinjection=True)
             sets fake_sent = True
          │
          ▼
[Remote ACKs wrong-seq packet] ──WinDivert──▶ on_inbound_packet: ACK
                                              sets t2a_msg="fake_data_ack_recv"
                                              calls call_soon_threadsafe(t2a_event.set)
          │
          ▼
[asyncio handle() wakes from await t2a_event.wait()]
  monitor = False
  connection removed from dict
  bidirectional relay starts (relay_main_loop)
          │
          ▼
[Connection closed or EOF] → both sockets closed, tasks cancelled
```
