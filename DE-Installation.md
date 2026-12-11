# Installation

[English](Installation) · **Deutsch** · [Startseite](DE-Home)

## Voraussetzungen

- Python **3.10 oder neuer**
- Für die Desktop-App: Tkinter
- Optional: `cryptography` für moderne Verschlüsselung und Signaturen, `argon2-cffi` für die Argon2id-Schlüsselableitung

## Installieren

Quellcode von [GitHub](https://github.com/ProfPlanloz/py16_archiv) beziehen und eine virtuelle Umgebung anlegen:

```sh
git clone https://github.com/ProfPlanloz/py16_archiv.git
cd py16_archiv
python -m venv .venv
```

Aktivieren: `source .venv/bin/activate` (Linux/macOS), `.venv\Scripts\activate.bat` (Windows cmd) oder `.\.venv\Scripts\Activate.ps1` (PowerShell).

Im Projektordner:

```sh
pip install .                 # core: archives, ZIP/TAR, carts, recovery, batch
pip install ".[security]"     # + cryptography and argon2-cffi (recommended)
pip install ".[dnd]"          # + drag and drop in the desktop app
```

| Extra | Installiert | Benötigt für |
| --- | --- | --- |
| `security` | `cryptography>=41`, `argon2-cffi` | AES-256-GCM / ChaCha20-Poly1305, Argon2id, Signaturen, Vertrauensspeicher |
| `signatures` | `cryptography>=41` | Signaturen und Vertrauensspeicher |
| `argon2` | `argon2-cffi` | Argon2id |
| `dnd` | `tkinterdnd2` | Drag & Drop in der Desktop-App |

Ohne `argon2-cffi` verwendet die automatische KDF-Auswahl scrypt. Mit Argon2id verschlüsselte Dateien benötigen das Paket zur Entschlüsselung.

Die Installation stellt den Befehl `p16archiv` bereit. Ohne Installation kann man im Projektordner auch `python -m p16archiv` verwenden.

## Tkinter

Die Desktop-App benötigt Tkinter; die Kommandozeilenfunktionen benötigen es nicht.

| System | Installation |
| --- | --- |
| Windows, macOS (Installer von python.org) | enthalten |
| Debian, Ubuntu | `sudo apt install python3-tk` |
| Fedora | `sudo dnf install python3-tkinter` |

## Installation prüfen

```sh
p16archiv --version
p16archiv -h
p16archiv            # opens the desktop app
```

<a name="legacy-hypercube7d-backend-optional"></a>
## Älteres Hypercube7D-Backend (optional)

Nur für das alte Format `.p16Xarc7d`. py16_archiv lädt entweder ein installiertes Paket `hypercube7d` oder eine lose Kopie (`cipher.py`, `exceptions.py`) aus einem explizit angegebenen **absoluten** Ordnerpfad:

```sh
export P16ARCHIV_HYPERCUBE7D_DIR=/opt/hypercube7d          # Linux/macOS
set P16ARCHIV_HYPERCUBE7D_DIR=C:\Tools\hypercube7d         # Windows (cmd)
```

In PowerShell: `$env:P16ARCHIV_HYPERCUBE7D_DIR = "C:\Tools\hypercube7d"`.

Dateien namens `cipher.py` oder `exceptions.py` im aktuellen Ordner werden nicht als lose Backends importiert. Vor 3.3.1 konnten solche Dateien Code ausführen und Passwörter einsehen.

Weiter: [Erste Schritte](DE-Getting-Started).
