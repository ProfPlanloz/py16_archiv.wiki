# Development

**English** · [Deutsch](DE-Development) · [Home](Home)

## Project layout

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

## Running the tests

```sh
pip install ".[security]" pytest
python -m pytest                     # from the repository root
xvfb-run -a python -m pytest         # Linux: also run the Tk tests on a virtual display
```

Tests skip cleanly when an optional part is missing: Tkinter or a display, `argon2-cffi`, the FAT test volume. The suite also runs with `python -m unittest discover -s tests`.

### GUI tests

`tests/test_gui_main.py` opens the real main window. It records every Tk call made outside the main thread (there must be none), packs a 12 MiB archive through the GUI, and checks that the window cannot close while a job runs.

### FAT test volume

`tests/test_fileio.py` checks that publication works where hard links and `RENAME_NOREPLACE` do not. To run it against a real USB stick, or against the FUSE emulation (Linux, `/dev/fuse`, `pip install mfusepy`):

```sh
python3 tests/fatlike_fs.py /abs/backing /abs/mnt &
P16ARCHIV_FATLIKE_DIR=/abs/mnt python -m pytest tests/test_fileio.py
fusermount3 -u /abs/mnt
```

The emulation returns `EPERM` for `link()` and `EINVAL` for rename flags, like Linux FAT/exFAT drivers based on libfuse2.

## Lint and formatting

```sh
ruff check .
ruff format .            # line length 120, existing quote style kept
```

The configuration is in `pyproject.toml` (`[tool.ruff]`).

## Continuous integration

The 3.4.1 changelog describes `.github/workflows/tests.yml` with push and pull-request triggers. In the public repository snapshot checked on 2026-12-11, this file was not accessible and no push workflow runs were returned for commit `a40fc0a`. Treat the following as the documented CI configuration, not a confirmed active GitHub workflow:

- `lint`: `ruff check` and `ruff format --check`
- `test`: Python 3.10, 3.11, 3.12 and 3.13 on Ubuntu, with the `security` extra, Tk and Xvfb

## Release checklist

1. Set the version in `p16archiv/_version.py`. `pyproject.toml`, `__version__` and the default cart title follow it.
2. Add a `CHANGELOG.md` entry: what changed, compatibility notes, test results, what was not tested.
3. Run `ruff check .`, `ruff format --check .` and the full test suite, including the Tk tests.
4. If carts changed: build a test cart (for example from the Doom project), extract and start it in the web player and on the console. Also start it from a folder installed by the previous version, to confirm that the installation folder is reused.
5. Build: `pip wheel . --no-deps -w dist/`.

## Compatibility rules

- **Archive formats:** version 1 and version 2 must stay readable. New fields need a new format version.
- **Cart installation identity:** stable since 2.0.1. It is derived from the digest of the former JSON payload and the start file. Changing it would reinstall every game into a new folder.
- **Carts already built** keep their embedded runtime. Runtime changes affect new carts only.
- **JSON files** (`.p16batch`, `.p16profile`, `settings.json`, trust store, `.p16sig`) are versioned. Settings tolerate added keys within a version; plans and profiles reject unknown fields by design.
