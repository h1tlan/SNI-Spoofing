# 01 - Project Overview

## What this project is

This repository implements a Python-based TCP relay that combines:

1. A local listener socket (accepts client connections).
2. A normal outbound TCP connection to a configured remote endpoint.
3. Low-level packet interception/injection (via WinDivert/`pydivert`) during the connection bootstrap phase.

The project name (`SNI-Spoofing`) and code behavior indicate the core idea is to send crafted TLS-like handshake bytes (with configurable fake SNI) at a very specific point in TCP setup, then continue with regular byte relaying if the transition succeeds.

## Primary design goal (as reflected in code)

The code is engineered to alter the early observable traffic pattern of a TCP/TLS flow before transparent relay starts. It does this by:

- creating a synthetic TLS ClientHello payload (`ClientHelloMaker`),
- injecting it with a manipulated TCP sequence number (`BYPASS_METHOD = "wrong_seq"`),
- waiting for a specific acknowledgment pattern from the remote side,
- then switching into standard full-duplex socket forwarding.

## High-level architecture

The runtime has two parallel subsystems:

### 1) Async relay subsystem (`main.py`)

- Accepts inbound TCP sessions on `LISTEN_HOST:LISTEN_PORT`.
- Opens outbound socket to `CONNECT_IP:CONNECT_PORT`.
- Coordinates per-connection lifecycle/state.
- Once pre-relay handshake logic passes, relays bytes in both directions.

### 2) Packet interception subsystem (`fake_tcp.py`, `injecter.py`)

- Runs in a dedicated thread.
- Uses WinDivert filter rules to capture inbound/outbound TCP packets for targeted flows.
- Tracks handshake sequence/ack invariants for each monitored connection.
- Injects crafted packet payload (`fake_data`) and signals success/failure back to async code using `asyncio.Event`.

## Main data/control objects

- `fake_injective_connections` (global dict in `main.py`):
  - key: 4-tuple `(src_ip, src_port, dst_ip, dst_port)`
  - value: `FakeInjectiveConnection`
- `FakeInjectiveConnection`:
  - extends `MonitorConnection` with injection state (`syn_seq`, `syn_ack_seq`, flags, event messaging).

This dictionary is the rendezvous point between:

- the async connection handler (creates/removes tracked entries), and
- packet interception thread (looks up entries by packet direction tuple).

## Supported execution environment (in practice)

Although the host system can run Linux, this specific implementation depends on:

- `pydivert` + WinDivert semantics (`from pydivert import WinDivert`),
- WinDivert filter syntax in `main.py` (`ip.SrcAddr`, `ip.DstAddr`),
- Windows-specific packet interception model.

So the current code is effectively Windows-oriented and may not function on Linux/macOS without substantial replacement of packet-capture/injection backend.

## Repository layout

- `main.py`: entrypoint, listener, connection orchestration, relay loops.
- `fake_tcp.py`: per-connection injection state machine and packet handlers.
- `injecter.py`: abstract TCP injector base around WinDivert.
- `monitor_connection.py`: shared connection metadata/state lock.
- `utils/network_tools.py`: default interface IP discovery helpers.
- `utils/packet_templates.py`: TLS ClientHello/ServerHello template builders/parsers.
- `config.json`: runtime target/listener/fake SNI configuration.
- `requirements.txt`: dependency list (`pydivert`).
- `README.md`: short public summary.

## Intended flow outcome

If everything aligns:

1. inbound local client connects to this relay,
2. relay performs outbound TCP bootstrap plus crafted fake TLS payload injection,
3. remote responds in expected way,
4. relay falls back to normal transparent TCP forwarding.

If any invariant fails, sockets are closed early and the connection is torn down.
