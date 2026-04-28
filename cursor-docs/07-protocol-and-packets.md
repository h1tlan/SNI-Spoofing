# 7. Protocol details — TLS template & TCP state machine

## 7.1 The forged TLS 1.3 ClientHello

`utils/packet_templates.py:ClientHelloMaker` produces a **fixed‑size,
TLS 1.3** ClientHello. The static template was extracted from a real
capture and contains:

* TLS record header `16 03 01 02 00` (length `0x0200` = 512 bytes of
  handshake).
* Handshake header `01 00 01 fc` (ClientHello, length `0x01fc` = 508).
* Legacy version `03 03` (TLS 1.2 on the wire, as required).
* Cipher suites: `1302 1303 1301 c02c c030 c02b c02f cca9 cca8 c024
  c028 c023 c027 009f 009e 006b 0067 00ff` — modern TLS 1.3 + ECDHE‑RSA
  ciphers.
* Extensions in this order:
  * `server_name`           (SNI, **dynamic** — `target_sni`)
  * `ec_point_formats`
  * `supported_groups`      (`x25519`, `secp256r1`, `secp384r1`, …)
  * `session_ticket`
  * `application_layer_protocol_negotiation` (`h2`, `http/1.1`)
  * `encrypt_then_mac`
  * `extended_master_secret`
  * `signature_algorithms`
  * `supported_versions`    (`tls1.3`, `tls1.2`)
  * `psk_key_exchange_modes`
  * `key_share`             (**dynamic** — `key_share`, X25519)
  * `padding`               (**dynamic** — keeps total length constant)

### Dynamic fields

```python
get_client_hello_with(rnd, sess_id, target_sni, key_share)
```

Splices the four user‑supplied fields into the right offsets. The padding
extension is then appended with size `219 − len(target_sni)`, so the
final byte count is always exactly **517 bytes**. That stable size is
useful because:

* TCP MSS is large enough to fit it in a single segment, avoiding TCB
  fragmentation that some DPIs handle differently.
* It makes the output trivially fingerprintable as "modern Chrome‑like
  ClientHello" by tools that *do* match on these heuristics.

### Why TLS 1.3 specifically

Many DPIs special‑case TLS 1.3 (because that's what most browsers send
today). Sending TLS 1.0/1.2 might raise suspicion. The template is shaped
exactly like a Firefox/Chromium negotiation.

## 7.2 The TCP state machine maintained by `FakeTcpInjector`

The injector recognises only a small subset of TCP states; anything
outside that subset triggers `on_unexpected_packet`.

```
                              outbound SYN  (no ACK/RST/FIN, ack_num=0, payload empty)
                              ── records syn_seq ──►  PASS
                              
                                inbound SYN/ACK (ack_num == syn_seq+1, payload empty)
                              ── records syn_ack_seq ──►  PASS

                              outbound ACK   (seq=syn_seq+1, ack=syn_ack_seq+1)
                              ── PASS, then schedule fake_send_thread
                                   sets sch_fake_sent

   fake_send_thread:
     ── builds out‑of‑window TLS CH, sets fake_sent
     ── INJECT (out)

                                inbound ACK   (seq=syn_ack_seq+1, ack=syn_seq+1, fake_sent)
                              ── monitor=False, signal asyncio  ──►  done
```

Any outbound packet seen *after* `sch_fake_sent` is unexpected — by then
control has been handed off and the connection should already be in
`monitor=False` mode. A race window exists between scheduling the fake
thread and disabling `monitor`; the `thread_lock` plus the
`if not connection.monitor: return` guard close it.

## 7.3 Why mutate the captured ACK packet?

Recreating an entire IP+TCP packet from scratch is doable but error‑prone
(checksums, options, ECN bits, etc.). The injector instead **reuses the
genuine outbound ACK** — its 4‑tuple, IP options, TTL, TCP options and
window are all already correct. Three small mutations are enough to turn
it into the forged ClientHello:

1. `tcp.psh = True` so most TLS parsers treat it as a complete record.
2. `ip.packet_len += len(payload)` to make room for the new bytes.
3. `tcp.payload = fake_data`.

`pydivert` recomputes the IP/TCP checksum on `Packet` setattr access (or
on `WinDivert.send`), so checksums are always valid. `ipv4.ident` is
bumped by 1 to avoid duplicate `IP.ID` triggers in any flow tracker that
deduplicates by it.

## 7.4 Sequence number arithmetic

```text
   captured ACK:        seq = S0+1, ack = R0+1, payload = empty
   forged CH:           seq = (S0+1) - N
                        ack = R0+1
                        payload length = N
```

Where `N == len(fake_data) == 517`. Therefore the forged segment occupies
sequence numbers `[S0+1-517, S0+1)`. Those are *behind* the server’s
RCV.NXT, so:

* the server treats the segment as a duplicate of already‑acknowledged
  data → silently dropped → no impact on the server TCB,
* but most DPIs do not enforce strict left‑edge windows, so they parse it
  and read the SNI.

The very next legitimate write from the local kernel uses `seq = S0+1`
again (because nothing has changed from the kernel's point of view), so
the server happily processes it and the real handshake proceeds.

## 7.5 `ipv4.ident` and other fingerprintable bits

Bumping `ident` is a small but important detail: some flow inspectors
deduplicate retransmissions by `(ipid, seq)`. If the forged packet shared
`ipid` with the real ACK we just sent, an inspector might collapse them
and miss the SNI. Adding 1 keeps things looking like distinct datagrams.

The TCP timestamps (if present) are *not* recomputed — they’re inherited
from the real ACK. In practice, DPIs don’t care, and the server discards
the segment before timestamp processing anyway.
