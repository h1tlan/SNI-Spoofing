# 1. Overview

## What is this project?

**SNI‑Spoofing** is a Windows‑oriented user‑space tool that circumvents
Deep‑Packet‑Inspection (DPI) censorship that works by reading the **Server
Name Indication (SNI)** field of a TLS `ClientHello`. It does so by injecting
a forged `ClientHello` containing a **benign SNI** in front of the real
traffic, while ensuring the destination server never actually consumes that
forged packet. The DPI is fooled into classifying the flow as benign, and the
real TLS handshake then proceeds untouched.

The repository is small and self‑contained:

```
.
├── main.py                  # entry point and async TCP relay
├── fake_tcp.py              # packet‑level fake injection logic
├── injecter.py              # base WinDivert capture/inject loop
├── monitor_connection.py    # per‑connection state tracker
├── config.json              # runtime configuration
├── requirements.txt         # Python dependencies (pydivert)
├── utils/
│   ├── network_tools.py     # default interface IP discovery
│   └── packet_templates.py  # TLS ClientHello / ServerHello builders
└── README.md                # short Persian/English README + donation info
```

## Why does it exist?

In several countries, ISPs use DPI middleboxes that read the cleartext
**SNI** extension of the TLS `ClientHello` and either:

* drop / reset connections to blocked SNIs, or
* decide whether to throttle / reroute the flow based on the SNI.

Because the SNI is sent in the clear during the very first TLS handshake
record, traditional encryption (TLS 1.2 / 1.3 without ECH) does not protect
it. Many bypass tools therefore try to **desynchronise** the DPI’s view of
the TCP stream so that it parses the wrong bytes when it hits the SNI field.

This project implements one such desynchronisation technique, commonly known
as **TCB desync via wrong‑sequence packet injection**.

## Threat model

* **Adversary:** stateful DPI on the path between client and server. It can
  see, reorder, and possibly drop packets, but it does not perform deep TCP
  state tracking that would catch a single wrong‑sequence packet (most
  middleboxes do not, for performance reasons).
* **Goal:** prevent the DPI from observing the **real** SNI that the client
  is going to negotiate with the server, while still successfully completing
  the TLS handshake with that server.
* **Out of scope:** end‑to‑end secrecy of the conversation (that is provided
  by TLS itself), and adversaries that perform full TCP reassembly with
  strict window enforcement.

## Position in the broader ecosystem

This is conceptually similar to tools such as **GoodbyeDPI**, **zapret**,
**SpoofDPI**, and **PowerTunnel**. The specific trick used here — a single
forged TLS `ClientHello` with an out‑of‑window sequence number — is one of
the simplest and most effective variants of TCB desync.

The project is intended to be paired with proxy clients (e.g. VLESS / Xray /
V2Ray) that point their outbound TCP at this local proxy, but it can also be
used as a generic local‑forwarder to a fixed `(IP, port)` destination
configured via `config.json`.
