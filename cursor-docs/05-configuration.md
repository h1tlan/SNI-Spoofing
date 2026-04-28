# 5. Configuration (`config.json`)

The program reads a single JSON file located next to the script (or next to
the PyInstaller EXE if frozen). Every field is required.

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 40443,
  "CONNECT_IP": "188.114.98.0",
  "CONNECT_PORT": 443,
  "FAKE_SNI": "auth.vercel.com"
}
```

| Field          | Type   | Meaning |
|----------------|--------|---------|
| `LISTEN_HOST`  | string | Local interface the proxy binds to. `0.0.0.0` to accept on every interface, `127.0.0.1` to keep it on loopback only. |
| `LISTEN_PORT`  | int    | TCP port to listen on. Pick any unused port; clients (browsers, Xray, V2Ray, etc.) should target this. |
| `CONNECT_IP`   | string | Upstream IPv4 the proxy will forward every accepted connection to. The `wrong_seq` trick is per‑connection so this can be any reachable host (typically a CDN edge such as Cloudflare). |
| `CONNECT_PORT` | int    | Upstream TCP port (typically `443`). |
| `FAKE_SNI`     | string | Decoy hostname embedded in the forged ClientHello. Should be a hostname the DPI explicitly **allows** (e.g. CDN front, payment processor, popular SaaS). |

## 5.1 Choosing `FAKE_SNI`

Pick a name that:

* is whitelisted by the DPI (i.e. unblocked, ideally with a *positive*
  classification such as "vercel" or "cloudflare"),
* is short‑ish so the encoded ClientHello + padding combination fits in
  the 517‑byte template (the builder forces total length to remain
  constant by adjusting the `padding` extension; max practical SNI length
  is therefore ~219 bytes),
* points to a real public service so the DPI doesn't get suspicious if it
  cross‑references DNS.

The stock value `auth.vercel.com` works because the Vercel platform is
widely accessible.

## 5.2 Choosing `CONNECT_IP`

Because the routing/NAT decisions made by the OS depend on the destination
IP, and the WinDivert filter is *scoped to that IP*, you generally want a
single stable upstream — for example, one of the Cloudflare anycast IPs
that hosts your VLESS / Trojan / WS endpoint.

If you want a **multi‑destination proxy** you need to extend `main.py` to
parse a tunneling protocol (the commented‑out VLESS scaffolding) and
construct one filter per destination, or use a wider filter and key the
connection dict differently.

## 5.3 Internal constants in `main.py`

These two are not yet exposed in `config.json`:

```python
DATA_MODE     = "tls"        # only "tls" supported
BYPASS_METHOD = "wrong_seq"  # only "wrong_seq" supported
```

They are checked at runtime; passing anything else triggers `sys.exit`.
The shape of the code makes it easy to add `wrong_checksum`, fragmented
ClientHello, etc., later.

## 5.4 Runtime configuration that is auto‑detected

* `INTERFACE_IPV4` — discovered by `utils.network_tools.get_default_interface_ipv4(CONNECT_IP)`.
  This must succeed; on a machine without a default IPv4 route to
  `CONNECT_IP`, the WinDivert filter would not match anything and the
  bypass would silently break.
