# Entwicklung

[English](Development) · **Deutsch** · [Startseite](DE-Home)

## Projektstruktur

```text
py16_archiv/
├── p16archiv/
│   ├── _version.py      # the only place the version is defined
│   ├── archive.py       # native format: parser, writer, path rules, in-memory API
│   ├── streaming.py     # bounded-memory verification and staged extraction
│   ├── packing.py       # streaming writer (pack_file), AUTO pre-check
│   ├── compression.py   # codecs, bounded decoding, AUTO heuristics
│   ├── formats.py       # ZIP/TAR import and export
│   ├── explorer.py      # ArchiveDocument (editing)
│   ├── sfx.py           # cart builder
│   ├── sfx_runtime.py   # runtime and launcher templates embedded in carts
│   ├── launcher.py      # static starter detection and adaptation
│   ├── design.py, canvas.py
│   ├── security.py      # P16A envelope
│   ├── crypto.py        # legacy Hypercube7D
│   ├── signatures.py, trust.py
│   ├── batch.py, studio.py, recovery.py, settings.py, sources.py
│   ├── fileio.py        # atomic, no-clobber publication; permissions
│   ├── uiqueue.py       # worker-to-Tk hand-off (no Tk import)
│   ├── cli.py           # argparse; one handler per command group
│   └── gui.py, *_gui.py, design_editor.py   # Tkinter app
├── tests/               # unittest-based, run with pytest
│   └── fatlike_fs.py    # FUSE helper that emulates FAT/exFAT (test-only)
├── .github/workflows/tests.yml
├── pyproject.toml, README.md, CHANGELOG.md
```

## Tests ausführen

```sh
pip install ".[security]" pytest
python -m pytest                     # from the repository root
xvfb-run -a python -m pytest         # Linux: also run the Tk tests on a virtual display
```

Tests werden sauber übersprungen, wenn optionale Teile fehlen: Tkinter oder Display, `argon2-cffi`, FAT-Testvolume. Alternativ `python -m unittest discover -s tests`.

### GUI-Tests

`tests/test_gui_main.py` öffnet das echte Hauptfenster, protokolliert jeden Tk-Aufruf außerhalb des Hauptthreads (es darf keinen geben), packt ein 12-MiB-Archiv über die GUI und prüft, dass sich das Fenster während eines Jobs nicht schließen lässt.

<a name="fat-test-volume"></a>
### FAT-Testvolume

`tests/test_fileio.py` prüft die Veröffentlichung ohne Hardlinks und `RENAME_NOREPLACE`. Für einen echten USB-Stick oder die FUSE-Emulation (Linux, `/dev/fuse`, `pip install mfusepy`):

```sh
python3 tests/fatlike_fs.py /abs/backing /abs/mnt &
P16ARCHIV_FATLIKE_DIR=/abs/mnt python -m pytest tests/test_fileio.py
fusermount3 -u /abs/mnt
```

Die Emulation liefert `EPERM` bei `link()` und `EINVAL` bei Rename-Flags, wie FAT/exFAT-Treiber unter Linux auf Basis von libfuse2.

## Lint und Formatierung

```sh
ruff check .
ruff format .            # line length 120, existing quote style kept
```

Konfiguration in `pyproject.toml` (`[tool.ruff]`), Zeilenlänge 120, vorhandener Anführungszeichenstil bleibt erhalten.

## Continuous Integration

Das Changelog von 3.4.1 beschreibt `.github/workflows/tests.yml` mit Push- und Pull-Request-Triggern. Im am 11.12.2026 geprüften öffentlichen Repository-Stand war die Datei nicht abrufbar; für Commit `a40fc0a` wurden keine Push-Workflow-Runs zurückgegeben. Folgendes ist deshalb die dokumentierte, nicht als aktiv bestätigte CI-Konfiguration:

- `lint`: `ruff check`, `ruff format --check`
- `test`: Python 3.10, 3.11, 3.12 und 3.13 auf Ubuntu mit `security`, Tk und Xvfb

## Release-Checkliste

1. Version in `p16archiv/_version.py` setzen; `pyproject.toml`, `__version__` und Standard-Cart-Titel folgen ihr.
2. `CHANGELOG.md` ergänzen: Änderungen, Kompatibilität, Testergebnisse und nicht getestete Bereiche.
3. `ruff check .`, `ruff format --check .` und vollständige Tests inklusive Tk ausführen.
4. Bei Cart-Änderungen einen Test-Cart (z. B. Doom-Projekt) bauen, im Webplayer und auf der Konsole extrahieren/starten; auch aus einem mit der Vorgängerversion installierten Ordner starten, um Wiederverwendung zu prüfen.
5. Paket bauen: `pip wheel . --no-deps -w dist/`.

## Kompatibilitätsregeln

- **Archivformate:** V1 und V2 bleiben lesbar. Neue Felder benötigen neue Formatversion.
- **Cart-Installationsidentität:** seit 2.0.1 stabil; aus Digest der früheren JSON-Nutzdaten und Startdatei abgeleitet. Änderung würde alle Spiele in neue Ordner installieren.
- **Bestehende Carts:** behalten eingebettete Runtime; Änderungen betreffen nur neu erstellte Carts.
- **JSON-Dateien** (`.p16batch`, `.p16profile`, `settings.json`, Vertrauensspeicher, `.p16sig`) sind versioniert. Einstellungen tolerieren zusätzliche Schlüssel innerhalb einer Version; Pläne/Profile lehnen unbekannte Felder bewusst ab.
