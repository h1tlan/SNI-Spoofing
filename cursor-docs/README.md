# Cursor-generated documentation

This directory contains documentation generated for this repository by Cursor.

## Documentation map

- [Project overview](project-overview.md) - what the project is, the problem it targets, and the high-level data flow.
- [Architecture and runtime flow](architecture.md) - how the async proxy loop, packet monitor, and fake TCP injection cooperate.
- [Setup and operation](setup-and-operation.md) - environment requirements, configuration, running the program, and troubleshooting.
- [Module reference](module-reference.md) - file-by-file explanation of the Python modules and important classes/functions.
- [Security, safety, and limitations](security-and-limitations.md) - privileged network behavior, platform caveats, and known implementation constraints.

## Short summary

This project is a Python proof-of-concept/local proxy named **SNI-Spoofing**. It accepts local TCP connections, opens a TCP connection to a configured remote endpoint, and uses WinDivert/pydivert packet interception to inject a crafted TLS ClientHello containing a configured fake SNI value during the beginning of the TCP session. After the injection handshake condition is satisfied, the code relays bytes between the inbound client socket and the outbound remote socket.

The implementation is small but low-level: it combines `asyncio` socket forwarding with packet-level TCP state tracking and packet rewriting.
