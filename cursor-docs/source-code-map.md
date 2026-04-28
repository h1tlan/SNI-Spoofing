# Source code map

## Repository root

### `main.py`

Primary runtime entry point.

Responsibilities:

- locate and load `config.json`,
- compute the local interface IPv4 address used for the outbound connection,
- build the packet-capture filter,
- start the packet injector in a background thread,
- run the asyncio listener,
- create per-connection state objects, and
- start bidirectional relay after the packet-injection phase succeeds.

This is the best first file to read if you want to understand the application.

### `fake_tcp.py`

Contains the concrete packet-level logic.

Key classes:

- `FakeInjectiveConnection`
- `FakeTcpInjector`

This file implements:

- handshake tracking,
- outbound fake-payload injection,
- validation of expected inbound and outbound packets, and
- cross-thread notification back to the asyncio event loop.

If `main.py` explains orchestration, `fake_tcp.py` explains the core bypass
mechanism.

### `injecter.py`

Defines the abstract packet injector base class:

- wraps `pydivert.WinDivert`,
- opens the interception handle, and
- loops forever receiving packets and dispatching them to `inject(...)`.

`FakeTcpInjector` in `fake_tcp.py` subclasses this file's `TcpInjector`.

### `monitor_connection.py`

Defines the base per-flow tracking object used by the packet injector.

It stores:

- whether the flow should still be monitored,
- initial SYN sequence numbers,
- source and destination addressing information,
- a thread lock, and
- the socket reference.

This file is small but important because it contains the shared state model that
lets the injector reason about one outbound connection.

### `config.json`

Holds the runtime configuration:

- local listen host,
- local listen port,
- upstream IP,
- upstream port,
- fake SNI value.

The current code reads this file at import time in `main.py`.

### `requirements.txt`

Declares one dependency:

- `pydivert>=3.1.0`

That one dependency is central because the project cannot perform its packet
interception behavior without it.

### `README.md`

Very brief original repository readme. It identifies the project name and a
one-line purpose statement, but it does not explain setup or implementation.

### `LICENSE`

GPL v3 license text.

## `utils/`

### `utils/packet_templates.py`

Provides hard-coded TLS template builders.

Key classes:

- `ClientHelloMaker`
- `ServerHelloMaker`

What it does:

- stores fixed hex templates for TLS handshake records,
- injects variable parts such as random bytes, session id, SNI, and key share,
- reconstructs ClientHello and ServerHello byte sequences, and
- includes parsing helpers mostly useful for verification or reverse reading.

The currently active runtime path uses `ClientHelloMaker.get_client_hello_with`.

### `utils/network_tools.py`

Small helper module for identifying the local interface address that would be
used to reach a target IP.

Functions:

- `get_default_interface_ipv4`
- `get_default_interface_ipv6`

Only the IPv4 helper is used in the active code path.

## Important design relationships

### Startup relationship

`main.py` imports:

- `get_default_interface_ipv4` from `utils/network_tools.py`
- `ClientHelloMaker` from `utils/packet_templates.py`
- `FakeInjectiveConnection` and `FakeTcpInjector` from `fake_tcp.py`

### Inheritance relationship

- `MonitorConnection` -> base connection state object
- `FakeInjectiveConnection` -> extends `MonitorConnection`
- `TcpInjector` -> abstract injector base
- `FakeTcpInjector` -> concrete implementation of packet handling

### Threading relationship

- the asyncio event loop runs the listener and byte relay,
- a daemon thread runs `FakeTcpInjector.run`,
- an additional short-lived daemon thread is created per connection to perform
  the delayed fake packet send after the final handshake ACK is observed.

### Shared-state relationship

`main.py` owns a dictionary:

- `fake_injective_connections: dict[tuple, FakeInjectiveConnection]`

The injector thread reads and updates connection objects from that dictionary
while the asyncio task creates and removes them. This is why connection objects
contain a `thread_lock`.

## Suggested reading paths

### To understand the project at a high level

Read:

1. `README.md`
2. `main.py`
3. `fake_tcp.py`

### To understand the packet manipulation details

Read:

1. `fake_tcp.py`
2. `monitor_connection.py`
3. `injecter.py`
4. `utils/packet_templates.py`

### To understand configuration and deployment assumptions

Read:

1. `config.json`
2. `requirements.txt`
3. `main.py`
4. `utils/network_tools.py`
