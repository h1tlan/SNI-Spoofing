# Setup and operation

## Environment requirements

### Python

The repository is a Python project. No package metadata declares a minimum Python
version, but the code uses modern type annotations such as `dict[tuple, ...]`,
which require Python 3.9 or newer.

### Dependencies

`requirements.txt` contains:

```text
pydivert>=3.1.0
```

`pydivert` is a Python wrapper around WinDivert, a packet capture/divert driver
for Windows. Because of that dependency, this project is intended to run in an
environment where WinDivert is supported and where the process has permission to
capture, modify, and reinject packets.

Install Python dependencies with:

```bash
python -m pip install -r requirements.txt
```

### Privileges

Packet interception and reinjection usually require elevated privileges. Run the
program from an administrator/elevated shell on supported platforms.

### Platform note

Although the repository can be inspected on Linux or macOS, its runtime packet
injection layer depends on WinDivert via `pydivert`. In practice, the complete
program is expected to run on Windows, not on a standard Linux host.

## Configuration

Runtime settings live in `config.json`:

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 40443,
  "CONNECT_IP": "188.114.98.0",
  "CONNECT_PORT": 443,
  "FAKE_SNI": "auth.vercel.com"
}
```

### Fields

| Field | Meaning |
| --- | --- |
| `LISTEN_HOST` | Local address the proxy binds for incoming TCP clients. `0.0.0.0` means all IPv4 interfaces. |
| `LISTEN_PORT` | Local TCP port the proxy listens on. |
| `CONNECT_IP` | Remote IPv4 address the proxy connects to for every accepted client connection. |
| `CONNECT_PORT` | Remote TCP port. The default is `443`, matching TLS/HTTPS traffic. |
| `FAKE_SNI` | Hostname inserted into the injected TLS ClientHello SNI extension. |

### Derived runtime settings

`main.py` also defines fixed constants that are not currently read from the
configuration file:

```python
DATA_MODE = "tls"
BYPASS_METHOD = "wrong_seq"
```

Their current meanings are:

- `DATA_MODE = "tls"`: generate a TLS ClientHello payload with `ClientHelloMaker`.
- `BYPASS_METHOD = "wrong_seq"`: inject fake data by rewriting the TCP sequence
  number so the remote host acknowledges the fake segment without advancing the
  application's real socket stream.

No other data modes or bypass methods are implemented in the active code path.

## Running the program

From the repository root:

```bash
python main.py
```

Startup behavior:

1. `main.py` loads `config.json` from the script/executable directory.
2. It resolves the local IPv4 address that would be used to reach `CONNECT_IP`.
3. It builds a WinDivert filter for TCP packets between that local address and
   `CONNECT_IP`.
4. It starts `FakeTcpInjector.run()` in a daemon thread.
5. It starts the `asyncio` TCP listener on `LISTEN_HOST:LISTEN_PORT`.

When a client connects to the local listener, the program opens an outbound TCP
connection to `CONNECT_IP:CONNECT_PORT`, monitors the initial handshake packets,
injects the fake TLS ClientHello, waits for the expected acknowledgement, and
then begins relaying bytes.

## How to use it as a local proxy target

The project does not implement HTTP CONNECT, SOCKS, VLESS, or any full proxy
protocol in the active code. A local client must connect directly to
`LISTEN_HOST:LISTEN_PORT` and speak the application protocol expected by the
configured remote endpoint.

There is commented-out VLESS parsing logic in `main.py`, but it is disabled and
the referenced parser module is not present in the repository.

## Troubleshooting

### `ModuleNotFoundError: No module named 'pydivert'`

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

### WinDivert or driver errors

Check that:

- the program is running on a supported Windows environment;
- the process has administrator/elevated privileges;
- WinDivert can be loaded by `pydivert`;
- another process is not preventing packet diversion with the same filter.

### Program exits or connections close during handshake

The fake injection path is intentionally strict. It closes both sockets if it
sees packet ordering or sequence/acknowledgement values that differ from the
expected TCP three-way handshake plus immediate ACK pattern.

Possible causes include:

- packet loss or retransmission during the beginning of the connection;
- a local firewall, VPN, proxy, or security product altering packets;
- connecting to a remote endpoint that behaves differently than expected;
- IPv6 traffic, which is not supported by the current active path;
- using a hostname instead of the configured IPv4 `CONNECT_IP`.

### Listener bind failure

Check that `LISTEN_PORT` is free and that the account can bind to
`LISTEN_HOST:LISTEN_PORT`.

### Empty local interface address

`get_default_interface_ipv4(CONNECT_IP)` returns an empty string if the UDP
route probe fails. In that case the outbound socket bind and WinDivert filter
will not work correctly. Confirm the machine has an IPv4 route to `CONNECT_IP`.

## Packaging note

`get_exe_dir()` supports both normal Python execution and PyInstaller-style
frozen executables:

- normal script: use the directory containing `main.py`;
- frozen executable: use the directory containing `sys.executable`.

`config.json` must be located in that directory.
