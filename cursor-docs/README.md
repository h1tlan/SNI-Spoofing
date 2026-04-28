# SNI‑Spoofing — Project Documentation

This folder (`cursor-docs/`) contains comprehensive, generated documentation
that explains what this project is, how it works, and how every file fits
together.

> All documents inside `cursor-docs/` were generated to make the codebase
> easier to read, audit, and contribute to.

## Table of Contents

| # | Document | What it covers |
|---|----------|----------------|
| 1 | [`01-overview.md`](./01-overview.md) | High‑level description, goal, and threat model |
| 2 | [`02-how-it-works.md`](./02-how-it-works.md) | Step‑by‑step explanation of the DPI‑bypass technique (`wrong_seq`) |
| 3 | [`03-architecture.md`](./03-architecture.md) | Component diagram and runtime data‑flow |
| 4 | [`04-file-reference.md`](./04-file-reference.md) | Per‑file walk‑through of every Python module |
| 5 | [`05-configuration.md`](./05-configuration.md) | `config.json` fields and tuning |
| 6 | [`06-installation-and-usage.md`](./06-installation-and-usage.md) | Requirements, install, and how to run |
| 7 | [`07-protocol-and-packets.md`](./07-protocol-and-packets.md) | TLS ClientHello template & TCP state machine |
| 8 | [`08-glossary.md`](./08-glossary.md) | DPI / SNI / TCB / WinDivert glossary |
| 9 | [`09-limitations-and-future-work.md`](./09-limitations-and-future-work.md) | Known limitations, platform notes, ideas |

## TL;DR

`SNI‑Spoofing` is a small Python program that runs on the **client machine**
as a local TCP proxy. When a client (browser, V2Ray, etc.) connects to the
proxy, the proxy opens an outbound TCP connection to a real destination and
**injects a single fake TLS `ClientHello`** carrying a decoy SNI
(e.g. `auth.vercel.com`) onto the wire. The fake packet is built with a
deliberately **wrong TCP sequence number** so:

* the **DPI middlebox** on the network parses it and decides the connection
  is for the decoy SNI (allowed), and
* the **real destination server** silently drops it (out of window),
  leaving its TCP state machine untouched.

After this trick, the real client data flows through normally and the DPI no
longer inspects the SNI of the actual TLS handshake — effectively bypassing
SNI‑based blocking.

The implementation relies on
[WinDivert](https://reqrypt.org/windivert.html) (via the
[`pydivert`](https://github.com/ffalcinelli/pydivert) Python binding) to
capture, modify, re‑inject, and drop packets on Windows.

For full details, start with
[`02-how-it-works.md`](./02-how-it-works.md).
