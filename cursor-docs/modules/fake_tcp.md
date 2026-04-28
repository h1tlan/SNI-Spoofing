# Module: `fake_tcp.py`

**Role**: Implements the core DPI bypass logic. Contains `FakeInjectiveConnection` (connection state) and `FakeTcpInjector` (packet interception state machine).

---

## Class: `FakeInjectiveConnection`

Extends `MonitorConnection` with the additional state needed to coordinate the fake-packet injection phase and signal the asyncio event loop.

```python
class FakeInjectiveConnection(MonitorConnection):
    def __init__(self, sock, src_ip, dst_ip, src_port, dst_port,
                 fake_data, bypass_method, peer_sock): ...
```

### Constructor Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sock` | `socket.socket` | The outgoing TCP socket (connection to upstream server) |
| `src_ip` | `str` | Local IPv4 address (INTERFACE_IPV4) |
| `dst_ip` | `str` | Upstream server IPv4 (CONNECT_IP) |
| `src_port` | `int` | OS-assigned ephemeral port for this connection |
| `dst_port` | `int` | Upstream server port (CONNECT_PORT) |
| `fake_data` | `bytes` | 517-byte TLS ClientHello to inject as fake payload |
| `bypass_method` | `str` | `"wrong_seq"` (only implemented value) |
| `peer_sock` | `socket.socket` | The incoming client socket (used for emergency close in `on_unexpected_packet`) |

### Instance Attributes

| Attribute | Type | Initial | Description |
|-----------|------|---------|-------------|
| `fake_data` | `bytes` | passed in | Payload to inject as fake segment |
| `sch_fake_sent` | `bool` | `False` | Set to True when `fake_send_thread` is scheduled |
| `fake_sent` | `bool` | `False` | Set to True after the fake packet is actually sent |
| `t2a_event` | `asyncio.Event` | new | Signalled by WinDivert thread to wake the asyncio coroutine |
| `t2a_msg` | `str` | `""` | Message set before signalling the event |
| `bypass_method` | `str` | passed in | Bypass technique identifier |
| `peer_sock` | `socket.socket` | passed in | Client socket for emergency teardown |
| `running_loop` | `asyncio.AbstractEventLoop` | current loop | Captured at construction for `call_soon_threadsafe` |

### Inherited from `MonitorConnection`

| Attribute | Type | Initial | Description |
|-----------|------|---------|-------------|
| `monitor` | `bool` | `True` | Whether the WinDivert thread is actively watching this connection |
| `syn_seq` | `int` | `-1` | Client's initial sequence number (ISN), set on SYN |
| `syn_ack_seq` | `int` | `-1` | Server's initial sequence number, set on SYN-ACK |
| `id` | `tuple` | `(src_ip, src_port, dst_ip, dst_port)` | 4-tuple used as dict key |
| `thread_lock` | `threading.Lock` | new | Protects state shared between WinDivert thread and asyncio |
| `sock` | `socket.socket` | passed in | Outgoing socket |

---

## Class: `FakeTcpInjector`

Extends `TcpInjector`. Implements the `inject()` method as a TCP state machine that:
1. Tracks the three-way handshake
2. Injects a fake PSH segment after the handshake completes
3. Verifies the server's response and signals the asyncio loop

```python
class FakeTcpInjector(TcpInjector):
    def __init__(self, w_filter: str, connections: dict[tuple, FakeInjectiveConnection]): ...
```

### Constructor Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `w_filter` | `str` | WinDivert filter passed to `TcpInjector` |
| `connections` | `dict[tuple, FakeInjectiveConnection]` | Shared dict of active connections (same object as `fake_injective_connections` in `main.py`) |

---

### Method: `inject(packet: Packet)`

The main dispatch method, called for every intercepted packet.

```python
def inject(self, packet: Packet):
    if packet.is_inbound:
        c_id = (packet.ip.dst_addr, packet.tcp.dst_port,
                packet.ip.src_addr, packet.tcp.src_port)
        ...on_inbound_packet...
    elif packet.is_outbound:
        c_id = (packet.ip.src_addr, packet.tcp.src_port,
                packet.ip.dst_addr, packet.tcp.dst_port)
        ...on_outbound_packet...
```

**Key point**: For inbound packets the 4-tuple is **reversed** — `(dst, dst_port, src, src_port)` — because the server sends from its IP/port to our IP/port, but the connection is registered by our IP/port as the source.

If no matching connection is found in `self.connections`, the packet is forwarded unchanged: `self.w.send(packet, False)`.

If a matching connection is found, the packet is processed under `connection.thread_lock`.

---

### Method: `on_outbound_packet(packet, connection)`

Handles packets sent from the local machine to the upstream server.

**State machine**:

```
State 1: Pure SYN (handshake initiation)
  Conditions: SYN=1, ACK=0, RST=0, FIN=0, payload empty, ack_num=0
  Action: Record syn_seq, forward (w.send False)

State 2: Pure ACK (handshake completion)
  Conditions: ACK=1, SYN=0, RST=0, FIN=0, payload empty
  Verifies: seq == (syn_seq + 1), ack == (syn_ack_seq + 1)
  Action: Forward, set sch_fake_sent=True, spawn fake_send_thread

Any other outbound packet:
  → on_unexpected_packet
```

After state 2 fires, `sch_fake_sent = True` prevents any further outbound packets from being processed (they all route to `on_unexpected_packet`). This ensures only one fake packet is injected.

---

### Method: `on_inbound_packet(packet, connection)`

Handles packets received from the upstream server.

**State machine**:

```
State 1: SYN-ACK (server accepts connection)
  Conditions: ACK=1, SYN=1, RST=0, FIN=0, payload empty
  Verifies: ack_num == (syn_seq + 1) [server acks our SYN]
  Action: Record syn_ack_seq, forward

State 2: Pure ACK after fake sent (server ACKs back)
  Conditions: ACK=1, SYN=0, RST=0, FIN=0, payload empty, fake_sent=True
  Verifies: seq == (syn_ack_seq + 1) [server seq advanced by 1 for the SYN]
  Verifies: ack_num == (syn_seq + 1) [server acks up to our SYN+1, ignoring fake]
  Action: Set monitor=False, t2a_msg="fake_data_ack_recv", signal t2a_event
          (packet NOT forwarded — absorbed by WinDivert)

Any other inbound packet:
  → on_unexpected_packet
```

---

### Method: `fake_send_thread(packet, connection)`

Runs in a short-lived daemon thread. Injects the fake TLS ClientHello.

```python
def fake_send_thread(self, packet, connection):
    time.sleep(0.001)
    with connection.thread_lock:
        if not connection.monitor: return

        packet.tcp.psh = True
        packet.ip.packet_len += len(connection.fake_data)
        packet.tcp.payload = connection.fake_data
        packet.ipv4.ident = (packet.ipv4.ident + 1) & 0xffff

        # wrong_seq: set sequence number below the receive window
        packet.tcp.seq_num = (connection.syn_seq + 1 - len(packet.tcp.payload)) & 0xffffffff
        connection.fake_sent = True
        self.w.send(packet, True)   # reinjection=True
```

**Why mutate the captured ACK packet?** Reusing a captured packet means the IP/TCP checksums and other fields are already populated. Mutating fields and re-sending with `reinjection=True` lets WinDivert handle checksum recalculation.

---

### Method: `on_unexpected_packet(packet, connection, info_m)`

Called when a packet arrives that doesn't fit the expected state machine.

```python
def on_unexpected_packet(self, packet, connection, info_m):
    print(info_m, packet)
    connection.sock.close()
    connection.peer_sock.close()
    connection.monitor = False
    connection.t2a_msg = "unexpected_close"
    connection.running_loop.call_soon_threadsafe(connection.t2a_event.set)
    self.w.send(packet, False)
```

Closes both sockets, disables monitoring, signals the asyncio coroutine with `"unexpected_close"` so `handle()` can clean up and return.

---

## Sequence Number Arithmetic

All sequence number comparisons use **modulo 2^32** arithmetic to handle wraparound:

```python
(value + 1) & 0xffffffff   # increment with wraparound
(value - n) & 0xffffffff   # decrement with wraparound
```

The fake sequence number calculation:
```python
seq_num = (syn_seq + 1 - len(payload)) & 0xffffffff
```

If `syn_seq = 1000` and `len(payload) = 517`:
- Normal expected next seq: `1001`
- Injected seq: `1001 - 517 = 484`
- This is 517 bytes **before** the expected window start → below receive window → discarded by real TCP
