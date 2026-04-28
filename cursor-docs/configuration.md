# Configuration Reference

Configuration is loaded at startup from `config.json`, which must be in the **same directory** as `main.py` (or the compiled `.exe` if frozen with PyInstaller).

---

## config.json — All Fields

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 40443,
  "CONNECT_IP":  "188.114.98.0",
  "CONNECT_PORT": 443,
  "FAKE_SNI":    "auth.vercel.com"
}
```

---

## Field Descriptions

### `LISTEN_HOST`

| Property | Value |
|----------|-------|
| Type | string |
| Default | `"0.0.0.0"` |
| Example | `"127.0.0.1"` |

The IP address the local proxy server binds to. `"0.0.0.0"` means it accepts connections on all network interfaces.

Use `"127.0.0.1"` if you want to restrict access to connections from the same machine only.

---

### `LISTEN_PORT`

| Property | Value |
|----------|-------|
| Type | integer |
| Default | `40443` |
| Range | 1–65535 |

The TCP port the proxy listens on. Configure your application or system proxy settings to point to `LISTEN_HOST:LISTEN_PORT`.

Example: to redirect all HTTPS traffic through this proxy, configure your system or browser to use `127.0.0.1:40443` as a SOCKS/HTTP proxy (depending on future protocol support).

---

### `CONNECT_IP`

| Property | Value |
|----------|-------|
| Type | string (IPv4 address) |
| Default | `"188.114.98.0"` |

The **upstream server's IP address** that all outgoing connections are forwarded to. This must be an IPv4 address — hostname resolution is not currently implemented.

The WinDivert packet filter is built using this value:
```
tcp and (
  (ip.SrcAddr == <INTERFACE_IPV4> and ip.DstAddr == <CONNECT_IP>)
  or
  (ip.SrcAddr == <CONNECT_IP>    and ip.DstAddr == <INTERFACE_IPV4>)
)
```

Only TCP traffic going to/from this IP is intercepted; all other traffic passes through normally.

---

### `CONNECT_PORT`

| Property | Value |
|----------|-------|
| Type | integer |
| Default | `443` |
| Range | 1–65535 |

The TCP port on the upstream server. Typically `443` for HTTPS/TLS.

---

### `FAKE_SNI`

| Property | Value |
|----------|-------|
| Type | string |
| Default | `"auth.vercel.com"` |

The **hostname placed inside the fake TLS ClientHello** that is injected before real application data. This is the value DPI systems will see and use to classify the connection.

Choose a hostname that:
1. Is **not blocked** by the target DPI system
2. Is **not obviously suspicious** (prefer a well-known, innocuous domain)
3. Has a length such that `219 - len(FAKE_SNI.encode())` is positive (the padding extension requires this; avoid hostnames longer than ~218 ASCII characters)

The fake ClientHello is built to be exactly **517 bytes** regardless of SNI length (up to ~218 bytes), thanks to a padding extension.

---

## Hardcoded Constants (Not in config.json)

These are defined directly in `main.py`:

| Constant | Value | Meaning |
|----------|-------|---------|
| `DATA_MODE` | `"tls"` | Always build a TLS ClientHello as the fake payload |
| `BYPASS_METHOD` | `"wrong_seq"` | Use the wrong-sequence-number injection technique |

`INTERFACE_IPV4` is resolved at startup by opening a UDP socket towards `CONNECT_IP` and reading the OS-selected source address. It is not configurable.

---

## Example Configurations

### Minimal local-only proxy

```json
{
  "LISTEN_HOST": "127.0.0.1",
  "LISTEN_PORT": 1080,
  "CONNECT_IP":  "1.2.3.4",
  "CONNECT_PORT": 443,
  "FAKE_SNI":    "www.google.com"
}
```

### LAN-accessible proxy on non-standard port

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 8443,
  "CONNECT_IP":  "5.6.7.8",
  "CONNECT_PORT": 8443,
  "FAKE_SNI":    "cdn.cloudflare.com"
}
```
