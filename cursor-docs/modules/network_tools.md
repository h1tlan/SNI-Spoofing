# Module: `utils/network_tools.py`

**Role**: Provides helper functions to discover the local network interface IP address that the OS would use to reach a given remote address.

---

## Functions

### `get_default_interface_ipv4(addr="8.8.8.8") -> str`

Returns the IPv4 address of the local interface that would be used to route traffic to `addr`.

```python
def get_default_interface_ipv4(addr="8.8.8.8") -> str:
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    try:
        s.connect((addr, 53))
    except OSError:
        return ""
    else:
        return s.getsockname()[0]
    finally:
        s.close()
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `addr` | `str` | `"8.8.8.8"` | Target address used to probe the routing table |

**Return value**: The source IPv4 address string (e.g., `"192.168.1.5"`), or `""` on failure.

**How it works**: Calling `connect()` on a UDP socket does not send any packets — it just makes the OS perform a routing table lookup and bind the socket to the appropriate interface. `getsockname()` then returns the source IP the OS selected.

**Usage in `main.py`**:
```python
INTERFACE_IPV4 = get_default_interface_ipv4(CONNECT_IP)
```

This ensures the WinDivert filter and the outgoing socket bind use the same interface as the actual route to `CONNECT_IP`.

---

### `get_default_interface_ipv6(addr="2001:4860:4860::8888") -> str`

Same technique as above, but for IPv6.

```python
def get_default_interface_ipv6(addr="2001:4860:4860::8888") -> str:
    s = socket.socket(socket.AF_INET6, socket.SOCK_DGRAM)
    try:
        s.connect((addr, 53))
    except OSError:
        return ""
    else:
        return s.getsockname()[0]
    finally:
        s.close()
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `addr` | `str` | `"2001:4860:4860::8888"` | Google's IPv6 DNS address, used to trigger route lookup |

**Return value**: The source IPv6 address string, or `""` on failure.

**Current usage**: This function is defined but **not used** in `main.py`. It is present for future IPv6 support. The commented-out VLESS parsing block in `main.py` references `INTERFACE_IPV6`, which would be populated by this function.

---

## Notes

- Both functions are side-effect free with respect to network traffic — the UDP `connect()` only triggers a routing table lookup, no actual packets are transmitted.
- The `finally: s.close()` ensures the probing socket is always closed even if an exception occurs.
- Returning `""` on failure allows callers to check `if INTERFACE_IPV4:` before using the value.
