# Module: `injecter.py`

**Role**: Defines the abstract base class `TcpInjector`, which wraps a WinDivert handle and runs a blocking receive loop.

---

## Class: `TcpInjector` (ABC)

```python
class TcpInjector(ABC):
    def __init__(self, w_filter: str): ...
    def inject(self, packet: Packet): ...   # abstract
    def run(self): ...
```

### Constructor

```python
def __init__(self, w_filter: str)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `w_filter` | `str` | WinDivert filter expression (see [WinDivert filter syntax](https://reqrypt.org/windivert-doc.html#filter_language)) |

Creates a `WinDivert(w_filter)` handle stored as `self.w`. The handle is not opened until `run()` is called (via the context manager `with self.w:`).

---

### Abstract Method: `inject(packet: Packet)`

```python
@abstractmethod
def inject(self, packet: Packet):
    sys.exit("Not implemented")
```

Subclasses must override this method to process each intercepted packet. The method is called once per received packet in the `run()` loop. The implementation is responsible for re-injecting or dropping the packet (WinDivert captures and holds packets until explicitly re-injected or dropped).

---

### Method: `run()`

```python
def run(self):
    with self.w:
        while True:
            packet = self.w.recv(65575)
            self.inject(packet)
```

Opens the WinDivert handle (which activates the kernel filter) and blocks in a `recv` loop, forwarding each packet to `inject()`. This is designed to run in a background thread:

```python
threading.Thread(target=injector.run, daemon=True).start()
```

The `with self.w:` context manager ensures the WinDivert handle is properly closed when the thread exits (e.g., due to an exception or process termination).

**Buffer size**: `65575` bytes — slightly above the maximum IP packet size (65535 + some overhead). Ensures even jumbo-adjacent frames fit in a single recv call.

---

## WinDivert Filter Language (Brief Reference)

The filter string is a boolean expression evaluated by the WinDivert kernel driver for every TCP packet. Only packets matching the filter are captured and passed to `recv()`.

Examples:
```
"tcp"                                    # all TCP packets
"tcp and ip.SrcAddr == 192.168.1.5"      # TCP from specific source
"tcp and (ip.SrcAddr == A and ip.DstAddr == B) or (ip.SrcAddr == B and ip.DstAddr == A)"
                                         # bidirectional between A and B
```

Full filter syntax: https://reqrypt.org/windivert-doc.html#filter_language

---

## Notes

- The `TcpInjector` class intentionally does **not** implement any packet filtering beyond what WinDivert provides at the kernel level — matching by 4-tuple is done in the subclass (`FakeTcpInjector`).
- The commented-out code in `__init__` shows a previously considered approach of building the filter from interface IPs, which was refactored to accept the full filter string as a parameter.
