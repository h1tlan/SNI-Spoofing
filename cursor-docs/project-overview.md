# Project overview

## What this project is

This repository contains a small Python project called **SNI-Spoofing**. The README describes its purpose as:

> Bypass DPI with IP/TCP-Header manipulation

At a technical level, the project is a local TCP proxy plus a packet interceptor. It listens on a local TCP port, connects to a configured remote IP and port, injects a crafted TLS ClientHello packet with a configured Server Name Indication (SNI), then relays application traffic between the original client and the remote server.

The project is not a general-purpose HTTP or SOCKS proxy. The currently active code path is hard-coded for:

- IPv4 TCP only.
- TLS-shaped fake data only.
- One bypass method: `wrong_seq`.
- One configured upstream target from `config.json`.
- WinDivert/pydivert packet interception.

The code includes commented-out scaffolding for VLESS-like request parsing and per-connection destination selection, but that logic is not active in the current repository state.

## Why SNI matters

SNI is a TLS extension sent by clients during the TLS ClientHello. It tells a server which hostname the client wants to connect to before encrypted traffic begins. Some network middleboxes and DPI systems inspect the ClientHello, including the SNI, to classify, filter, or route traffic.

This project creates a fake ClientHello containing the configured `FAKE_SNI` value and injects it at the TCP packet level near the beginning of a connection. The design goal is to make an observer see a specific TLS-looking SNI-bearing payload while still allowing the local application connection to proceed afterward.

## High-level behavior

The program performs these steps:

1. Load `config.json`.
2. Determine the local IPv4 address used to reach the configured remote IP.
3. Start a WinDivert packet interception thread for TCP traffic between the local interface IP and the configured remote IP.
4. Open an asyncio TCP listener on `LISTEN_HOST:LISTEN_PORT`.
5. For every accepted local client connection:
   - Build fake TLS ClientHello bytes containing `FAKE_SNI`.
   - Open a non-blocking outbound TCP socket to `CONNECT_IP:CONNECT_PORT`.
   - Register that outbound TCP 4-tuple in a shared connection table.
   - Let the WinDivert thread observe the TCP handshake.
   - After the outbound ACK that completes the handshake, inject the fake ClientHello with an intentionally manipulated sequence number.
   - Wait for an expected ACK pattern from the remote side.
   - Stop monitoring that connection.
   - Relay bytes bidirectionally between the inbound and outbound sockets.

## Repository layout

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── config.json
├── main.py
├── fake_tcp.py
├── injecter.py
├── monitor_connection.py
└── utils/
    ├── network_tools.py
    └── packet_templates.py
```

## Main components

| Component | Purpose |
| --- | --- |
| `main.py` | Entry point, config loading, TCP listener, per-client connection handling, relay loops, and packet injector startup. |
| `fake_tcp.py` | Defines connection-specific fake injection state and implements the packet-level injection state machine. |
| `injecter.py` | Abstract WinDivert packet loop wrapper. |
| `monitor_connection.py` | Stores TCP 4-tuple, sequence tracking, and synchronization state for a monitored connection. |
| `utils/network_tools.py` | Detects the local interface IP used to reach a target address. |
| `utils/packet_templates.py` | Builds and parses TLS-like ClientHello/ServerHello byte templates. |
| `config.json` | Runtime configuration for listener address, upstream endpoint, and fake SNI. |
| `requirements.txt` | Python dependency list; currently only `pydivert>=3.1.0`. |

## Runtime model

The runtime combines two concurrency models:

- `asyncio` handles local TCP accept/connect/relay operations.
- A background `threading.Thread` runs the blocking WinDivert packet capture loop.

The two parts communicate through:

- A shared dictionary named `fake_injective_connections`.
- `threading.Lock` instances stored on each monitored connection.
- `asyncio.Event` objects signaled from the WinDivert thread with `loop.call_soon_threadsafe(...)`.

## Platform expectations

Although the current workspace is Linux, the packet interception dependency is `pydivert`, which wraps WinDivert. WinDivert is a Windows packet capture/divert driver. Running the full packet injection behavior therefore requires a compatible Windows environment with the WinDivert driver available and sufficient privileges.

The Python code itself uses standard sockets and asyncio, but the central injection feature depends on pydivert/WinDivert behavior.

## Licensing

The repository includes the GNU General Public License version 3 (`LICENSE`). Any distribution or modification should follow GPLv3 obligations.
