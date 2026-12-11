# Installation

**English** · [Deutsch](DE-Installation) · [Home](Home)

## Requirements

- Python **3.10 or newer**
- For the desktop app: Tkinter
- Optional: the `cryptography` package for the default encryption and for signatures, and `argon2-cffi` for Argon2id key derivation

## Install

Get the source from [GitHub](https://github.com/ProfPlanloz/py16_archiv):

```sh
git clone https://github.com/ProfPlanloz/py16_archiv.git
cd py16_archiv
python -m venv .venv
```

Activate the virtual environment: `source .venv/bin/activate` (Linux/macOS), `.venv\Scripts\activate.bat` (Windows cmd) or `.\.venv\Scripts\Activate.ps1` (PowerShell).

From the project folder:

```sh
pip install .                 # core: archives, ZIP/TAR, carts, recovery, batch
pip install ".[security]"     # + cryptography and argon2-cffi (recommended)
pip install ".[dnd]"          # + drag and drop in the desktop app
```

| Extra | Installs | Needed for |
| --- | --- | --- |
| `security` | `cryptography>=41`, `argon2-cffi` | `encrypt`/`decrypt` with AES-256-GCM or ChaCha20-Poly1305, Argon2id, signatures, trusted keys |
| `signatures` | `cryptography>=41` | signatures and trusted keys only |
| `argon2` | `argon2-cffi` | Argon2id only |
| `dnd` | `tkinterdnd2` | dragging files into the desktop app |

Without `argon2-cffi`, new encrypted files use scrypt. Files that were encrypted with Argon2id need `argon2-cffi` to decrypt.

This installs the `p16archiv` command. You can also run `python -m p16archiv` from the project folder without installing.

## Tkinter

The desktop app needs Tkinter. The command line never imports it.

| System | How to get Tkinter |
| --- | --- |
| Windows, macOS (python.org installers) | included |
| Debian, Ubuntu | `sudo apt install python3-tk` |
| Fedora | `sudo dnf install python3-tkinter` |

## Check the installation

```sh
p16archiv --version
p16archiv -h
p16archiv            # opens the desktop app
```

## Legacy Hypercube7D backend (optional)

Hypercube7D is only needed to read or write the old `.p16Xarc7d` format. py16_archiv loads it from:

1. an installed `hypercube7d` package, or
2. a folder containing a loose copy (`cipher.py`, `exceptions.py`) that you name with an **absolute** path:

```sh
export P16ARCHIV_HYPERCUBE7D_DIR=/opt/hypercube7d          # Linux/macOS
set P16ARCHIV_HYPERCUBE7D_DIR=C:\Tools\hypercube7d         # Windows (cmd)
```

Files called `cipher.py` or `exceptions.py` in the current folder are **never** imported. Before 3.3.1 they were, which meant a stray file of that name could run code and see passwords.

For PowerShell, use `$env:P16ARCHIV_HYPERCUBE7D_DIR = "C:\Tools\hypercube7d"`.

Next: [Getting Started](Getting-Started)
