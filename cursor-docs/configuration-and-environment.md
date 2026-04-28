# Configuration and environment

## Configuration file

The runtime configuration lives in `config.json` in the repository root. It is
loaded immediately when `main.py` starts.

Current example values:

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 40443,
  "CONNECT_IP": "188.114.98.0",
  "CONNECT_PORT": 443,
  "FAKE_SNI": "auth.vercel.com"
}
```

## Meaning of each key

### `LISTEN_HOST`

The local address the program binds to when accepting incoming TCP connections.

- `0.0.0.0` means "listen on all IPv4 interfaces".

### `LISTEN_PORT`

The local TCP port on which the proxy listens for clients.

### `CONNECT_IP`

The upstream destination IP address for the real outbound socket. This is also
used to build the packet capture filter for the injection thread.

### `CONNECT_PORT`

The upstream TCP port used for the outbound connection. The example uses `443`,
which fits the TLS-oriented behavior of the code.

### `FAKE_SNI`

The hostname inserted into the generated TLS ClientHello packet by
`ClientHelloMaker.get_client_hello_with(...)`.

In `main.py` it is encoded to bytes immediately:

```python
FAKE_SNI = config["FAKE_SNI"].encode()
```

## Derived runtime values

Not every important value comes directly from the config file.

### `INTERFACE_IPV4`

Computed by:

```python
INTERFACE_IPV4 = get_default_interface_ipv4(CONNECT_IP)
```

This uses a UDP socket trick in `utils/network_tools.py` to determine which
local IPv4 address would be used to reach the configured upstream IP. That
address is then used to:

- bind the outbound socket, and
- build the WinDivert filter string.

### `DATA_MODE`

Set in code to:

```python
DATA_MODE = "tls"
```

No other active mode exists in the repository.

### `BYPASS_METHOD`

Set in code to:

```python
BYPASS_METHOD = "wrong_seq"
```

The code contains comments hinting at a possible `"wrong_checksum"` method, but
it is not implemented.

## Dependencies

The repository declares one Python dependency in `requirements.txt`:

```txt
pydivert>=3.1.0
```

### What that means in practice

`pydivert` is a Python wrapper around WinDivert, a Windows packet capture and
packet injection driver/API. This dependency is central to the project:

- `injecter.py` imports `WinDivert` and `Packet`,
- `fake_tcp.py` manipulates captured packets and reinjects them.

Without WinDivert support, the project cannot perform its core function.

## Platform assumptions

## Windows is the intended runtime platform

Even though the code is plain Python, the active packet interception path relies
on `pydivert.WinDivert`. That is a strong signal that the project is intended to
run on Windows.

If you try to run this repository in a Linux environment as-is, you should
expect the packet interception portion to fail because the required backend is
missing.

## Privileged networking is likely required

Packet capture/injection systems commonly require elevated privileges and access
to system packet filtering infrastructure. The repository does not include an
installer or environment validator, so those requirements are implicit rather
than documented in code.

## Operational caveats

### Limited configurability

The current code is not a generic proxy that accepts arbitrary upstream
destinations. The active path always uses the single configured destination in
`config.json`.

### No safety checks around config content

`main.py` reads configuration keys directly by name. Missing keys or malformed
values will raise runtime exceptions during startup or connection handling.

### The TLS ClientHello is template-based

The fake TLS message is not assembled by a full TLS stack. Instead, a mostly
static binary template in `utils/packet_templates.py` is patched with:

- a random 32-byte TLS random,
- a random 32-byte session id,
- the configured target SNI,
- a random 32-byte key share.

This means behavior is tightly coupled to the hard-coded template layout.

### The implementation tracks a narrow handshake path

`FakeTcpInjector` expects a very specific sequence of packets:

1. outbound SYN,
2. inbound SYN-ACK,
3. outbound ACK,
4. injected fake data packet,
5. inbound ACK for that state.

Unexpected packet patterns cause the connection to be closed.

## Deployment maturity

The repo does not currently include:

- installation instructions,
- environment validation scripts,
- a dependency lock file,
- service unit files,
- containerization assets,
- automated tests,
- CI pipelines.

That suggests the project should be treated as a specialized code artifact
rather than a production-ready deployable package.
