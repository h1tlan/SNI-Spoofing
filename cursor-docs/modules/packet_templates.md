# Module: `utils/packet_templates.py`

**Role**: Provides `ClientHelloMaker` and `ServerHelloMaker` — classes that build and parse fixed-layout TLS 1.3 ClientHello and ServerHello byte sequences from embedded templates.

---

## Class: `ClientHelloMaker`

Builds syntactically valid TLS 1.3 ClientHello messages. The structure matches a typical browser-like fingerprint.

### Class Attributes (Static Template Data)

| Attribute | Type | Description |
|-----------|------|-------------|
| `tls_ch_template_str` | `str` | Hex string of a full reference ClientHello |
| `tls_ch_template` | `bytes` | Decoded bytes of the template |
| `template_sni` | `bytes` | The SNI used in the template (`b"mci.ir"`) |
| `static1` | `bytes` | Bytes `[0:11]` — TLS record + handshake headers |
| `static2` | `bytes` | `b"\x20"` — session ID length field |
| `static3` | `bytes` | Bytes `[76:120]` — cipher suites and compression |
| `static4` | `bytes` | Bytes after SNI extension up to key_share |
| `static5` | `bytes` | `b"\x00\x15"` — padding extension type |
| `tls_change_cipher` | `bytes` | `b"\x14\x03\x03\x00\x01\x01"` — Change Cipher Spec record |
| `tls_app_data_header` | `bytes` | `b"\x17\x03\x03"` — Application Data record header prefix |

---

### Class Method: `get_client_hello_with(rnd, sess_id, target_sni, key_share) -> bytes`

Constructs a TLS 1.3 ClientHello with the given dynamic fields.

```python
@classmethod
def get_client_hello_with(cls, rnd: bytes, sess_id: bytes,
                          target_sni: bytes, key_share: bytes) -> bytes:
```

| Parameter | Type | Length | Description |
|-----------|------|--------|-------------|
| `rnd` | `bytes` | 32 | TLS random field (should be `os.urandom(32)`) |
| `sess_id` | `bytes` | 32 | Session ID (should be `os.urandom(32)`) |
| `target_sni` | `bytes` | variable | The SNI hostname to embed |
| `key_share` | `bytes` | 32 | Key share value for TLS 1.3 (should be `os.urandom(32)`) |

**Return**: A byte string of exactly **517 bytes** (assumes `len(target_sni) <= 218`).

**Construction**:
```
static1  (11 bytes) - TLS record header + handshake header
rnd      (32 bytes) - Random
static2  (1 byte)   - Session ID length = 0x20
sess_id  (32 bytes) - Session ID
static3  (44 bytes) - Cipher suites, compression methods
SNI ext  (variable) - Server Name extension with target_sni
static4  (variable) - Other extensions (supported_groups, ALPN, etc.)
key_share (32 bytes)- Key Share extension value
static5  (2 bytes)  - Padding extension type (0x0015)
padding  (variable) - Zero bytes, length = 219 - len(target_sni)
```

The padding extension ensures the total message length is constant at **517 bytes** regardless of SNI length.

**SNI extension binary layout**:
```
[2 bytes] total ext length = len(sni) + 5
[2 bytes] server name list length = len(sni) + 3
[1 byte]  name type = 0x00 (host_name)
[2 bytes] name length = len(sni)
[n bytes] sni bytes
```

---

### Class Method: `parse_client_hello(client_hello_bytes: bytes)`

Parses a ClientHello built by `get_client_hello_with` and extracts the dynamic fields.

```python
@classmethod
def parse_client_hello(cls, client_hello_bytes: bytes):
    # Returns: (rnd, sess_id, tls_sni_str, key_share)
```

Asserts that `len(client_hello_bytes) == 517` and that round-tripping through `get_client_hello_with` produces the same bytes. Extracts:
- `rnd` from bytes `[11:43]`
- `sess_id` from bytes `[44:76]`
- `tls_sni` from bytes `[127:127+sni_len]` (sni_len from 2 bytes at `[125:127]`)
- `key_share` from bytes `[262+len(tls_sni) : 294+len(tls_sni)]`

---

### Class Method: `get_client_response_with(app_data1: bytes) -> bytes`

Builds a TLS record sequence that mimics a client responding to a ServerHello:
```
ChangeCipherSpec record + ApplicationData record header + length + app_data1
```

Used for protocol-level testing/simulation, not used in the main proxy flow.

---

### Class Method: `parse_client_response(client_response_bytes: bytes)`

Parses a client response built by `get_client_response_with`. Extracts `app_data1`.

---

## Class: `ServerHelloMaker`

Builds and parses TLS 1.3 ServerHello messages. Mirrors `ClientHelloMaker` but for the server side.

### Class Method: `get_server_hello_with(rnd, sess_id, key_share, app_data1) -> bytes`

```python
@classmethod
def get_server_hello_with(cls, rnd: bytes, sess_id: bytes,
                          key_share: bytes, app_data1: bytes) -> bytes:
```

Assembles:
```
static1        (11 bytes) - TLS record + handshake headers
rnd            (32 bytes)
static2        (1 byte)   - session ID length = 0x20
sess_id        (32 bytes)
static3        (19 bytes) - extensions header through supported_versions
key_share      (32 bytes) - key share value
tls_change_cipher (6 bytes)
tls_app_data_header (3 bytes)
length         (2 bytes, big-endian) = len(app_data1)
app_data1      (variable)
```

### Class Method: `parse_server_hello(server_hello_bytes: bytes)`

Parses a ServerHello built by `get_server_hello_with`. Returns `(rnd, sess_id, key_share, app_data1)`.

Asserts `len(server_hello_bytes) >= 159` and round-trip equality.

---

## Template Origin

The embedded hex template is based on a real TLS 1.3 ClientHello captured from a browser (the original SNI is `mci.ir`). Static sections are extracted by slicing the template; dynamic fields (random, session ID, SNI, key share) are substituted at call time. This approach produces realistic-looking ClientHellos that pass structural validation by DPI systems.

The template includes the following TLS extensions (static):
- `supported_groups` (0x000a): x25519, secp256r1, secp384r1, x448, secp521r1, ffdhe2048, ffdhe3072
- `EC point formats` (0x000b): uncompressed
- `ALPN` (0x0010): h2, http/1.1
- `extended master secret` (0x0017)
- `signature algorithms` (0x000d): ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384, etc.
- `supported_versions` (0x002b): TLS 1.3
- `PSK key exchange modes` (0x002d): psk_dhe_ke
- `key_share` (0x0033): x25519 entry (replaced dynamically)
- `padding` (0x0015): variable length to reach 517 bytes total
