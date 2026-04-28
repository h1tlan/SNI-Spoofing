# 04 - Configuration and Operation

## Configuration file: `config.json`

Current schema (as used in code):

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 40443,
  "CONNECT_IP": "188.114.98.0",
  "CONNECT_PORT": 443,
  "FAKE_SNI": "auth.vercel.com"
}
```

## Field-by-field reference

### `LISTEN_HOST` (string)

Local bind IP for the relay listener.

- `"0.0.0.0"` means listen on all IPv4 interfaces.
- If changed to a specific local interface IP, only that interface is accepted.

### `LISTEN_PORT` (integer)

Local TCP port where clients connect to this process.

### `CONNECT_IP` (string, IPv4 literal)

Remote destination IP for outbound socket connect.

Important implementation detail:

- current code connects by IP directly (not hostname),
- WinDivert filter is also built with this IP,
- this value participates in local-interface detection (`get_default_interface_ipv4(CONNECT_IP)`).

### `CONNECT_PORT` (integer)

Remote destination TCP port (commonly `443` in current config).

### `FAKE_SNI` (string)

Hostname inserted into crafted fake TLS ClientHello packet.

Runtime conversion:

- loaded as Python string,
- encoded to bytes once: `FAKE_SNI = config["FAKE_SNI"].encode()`.

## Hard-coded runtime options (not in config)

Two behavior selectors are currently constants in `main.py`:

- `DATA_MODE = "tls"`
- `BYPASS_METHOD = "wrong_seq"`

Only this combination is currently implemented in live code paths.

## Dependency and platform requirements

From `requirements.txt`:

- `pydivert>=3.1.0`

Operationally, this implies:

- WinDivert driver + Windows-compatible packet interception environment,
- sufficient privileges to open WinDivert and capture/inject packets.

## Startup behavior summary

When process starts:

1. config file is loaded relative to executable/script path,
2. local egress interface IPv4 is autodetected,
3. WinDivert packet loop starts in a daemon thread,
4. TCP listener starts and handles clients asynchronously.

## How to run (conceptual)

Typical sequence:

1. install dependencies:
   - `pip install -r requirements.txt`
2. verify `config.json` values.
3. run:
   - `python main.py`
4. point client traffic to `LISTEN_HOST:LISTEN_PORT`.

## Operational checks

At runtime, successful flow typically means:

1. incoming client accepted,
2. outbound connect succeeds,
3. packet injector sees expected SYN/SYN-ACK/ACK flow,
4. fake payload ack event arrives (`fake_data_ack_recv`),
5. relay loop carries bidirectional data.

Failure indicators include:

- immediate connection close after accept/connect,
- packet-state mismatch logs from `on_unexpected_packet`,
- timeout while waiting for `t2a_event`.

## Safety/usage notes

- This code performs low-level packet manipulation; run only in environments where you control legal and policy compliance.
- Incorrect filter/IP configuration can break normal traffic or make connection tracking ineffective.
- Keepalive settings are tuned aggressively; adjust carefully if interoperability issues appear in some networks.
