# 8. Glossary

| Term | Definition |
|------|------------|
| **DPI** (Deep Packet Inspection) | A class of middlebox that goes beyond IP/TCP headers to look at application‑layer payloads, e.g. TLS handshakes, HTTP host headers, DNS queries. |
| **SNI** (Server Name Indication) | A TLS extension sent in the cleartext `ClientHello` that tells the server which hostname the client wants to connect to. Visible to any on‑path observer until ECH is widely deployed. |
| **TCB** (Transmission Control Block) | The per‑connection state held by a TCP endpoint: sequence numbers, window sizes, timers, etc. |
| **TCB desync** | Any technique that causes two observers of the same TCP flow (typically the server and a middlebox) to disagree on the connection state, so one of them parses bytes the other never delivers. |
| **`wrong_seq`** | This project’s name for one specific TCB‑desync recipe: send a forged TLS ClientHello with a `seq` that lies just before the sender’s `SND.NXT`, so the server ignores it but the middlebox parses it. |
| **`wrong_checksum`** | A related recipe (mentioned but not implemented here): send a forged ClientHello with a deliberately wrong TCP checksum so the server drops it but the middlebox, which often skips checksum validation, accepts it. |
| **WinDivert** | A Windows kernel driver that lets user‑mode programs capture, modify, drop, and re‑inject packets matching a filter. Comparable to Linux’s NFQUEUE. |
| **`pydivert`** | The Python binding for WinDivert used in this project. |
| **`Packet`** | A `pydivert` object representing a captured packet, with mutable IP/TCP fields and automatic checksum recomputation. |
| **`asyncio.Event`** | An event object that can be `await`ed and `set()`. Used here so the WinDivert thread can wake the asyncio task once the post‑fake ACK is observed. |
| **`call_soon_threadsafe`** | The asyncio API used to safely schedule a callback on the event loop from another thread. |
| **VLESS / Xray / V2Ray** | Proxy protocols/clients commonly paired with this tool to provide an actual encrypted tunnel. The proxy here only handles SNI spoofing; the encrypted payload is whatever the client puts on the wire. |
| **ECH** (Encrypted Client Hello) | A TLS extension that hides the SNI inside an encrypted envelope. When ECH is used end‑to‑end, SNI‑based DPI becomes ineffective and tools like this one are unnecessary. |
