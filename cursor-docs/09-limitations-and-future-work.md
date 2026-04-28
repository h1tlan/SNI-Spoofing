# 9. Limitations and future work

## 9.1 Current limitations

* **Windows‑only.** The whole packet‑interception path uses WinDivert via
  `pydivert`. There is no Linux/macOS equivalent in this repo.
* **One destination at a time.** `CONNECT_IP` and `CONNECT_PORT` are fixed
  in `config.json`, and the WinDivert filter is scoped to them. Real
  multi‑destination operation requires either a wider filter (and a richer
  per‑connection key) or a per‑destination injector instance.
* **Hard‑coded `FAKE_SNI`.** Every connection uses the same decoy. Picking a
  per‑flow decoy (e.g. randomised, or chosen from a list) would be more
  robust against simple statistical detection.
* **Single bypass method.** Only `wrong_seq` is implemented. The code
  contains placeholders for other methods (`wrong_checksum`, etc.).
* **No IPv6 path.** `INTERFACE_IPV6` and the IPv6 helper exist but the
  injector pipeline assumes IPv4. Adding IPv6 means a second WinDivert
  filter and tweaks to the packet builders.
* **No protocol parsing.** The disabled VLESS handshake parsing means the
  proxy cannot validate clients or pick a destination per‑request. Anyone
  who can reach `LISTEN_HOST:LISTEN_PORT` gets a free relay to
  `CONNECT_IP:CONNECT_PORT`.
* **Detection surface.** The forged ClientHello is bit‑for‑bit identical
  across all flows (only the random fields and SNI vary). A DPI that
  computes JA3/JA4‑style fingerprints will see the same hash repeatedly,
  which is itself an anomaly.
* **Strict middleboxes.** A DPI that performs full TCP reassembly with
  strict left‑edge enforcement will discard the forged ClientHello along
  with the server, defeating the trick. Newer state‑machine‑driven
  censors are increasingly resistant.
* **No retries.** If the forged ClientHello is lost, no fall‑back path
  exists; the asyncio side simply times out after 2 seconds and tears the
  connection down.
* **Hard‑coded constants.** `DATA_MODE = "tls"` and
  `BYPASS_METHOD = "wrong_seq"` are not in `config.json`.

## 9.2 Reasonable next steps

In rough order of usefulness:

1. **Surface `BYPASS_METHOD` in `config.json`** and implement
   `wrong_checksum`, `tcp_split`, and `tls_record_split` as alternative
   methods. The `FakeTcpInjector` already has clear extension points.
2. **Enable VLESS / Xray protocol parsing** so that the destination and
   even the `FAKE_SNI` can be selected per connection, and add an
   authentication map (UUID → policy).
3. **Add IPv6 support** — duplicate the discovery / filter / injector for
   `INTERFACE_IPV6`.
4. **Randomise the ClientHello template per session** — different cipher
   orderings, GREASE values, ALPN sets — to defeat fingerprinting.
5. **Port to Linux** using NFQUEUE (`netfilterqueue`) or AF_PACKET. The
   class hierarchy (`TcpInjector` / `FakeTcpInjector`) is small enough
   that swapping the backend is straightforward.
6. **Add tests.** A unit test for `ClientHelloMaker.parse_client_hello`
   would already be very valuable; a localhost end‑to‑end smoke test that
   stands up a TCP echo server, runs the proxy, and asserts that bytes
   round‑trip would catch most regressions.
7. **Logging / metrics** — currently unexpected packets are logged via
   `print`; switching to `logging` and emitting counters
   (success / unexpected / timeout) would help operators.
8. **Release packaging.** A pre‑built signed EXE plus a small GUI would
   make it usable for non‑developers.

## 9.3 Things that are *intentionally* not in scope

* End‑to‑end encryption beyond what TLS already provides — the project
  does not aim to replace V2Ray/Xray.
* User authentication or rate‑limiting — these belong in the proxy
  client/server pair, not in a DPI‑bypass shim.
* DNS handling — name resolution is the responsibility of whichever proxy
  client connects to this tool. The tool itself only deals with a fixed
  IP/port pair.
