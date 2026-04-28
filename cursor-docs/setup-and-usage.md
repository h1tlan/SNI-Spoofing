# Setup and Usage

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **OS** | Windows 10 or Windows 11 (64-bit recommended) |
| **Python** | Python 3.10+ (uses `dict[tuple, ...]` syntax) |
| **Privileges** | Must run as **Administrator** (WinDivert requires kernel driver access) |
| **WinDivert** | Installed automatically as a dependency of `pydivert` |

> **Linux / macOS**: This project is **not compatible** with Linux or macOS. The `pydivert` library and its underlying `WinDivert` driver are Windows-only. If you are running this in a Linux environment for development purposes, imports will fail at `from pydivert import WinDivert`.

---

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd SNI-Spoofing
```

### 2. (Recommended) Create a virtual environment

```cmd
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```cmd
pip install -r requirements.txt
```

This installs `pydivert >= 3.1.0`, which in turn provides the WinDivert driver.

---

## Configuration

Edit `config.json` (in the same folder as `main.py`) before running:

```json
{
  "LISTEN_HOST": "0.0.0.0",
  "LISTEN_PORT": 40443,
  "CONNECT_IP":  "<your-upstream-server-ip>",
  "CONNECT_PORT": 443,
  "FAKE_SNI":    "<decoy-domain>"
}
```

See [configuration.md](configuration.md) for full field descriptions and guidelines for choosing `FAKE_SNI`.

---

## Running

Open a command prompt **as Administrator**:

```cmd
python main.py
```

On startup you will see:

```
(Farsi support message)
USDT (BEP20): 0x76a768B53Ca77B43086946315f0BDF21156bF424
@patterniha
```

The proxy is then ready to accept connections on `LISTEN_HOST:LISTEN_PORT`.

---

## Connecting Through the Proxy

Point your application or system proxy settings to `<LISTEN_HOST>:<LISTEN_PORT>`. The proxy operates as a **transparent TCP forwarder** — it does not implement SOCKS or HTTP CONNECT in the current codebase. All connections are forwarded directly to `CONNECT_IP:CONNECT_PORT`.

> **Note**: In the current implementation there is no protocol negotiation on the incoming side. All incoming TCP data is relayed as-is to the upstream server. This means the tool is best used as a raw TCP tunnel rather than as a general-purpose HTTP/SOCKS proxy.

---

## PyInstaller (Frozen Executable)

The code supports being bundled into a standalone Windows executable using [PyInstaller](https://pyinstaller.org/):

```cmd
pip install pyinstaller
pyinstaller --onefile main.py
```

The resulting `dist\main.exe` can be run on machines without a Python installation. `get_exe_dir()` in `main.py` detects the frozen environment and locates `config.json` relative to the `.exe`:

```python
def get_exe_dir():
    if getattr(sys, 'frozen', False):
        return os.path.dirname(sys.executable)
    else:
        return os.path.dirname(os.path.abspath(__file__))
```

Place `config.json` in the same directory as `main.exe` when distributing.

---

## Stopping the Proxy

Press `Ctrl+C` in the terminal. The WinDivert daemon thread will be cleaned up automatically when the main process exits.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `ImportError: No module named 'pydivert'` | pydivert not installed | `pip install pydivert>=3.1.0` |
| `PermissionError` or `Access Denied` on startup | Not running as Administrator | Re-run from an elevated command prompt |
| Connections time out immediately | `CONNECT_IP` unreachable | Verify upstream server is reachable: `ping <CONNECT_IP>` |
| `unexpected close` in logs | Unexpected TCP segment during handshake | DPI may be resetting the connection; try a different `FAKE_SNI` |
| `config.json` not found | Wrong working directory | Make sure `config.json` is next to `main.py` |
| Proxy hangs for 2 seconds then closes | Fake ACK not received within timeout | Check WinDivert filter matches traffic; verify `CONNECT_IP` |
