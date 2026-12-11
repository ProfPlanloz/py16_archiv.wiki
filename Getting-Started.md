# Getting Started

**English** · [Deutsch](DE-Getting-Started) · [Home](Home)

This walkthrough packs a small py-16 game, checks the archive, extracts it and builds a self-extracting cart. The outputs are examples recorded for 3.4.1; dates, hashes and sizes depend on the exact input files.

## Quick smoke test (no console required)

Run these commands in a new working directory to test the installed CLI without a game or the py-16 engine. Use fresh output names on repeated runs. This tests archival operations, not the SFX runtime.

```sh
python -c "from pathlib import Path; Path('demo.txt').write_text('Hello py-16!\n', encoding='utf-8')"
p16archiv pack demo.txt -o demo.p16archiv -m store
p16archiv verify demo.p16archiv
p16archiv extract demo.p16archiv -o demo-out
```

## The example game

```text
mygame/
├── main.py            # starter: calls py16.run(update, draw, init)
├── game/
│   ├── __init__.py
│   └── logic.py       # defines init(), update(), draw()
└── assets/
    └── level1.dat
```

`main.py`:

```python
import py16
from game.logic import update, draw, init

py16.run(update, draw, init)
```

## 1. Pack

```console
$ p16archiv pack mygame -o mygame.p16archiv --author "Ada" --note "Demo build"
Created "mygame.p16archiv": 4 files
```

The contents of `mygame/` become archive paths (`main.py`, `game/logic.py`, …). The default compression `auto` normally picks the smallest encoding for each file; a fast pre-check can skip compression for large, apparently incompressible files (see [AUTO](Archive-Format#auto)). The finished archive is verified before it is published.

Running the same command again does not overwrite anything:

```console
$ p16archiv pack mygame -o mygame.p16archiv
Error: Output already exists: mygame.p16archiv (use --force to replace it)
```

## 2. Inspect and verify

```console
$ p16archiv verify mygame.p16archiv
Verified: 4 files, 3153 original bytes

$ p16archiv list mygame.p16archiv
SIZE	PACKED	CODEC	PATH
84	70	zlib	"main.py"
3000	26	zlib	"assets/level1.dat"
0	0	store	"game/__init__.py"
69	49	zlib	"game/logic.py"

$ p16archiv info mygame.p16archiv
file_count: 4
total_bytes: 3153
data_hash: "4055fd986b9f43e86297d6e3a96cfc7fb2832dd3edfb447bad43f57c9c736c08"
packed_bytes: 145
format_version: 2
metadata: {"author": "Ada", "note": "Demo build", "links": [], "creation_date": "2026-12-11"}
source_format: "p16archiv"
```

Use `--json` on data-oriented CLI commands for machine-readable output.

## 3. Extract

```console
$ p16archiv extract mygame.p16archiv -o out
Extracted 4 files; reused 0 identical files

$ p16archiv extract mygame.p16archiv -o out
Extracted 0 files; reused 4 identical files
```

Files that already exist with identical content are reused. A file with different content stops the extraction before anything is written:

```text
Error: Different file already exists: …/out/main.py
```

Use `--member PATH` (repeatable) to extract only some files.

## 4. Find the start file

```console
$ p16archiv detect mygame
python	"main.py"
```

`detect` finds native carts (`.p16`, `.pdf`) and Python files with exactly one conventional `py16.run(...)` call. It never runs them. See [SFX Carts](SFX-Carts#start-files) for the exact rules.

## 5. Build a self-extracting cart

```console
$ p16archiv sfx mygame -o mygame_cart.py --detect --preset DOOM --title "MY GAME"
Created SFX Python cart: "mygame_cart.py"
Start file: "main.py"
```

Copy `mygame_cart.py` to the console or open it in the web player:

1. Press Z / (A): the cart verifies its payload and extracts the files into `extracted_p16_main_<id>/` next to the cart, showing a percentage.
2. Press Z / (A) again: the game starts inside the cart's engine loop.

From an existing archive instead of a folder:

```sh
p16archiv sfx mygame.p16archiv --from-archive -o mygame_cart.py --autorun main.py
```

## 6. Share in other formats

```sh
p16archiv convert mygame.p16archiv -o mygame.zip
p16archiv convert mygame.p16archiv -o mygame.tar.xz
```

ZIP and TAR keep file paths and bytes. P16 metadata is dropped (see [ZIP and TAR](ZIP-and-TAR)).

## Next steps

- Sign releases so players can check them: [Signatures and Trust](Signatures-and-Trust)
- Process many archives at once: [Batch Jobs, Profiles and Settings](Batch-Jobs-Profiles-and-Settings)
- All commands and options: [Command-Line Reference](Command-Line-Reference)
