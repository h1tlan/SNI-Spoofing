# Project overview

## What this project is

This repository is a small Python networking project named **SNI-Spoofing**.
The short description in `README.md` says:

> Bypass DPI with IP/TCP-Header manipulation

Based on the source code, the project appears to be a **local TCP proxy**
combined with a **packet interception/injection component**. Its main idea is:

1. accept a local TCP connection,
2. open a real TCP connection to a configured remote IP and port,
3. observe the TCP handshake at packet level,
4. inject a synthetic TLS ClientHello containing a chosen SNI value, and
5. once that packet-level step succeeds, relay data between the local client and
   the real upstream socket.

The implementation suggests that the injected TLS handshake data is intended to
influence how network inspection systems classify the connection.

## What problem it appears to solve

The code is built around the assumption that some networks perform filtering or
classification using packet-level and TLS-level signals. The repository tries to
change those signals by:

- constructing a custom TLS ClientHello with a configurable **fake SNI**,
- injecting that data at a specific stage in the TCP handshake, and
- using a `wrong_seq` sequence-number technique so the injected payload is seen
  differently by different parties on the network path.

The user-facing result is meant to be a local listener that forwards traffic to
an upstream destination while performing that handshake manipulation first.

## High-level behavior

The project has two major runtime halves:

### 1. Async socket proxy

Implemented in `main.py`:

- loads `config.json`,
- determines the local interface IPv4 address used to reach the configured
  upstream IP,
- starts a TCP listener on `LISTEN_HOST:LISTEN_PORT`,
- accepts local client connections,
- opens an outbound socket to `CONNECT_IP:CONNECT_PORT`, and
- relays bytes in both directions after the injection stage completes.

### 2. Packet interception and injection

Implemented across `injecter.py`, `fake_tcp.py`, and `monitor_connection.py`:

- creates a `WinDivert` capture handle with a filter that matches traffic
  between the selected local interface address and the configured upstream IP,
- tracks per-connection handshake state,
- recognizes the SYN, SYN-ACK, and ACK sequence of the TCP handshake,
- injects a fake PSH packet containing a generated TLS ClientHello, and
- signals back to the asyncio code when the expected acknowledgment is observed.

## Important implementation characteristics

## It is strongly tied to Windows packet interception

Although this workspace is currently on Linux, the code depends on
`pydivert.WinDivert`, which is a Windows-specific packet interception mechanism.
That means the repository, as written, is operationally centered on Windows.

## It is intentionally small and specialized

This is not a large framework or a general-purpose proxy server. The repository
contains only a handful of source files, one dependency in
`requirements.txt`, and a very focused implementation path.

## It is partly hard-coded

The active code path is largely fixed to:

- TLS mode (`DATA_MODE = "tls"`),
- one bypass method (`BYPASS_METHOD = "wrong_seq"`),
- one configured remote IP and port from `config.json`, and
- one fake SNI value from `config.json`.

There are commented sections that suggest the author may have planned more
dynamic behavior, such as parsing VLESS protocol input and selecting behavior
per UUID, but that logic is not active in the current repository state.

## It is closer to a proof-of-concept or narrow utility than a polished product

Evidence for that conclusion includes:

- minimal README documentation,
- no tests,
- no CI configuration,
- no packaging metadata,
- hard-coded control values, and
- several commented-out feature paths that are not finished.

## Main runtime path

At a high level, the active program flow is:

1. `main.py` loads configuration.
2. It computes the local source IPv4 address with
   `get_default_interface_ipv4(CONNECT_IP)`.
3. It starts a background `FakeTcpInjector` thread.
4. It listens for local TCP clients.
5. For each client, it generates a fake TLS ClientHello using
   `ClientHelloMaker`.
6. It opens an outbound TCP socket to the configured upstream destination.
7. The injector watches the handshake packets for that socket.
8. After the handshake ACK, the injector sends a synthetic packet carrying the
   fake TLS payload with adjusted sequence numbers.
9. When an expected ACK is seen, the injector notifies the asyncio task.
10. The main code begins normal bidirectional relay between the client and the
    upstream socket.

## What is not present

Several things are notably absent from the repository:

- no command-line interface,
- no test suite,
- no service manager or installer,
- no Linux packet interception backend,
- no formal deployment instructions,
- no detailed error recovery or observability tooling.

## Practical reading guidance

If you want to understand the project quickly, read the files in this order:

1. `main.py`
2. `fake_tcp.py`
3. `injecter.py`
4. `utils/packet_templates.py`
5. `monitor_connection.py`
6. `utils/network_tools.py`
7. `config.json`

That sequence follows the runtime from startup, through handshake manipulation,
to supporting utilities.
