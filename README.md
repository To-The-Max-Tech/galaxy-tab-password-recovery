# Galaxy Tab Password Recovery Assistant

A standalone, offline-first Ubuntu/Python application for organizing owner-recalled password possibilities, private recovery notes, manually recorded outcomes, and an informational lockout timer.

**This application does not connect to the tablet, submit passwords, automate authentication, bypass lockouts, access Android data, or circumvent Factory Reset Protection (FRP).** It does not require USB debugging or ADB.

## Features
- Terminal (CLI) and Tkinter desktop GUI
- Encrypted local vault using Fernet authenticated encryption
- Recalled possibilities and personal clues encrypted at rest
- Manually recorded event history (no device interaction)
- Informational lockout countdown
- No cloud calls, telemetry, ADB, USB, or network access

## Requirements
- Python 3.10+
- Ubuntu packages: `python3`, `python3-venv`; install `python3-tk` for the GUI

```bash
sudo apt update
sudo apt install python3 python3-venv python3-tk
```

## Install and run

```bash
cd galaxy-tab-password-recovery
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

CLI:

```bash
PYTHONPATH=src python -m password_recovery.cli
```

GUI:

```bash
PYTHONPATH=src python -m password_recovery.gui
```

Or run `./run-cli.sh` or `./run-gui.sh` (the scripts create the virtual environment and install dependencies if needed).

## Vault location

The default encrypted vault is stored at:

`~/.local/share/galaxy-tab-password-recovery/vault.json`

The file contains a random salt and Fernet ciphertext, not plaintext notes. Keep a secure backup of the encrypted vault. If you forget the master passphrase, the data cannot be recovered. The app never stores the master passphrase.

## Tests

```bash
pip install -r requirements-dev.txt
PYTHONPATH=src pytest -q
```

## Important limitations

The countdown is informational only. It does not control, shorten, or bypass the tablet's waiting period. Attempt history is entered manually by the user; the program does not verify passwords or interact with the device. Use official account/device-owner recovery channels for verification issues.
