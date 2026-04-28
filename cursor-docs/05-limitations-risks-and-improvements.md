# 05 - Limitations, Risks, and Improvements

## Current limitations in code

## 1) Platform coupling to WinDivert

The implementation imports and depends on `pydivert` and WinDivert packet APIs directly. This makes the current runtime path effectively Windows-specific.

Consequence:

- cannot run as-is on Linux/macOS despite Python portability.

## 2) Narrowly implemented behavior modes

Several code sections indicate planned flexibility (for example alternate bypass methods and protocol parsing), but active code paths currently support only:

- `DATA_MODE == "tls"`
- `BYPASS_METHOD == "wrong_seq"`

All other branches terminate with `sys.exit(...)` or remain commented.

## 3) Partially implemented upstream protocol handling

`main.py` contains substantial commented VLESS parsing and payload handling logic. Since it is inactive:

- the relay currently accepts raw TCP streams from local clients,
- no application-layer authentication/routing policy from that section is enforced.

## 4) Potential mismatch in sendall usage assumptions

Code checks return values from `loop.sock_sendall(...)` as if bytes-sent length were returned. In asyncio socket APIs, `sock_sendall` typically returns `None` on success.

Consequence:

- current checks can be misleading as completeness validation logic.

## 5) Global shared state with manual lifecycle management

Connection map entries are inserted and removed manually across multiple success/failure paths. This works but is fragile:

- future code changes can easily introduce stale-map or double-delete edge cases.

## 6) Sparse test coverage

No test suite exists for:

- packet state machine transitions,
- client hello generation invariants,
- cleanup behavior under exception races.

Given the low-level nature of the logic, absence of tests increases regression risk.

## Operational and security risks

## 1) High sensitivity to packet ordering/timing

The state machine enforces strict expectations and uses a tiny delayed send (`sleep(0.001)`) plus a 2-second wait timeout. Real networks with jitter/middleboxes may violate assumptions.

Risk:

- false negatives and frequent connection teardown in less predictable environments.

## 2) Raw packet manipulation side effects

Injected packets intentionally alter sequence semantics (`wrong_seq`). Depending on middleboxes/NAT/firewall behaviors, this may trigger:

- connection anomalies,
- IDS/IPS alerts,
- route-specific interoperability issues.

## 3) Error handling style is process-abort heavy in internals

Some unexpected states call `sys.exit(...)` in deeply nested areas. If reached in production, this can terminate entire process rather than isolating failure to one connection.

## 4) Least-privilege concerns

Packet interception/injection generally requires elevated privileges and driver-level hooks. Operational hardening is necessary:

- dedicated host,
- controlled service account,
- constrained network scope.

## Practical improvement roadmap

## A) Reliability and correctness

1. Replace `sock_sendall` return-length checks with explicit success/failure handling semantics.
2. Introduce structured per-connection teardown helper to centralize cleanup paths.
3. Add richer state transition logs (connection IDs, sequence values, direction).
4. Make timeout values and keepalive tuning configurable.

## B) Architecture maintainability

1. Move hard-coded mode selectors (`DATA_MODE`, `BYPASS_METHOD`) into validated config.
2. Split `handle(...)` into smaller steps:
   - outbound connect setup,
   - injection handshake phase,
   - relay phase.
3. Define explicit enum-like constants for transition messages and packet states.

## C) Test strategy

1. Unit tests for `ClientHelloMaker` construction/parsing round-trips across SNI lengths.
2. State-machine tests for `FakeTcpInjector` with synthetic packet fixtures.
3. Integration tests using mocked injector backend to validate async<->thread signaling.

## D) Platform abstraction

1. Introduce an injector interface layer:
   - Windows implementation: WinDivert (`pydivert`).
   - Linux implementation: alternative backend (e.g., NFQUEUE/raw socket strategy).
2. Keep connection state machine backend-agnostic where possible.

## E) Operational hardening

1. Add startup self-checks:
   - privilege verification,
   - WinDivert availability,
   - config validation.
2. Add graceful shutdown hooks to close sockets and stop injector cleanly.
3. Add runtime metrics counters:
   - accepted connections,
   - injection successes/failures,
   - timeout counts.
