# 6. Installation and usage

## 6.1 Platform support

* **Windows 10 / 11 (x86_64)** — fully supported. WinDivert requires
  administrator privileges to install/start its kernel driver.
* **Linux / macOS** — **not supported** by this code as written, because
  `pydivert`/WinDivert are Windows‑only. The same packet‑level technique
  can be implemented on Linux with `nfqueue` / eBPF / raw sockets, but it
  would require a port.

## 6.2 Prerequisites

* Python 3.9+ (for `dict[tuple, FakeInjectiveConnection]` PEP‑585 syntax).
* `pip install -r requirements.txt`
* WinDivert is bundled inside the `pydivert` wheel, no separate install
  needed.
* A user account with **administrator** privileges to load the WinDivert
  driver.

## 6.3 Quick start (running from source)

```powershell
git clone <this repo>
cd <repo>

py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt

# edit config.json to taste
notepad config.json

# run as Administrator
python main.py
```

Then point your TLS client at `127.0.0.1:40443` (or whatever
`LISTEN_HOST:LISTEN_PORT` you configured). Every connection accepted on
that port will be forwarded to `CONNECT_IP:CONNECT_PORT` with the
SNI‑spoofing trick applied.

## 6.4 Running as a packaged EXE

`main.get_exe_dir()` is PyInstaller‑aware (`sys.frozen`). Typical build:

```powershell
pip install pyinstaller
pyinstaller --onefile main.py
# bundle config.json next to dist\main.exe
copy config.json dist\
```

The EXE still needs to run **as Administrator** so the WinDivert driver
can attach.

## 6.5 Pairing with a proxy client

Common deployment:

```
[browser] ──► [Xray client]
               │
               ▼  (VLESS / Trojan / etc., wrapped in TLS to "FAKE_SNI"-like host)
            [127.0.0.1:40443]   <-- this proxy
               │
               ▼  (TCP relay + DPI bypass)
            CONNECT_IP:443
               │
               ▼
           [Xray server]
```

The Xray client is configured to dial the local proxy as if it were the
remote VLESS server. The local proxy then carries the TLS bytes upstream
while spoofing the SNI for the DPI on the path.

## 6.6 Shutting down

`Ctrl+C` on the terminal terminates the asyncio loop. The WinDivert thread
is `daemon=True`, so it dies with the process and the driver handle is
released. If a previous run died abruptly, simply re‑running as admin
re‑acquires the handle.

## 6.7 Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| `OSError: [WinError 5] Access is denied` on startup | Not running as Administrator. |
| Filter never matches (no console output, no bypass) | `INTERFACE_IPV4` resolved to wrong NIC; verify with `ipconfig` and ensure `CONNECT_IP` is reachable. |
| Connection succeeds but SNI is still seen | DPI is performing strict TCP reassembly. Try a different `BYPASS_METHOD` (would require code changes), or change `FAKE_SNI` to a more "trusted" name. |
| Many `unexpected_close` lines in the log | A different program is racing on packets for the same 4‑tuple, or the OS has an odd TCP option configuration; check Windows Defender Firewall and any other interception software (VPNs, Wireshark capture filters, etc.). |
