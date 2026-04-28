# How it works in plain English

## Short version

This project is a small Python program that sits between a local client and a
remote server.

It does two jobs at once:

1. it behaves like a TCP forwarder or proxy, and
2. it also watches the low-level TCP packets for the outbound connection so it
   can inject one specially crafted TLS message.

The code is trying to influence how the network sees the connection during the
very beginning of the session.

## The basic idea without code jargon

Imagine a local application connects to this program instead of connecting
directly to a remote HTTPS server.

The program then:

1. accepts that local connection,
2. opens its own connection to a configured remote IP,
3. waits until the TCP handshake is almost finished,
4. sends a fake TLS hello message with a chosen hostname inside it, and
5. once that special step succeeds, it starts forwarding normal traffic.

So the connection is not simply "open socket and pass bytes". There is a custom
setup phase in the middle before normal forwarding begins.

## Why the fake TLS hello matters

TLS clients usually begin encrypted HTTPS communication by sending a
**ClientHello** message. One field inside that message can contain a hostname,
often called the **SNI** (Server Name Indication).

This repository generates such a ClientHello manually and inserts the hostname
from `config.json`:

- `FAKE_SNI`

That means the first TLS-looking message created by this program can advertise a
hostname chosen in config, not necessarily the hostname the eventual application
traffic would imply.

## Why packet interception is used

Ordinary Python socket code can send bytes through a TCP connection, but this
project wants more control than normal application-level sending provides.

It wants to:

- see the handshake packets,
- react at a precise moment,
- alter packet fields such as sequence numbers, and
- inject a packet that is not produced by the usual socket API alone.

That is why the project uses WinDivert through `pydivert`.

## What "wrong_seq" means here

The active bypass method in `main.py` is:

```python
BYPASS_METHOD = "wrong_seq"
```

In `fake_tcp.py`, the injected packet's TCP sequence number is changed so it is
offset relative to what a straightforward sender would use.

You do not need to know every TCP detail to understand the design:

- the project is intentionally sending a packet with manipulated sequence-number
  state,
- it expects that packet to be treated differently by different systems that see
  the traffic,
- and that difference is the heart of the bypass strategy implemented here.

## What happens during one connection

Here is the full flow in plain language:

### 1. The program starts

`main.py` reads `config.json` and starts two things:

- a local TCP listener, and
- a background packet watcher.

### 2. A local client connects

The listener accepts the client socket.

### 3. The program prepares a fake TLS hello

It uses `ClientHelloMaker` from `utils/packet_templates.py` to create a TLS
ClientHello byte sequence with:

- random bytes,
- a random session id,
- the configured fake hostname,
- a random key-share field.

### 4. The program opens the real outbound connection

It connects to the configured upstream IP and port from `config.json`.

### 5. The packet watcher follows the TCP handshake

The watcher sees:

- the outbound SYN,
- the inbound SYN-ACK,
- the outbound ACK.

After that last ACK, it schedules the fake packet send.

### 6. The fake TLS packet is injected

The watcher mutates a captured packet and sends it with:

- PSH set,
- fake TLS ClientHello as payload,
- manipulated sequence number.

### 7. The code waits for the expected acknowledgment

If the expected ACK comes back from the remote side, the setup is considered
successful.

If something unexpected happens, both sockets are closed and the connection is
aborted.

### 8. Normal forwarding begins

Only after that packet-level setup succeeds does the program start relaying data
between the local client and the real upstream socket.

## Why there are threads and asyncio together

The project mixes two concurrency styles because it is doing two different kinds
of work:

- `asyncio` is convenient for managing many sockets and forwarding bytes.
- threads are used because the packet interception library runs in a blocking
  receive loop and because the fake send is scheduled from that low-level path.

The bridge between them is an `asyncio.Event` stored on each connection object.
The thread sets the event; the async code waits for it.

## What the repository is not

This codebase is not a general networking platform.

It is not:

- a polished end-user application,
- a cross-platform proxy,
- a fully configurable TLS toolkit,
- or a large modular framework.

It is a focused implementation of one connection-handling strategy.

## Practical limitations

Several limitations are important if you are trying to understand or reuse the
project:

- It is tightly coupled to Windows packet interception through WinDivert.
- The active path is hard-coded to TLS mode and the `wrong_seq` method.
- There are no tests in the repository.
- There is very little original documentation.
- Some code paths in `main.py` are commented out and are not active features.

## The most important files to read

If you only want the minimum set of files that explain everything important,
read these:

1. `main.py`
2. `fake_tcp.py`
3. `utils/packet_templates.py`
4. `config.json`

That combination shows the startup flow, the injection logic, the fake TLS
payload construction, and the runtime knobs.
