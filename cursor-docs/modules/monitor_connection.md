# Module: `monitor_connection.py`

**Role**: Defines `MonitorConnection`, a base class that stores the TCP-level state needed to track a connection being monitored by the WinDivert thread.

---

## Class: `MonitorConnection`

```python
class MonitorConnection:
    def __init__(self, sock, src_ip, dst_ip, src_port, dst_port): ...
```

### Constructor Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `sock` | `socket.socket` | The socket representing the monitored TCP connection |
| `src_ip` | `str` | Source IPv4 address (local machine's interface IP) |
| `dst_ip` | `str` | Destination IPv4 address (upstream server) |
| `src_port` | `int` | Source port (ephemeral, OS-assigned) |
| `dst_port` | `int` | Destination port (upstream server port) |

### Instance Attributes

| Attribute | Type | Initial Value | Description |
|-----------|------|---------------|-------------|
| `monitor` | `bool` | `True` | Active flag: WinDivert thread processes packets while True |
| `syn_seq` | `int` | `-1` | Client's initial TCP sequence number (ISN); set when SYN is seen |
| `syn_ack_seq` | `int` | `-1` | Server's initial TCP sequence number; set when SYN-ACK is seen |
| `src_ip` | `str` | passed in | Local interface IP |
| `dst_ip` | `str` | passed in | Upstream server IP |
| `src_port` | `int` | passed in | Local ephemeral port |
| `dst_port` | `int` | passed in | Upstream server port |
| `id` | `tuple` | `(src_ip, src_port, dst_ip, dst_port)` | Canonical connection identifier used as dict key |
| `thread_lock` | `threading.Lock` | new `Lock()` | Mutex protecting shared state between WinDivert thread and asyncio |
| `sock` | `socket.socket` | passed in | The monitored socket |

---

## Design Notes

### The `monitor` Flag

`monitor` is the primary gate that controls whether `FakeTcpInjector` processes packets for a given connection. The check pattern is always:

```python
with connection.thread_lock:
    if not connection.monitor:
        self.w.send(packet, False)  # pass through unmodified
        return
    self.on_inbound_packet(packet, connection)  # or on_outbound_packet
```

Once `monitor` is set to `False` (by the WinDivert thread or by the asyncio coroutine), all subsequent packets for that connection pass through without inspection.

### The `thread_lock`

Prevents race conditions between:
1. The WinDivert daemon thread (reads and writes `monitor`, `syn_seq`, `syn_ack_seq`, `fake_sent`, etc.)
2. The `fake_send_thread` (short-lived daemon thread that injects the fake packet)
3. The asyncio coroutine (writes `monitor=False` and deletes the connection from the dict)

The asyncio coroutine does not hold the lock when checking `t2a_msg` because `t2a_msg` is written by the WinDivert thread *before* the event is set, and the asyncio code only reads it *after* awaiting the event — the event itself provides the necessary happens-before ordering.

### The `id` Tuple

```python
self.id = (self.src_ip, self.src_port, self.dst_ip, self.dst_port)
```

Matches the 4-tuple used to look up connections in `FakeTcpInjector.inject()`:
- **Outbound packets**: `(src_addr, src_port, dst_addr, dst_port)` — matches `id` directly
- **Inbound packets**: `(dst_addr, dst_port, src_addr, src_port)` — reversed to match `id`

This means the same `id` tuple identifies the connection regardless of which direction a packet travels.
