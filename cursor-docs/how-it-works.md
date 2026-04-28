# How It Works — DPI Bypass Deep Dive

## 1. Background: What is DPI and Why is SNI a Target?

**Deep Packet Inspection (DPI)** is a network filtering technique where a middlebox (firewall, ISP router, government filter) inspects packet payloads — not just IP/TCP headers — to classify or block traffic.

**TLS SNI (Server Name Indication)** is a TLS extension defined in RFC 6066. When a client starts a TLS handshake with a server that may host multiple virtual hosts, it includes the target hostname in the **ClientHello** message. Crucially, the ClientHello is sent **before** the TLS encryption is established, so the SNI value is visible as **plaintext** on the wire.

This makes SNI the easiest point for a DPI system to:
- Identify which website a client is connecting to
- Block connections to specific domains
- Rate-limit or redirect connections based on the destination hostname

---

## 2. The Bypass Principle: Misleading DPI with Fake Packets

The core idea exploits a common asymmetry between how DPI systems and TCP stacks process out-of-order data.

### TCP Sequence Numbers Recap

Every byte sent over a TCP connection has an associated **sequence number**. The receiver maintains a **receive window** — a range of sequence numbers it will accept. Bytes whose sequence numbers fall *outside* the receive window are silently discarded.

When a TCP connection is established with a SYN that carries initial sequence number `ISN`, the first real data byte is expected at sequence number `ISN + 1`.

### The `wrong_seq` Injection

This project injects a TCP packet with:
```
seq_num = ISN + 1 - len(fake_payload)
```

This is deliberately wrong. Consider `ISN = 1000` and `len(fake_payload) = 517` bytes:
- The normal next data sequence would be `1001`
- The injected packet's sequence number is `1001 - 517 = 484`
- The injected packet carries bytes `484` through `484 + 517 - 1 = 1000`
- The receiver expects data starting at `1001`, so sequence numbers `484–1000` are **below the window** and will be **discarded by the real OS TCP stack**

However, some **stateless or simplified DPI implementations** inspect every packet that carries a TCP PSH flag and a non-empty payload. They read the SNI from the first data segment they see and classify the connection — without verifying that the sequence number is valid.

So:
- The **DPI system** sees: `fake TLS ClientHello` with `FAKE_SNI = "auth.vercel.com"` → classifies as acceptable traffic
- The **real TCP stack** (on both client and server) sees: sequence number outside window → silently discards
- The **real application data** sent by the local app follows at the correct sequence number → processed normally

---

## 3. Packet-Level Walkthrough

Below is the exact TCP exchange for a single connection:

```
Client App          SNI-Spoofing (main.py)      WinDivert Thread         Remote Server
     │                       │                         │                       │
     │──connect()────────────▶│                         │                       │
     │                       │ creates outgoing sock    │                       │
     │                       │ registers connection     │                       │
     │                       │──SYN──────────────────────────────────────────▶│
     │                       │                    intercepts SYN               │
     │                       │                    records syn_seq              │
     │                       │                    forwards ──────────────────▶│
     │                       │◀─────────────────────────────────────────SYN-ACK│
     │                       │                    intercepts SYN-ACK           │
     │                       │                    records syn_ack_seq          │
     │                       │                    forwards                     │
     │                       │──ACK──────────────────────────────────────────▶│
     │                       │                    intercepts ACK               │
     │                       │                    forwards + spawns            │
     │                       │                    fake_send_thread (1ms)       │
     │                       │                         │                       │
     │                       │                    [after 1ms]                  │
     │                       │──FAKE PSH (wrong_seq)──────────────────────────▶│
     │                       │  payload: TLS ClientHello with FAKE_SNI         │
     │                       │  seq = syn_seq + 1 - 517  (below window!)       │
     │                       │                         │                  DPI sees
     │                       │                         │                  fake SNI,
     │                       │                         │                  allows conn
     │                       │◀─────────────────────────────────────────ACK────│
     │                       │  (server ACKs based on its own state;           │
     │                       │   the wrong-seq data was discarded)             │
     │                       │                    intercepts ACK               │
     │                       │                    sets t2a_msg =               │
     │                       │                    "fake_data_ack_recv"         │
     │                       │                    signals t2a_event            │
     │                       │                         │                       │
     │                       │ [asyncio wakes from await t2a_event.wait()]     │
     │                       │ monitoring disabled                             │
     │                       │ bidirectional relay starts                      │
     │──real TLS data────────▶│──────────────────────────────────────────────▶│
     │◀────────────────────────────────────────────────────────────────────────│
     │            (transparent relay, DPI already classified this conn)        │
```

---

## 4. The Fake TLS ClientHello

The injected payload is a **syntactically valid TLS 1.3 ClientHello** built from a fixed template (`utils/packet_templates.py`). Using a real-looking TLS hello (rather than random bytes) is important because sophisticated DPI systems may validate the payload structure before classifying the connection.

### Structure of the injected ClientHello

```
Offset   Length   Field
──────   ──────   ─────────────────────────────────────────────────────
0        11       TLS record header + Handshake header (static)
11       32       Random bytes (os.urandom(32) — different each time)
43       1        Session ID length = 0x20
44       32       Session ID (os.urandom(32) — different each time)
76       44       Cipher suites + compression (static from template)
120      variable Server Name extension:
                  - Extension type (0x0000)
                  - Total length
                  - Server name list length
                  - Name type (0x00 = host_name)
                  - Name length
                  - Name bytes (FAKE_SNI from config)
variable 135      Remaining extensions: supported_groups, EC point
                  formats, ALPN, extended master secret, etc. (static)
variable 32       Key share (os.urandom(32) — different each time)
variable variable Padding extension (0x0015) padded to total 517 bytes
```

Total size is always **517 bytes** (the padding extension adjusts dynamically based on `len(FAKE_SNI)`).

Using random values for `random`, `session_id`, and `key_share` on each connection makes each injected packet unique and harder to fingerprint or blocklist.

---

## 5. The 1ms Delay in Injection

In `fake_send_thread`, there is an explicit `time.sleep(0.001)` before the fake packet is sent:

```python
def fake_send_thread(self, packet: Packet, connection: FakeInjectiveConnection):
    time.sleep(0.001)
    ...
    self.w.send(packet, True)  # reinjection=True
```

This small delay is intentional. Without it, the fake packet would be sent before the normal ACK that completed the three-way handshake, which could confuse the remote server's TCP stack. The 1ms gap ensures the handshake ACK is delivered first, so the connection is fully established before the decoy arrives.

---

## 6. The `reinjection=True` Flag

`self.w.send(packet, True)` vs `self.w.send(packet, False)`:

- **`False` (normal send)**: WinDivert re-injects the packet back into the same network layer. The original packet was captured and removed from the network stack; this puts it back.
- **`True` (reinjection)**: WinDivert injects the packet as a completely new packet, bypassing the normal capture filter. This is used for the fake packet because it must be treated as a fresh segment, not the re-release of a captured one.

---

## 7. Why Only `wrong_seq`? (And What Was Planned)

The codebase contains commented-out stubs for a `wrong_checksum` bypass method. A wrong-checksum injection would send a packet with a valid sequence number but an invalid TCP checksum. Some DPI systems skip checksum validation for performance; again, the real TCP stack would discard the corrupted segment. However, this is not implemented in the current version.

An `http` data mode was also planned (sending HTTP-shaped fake payloads rather than TLS). This would target DPI systems that allow HTTP traffic based on recognising HTTP request patterns.

---

## 8. Limitations and Caveats

| Limitation | Explanation |
|------------|-------------|
| Windows only | Requires WinDivert kernel driver; not portable to Linux/macOS |
| Administrator required | WinDivert requires elevated privileges to install and use |
| Single upstream server | `CONNECT_IP` and `CONNECT_PORT` are static in `config.json`; there is no DNS resolution or dynamic routing |
| DPI-system dependent | The `wrong_seq` technique only works against DPI that does not validate TCP sequence numbers before classifying SNI |
| VLESS / ESNI not implemented | Commented-out code shows future intent for VLESS protocol parsing and per-UUID configuration maps |
| No IPv6 support currently | `get_default_interface_ipv6` exists but is not wired into `main.py` |
| 2-second timeout | If the fake ACK is not received within 2 seconds, the connection is dropped |
