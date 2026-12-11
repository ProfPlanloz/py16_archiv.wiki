# SFX Carts

**English** · [Deutsch](DE-SFX-Carts) · [Home](Home)

An SFX cart is a single Python source file that runs on py-16 and in the web player. It carries a game's files, verifies them, installs them next to itself and starts the game. Build one with `p16archiv sfx` or with **Save as SFX-Cart** in the [desktop app](Desktop-App).

## What the player sees

| Screen | State |
| --- | --- |
| `PRESS Z OR (A) TO EXTRACT...` | Waiting |
| `EXTRACTING... 37%` | Verifying and extracting, spread over frames |
| `DONE! PRESS Z TO START` | Installed; press again to start the game |
| `DONE! 12 FILES EXTRACTED.` | Installed (extract-only carts) |
| `STARTING GAME...` | The game has been started |
| `EXTRACT ERROR: …` / `START ERROR: …` | Something failed; see [Troubleshooting](Troubleshooting#carts) |

After a successful install, the screen also shows the target folder.

## Installation folder and identity

Files are installed into `extracted_p16_<name>_<id>/` next to the cart:

- `<name>` is the start file's name without extension (letters, digits, `_` and `-`, at most 40 characters), or `archive` for extract-only carts.
- `<id>` is 16 hex digits derived from the archive contents and the start file.

The same contents and start file always give the same folder. Restyling a cart (title, colors, background, manual) or the newer payload format (3.4.0) never moves a game to a new folder: the identity has been stable since 2.0.1. A cart with different contents installs into a new folder, and old folders are not deleted automatically. Back up saves before removing them.

Starting a cart again reuses identical files. You can move a cart **together with** its installation folder: since 3.3.2, the generated launcher is rewritten for the new location.

## Start files

Choose a start file with `--autorun PATH`, or let `--detect` pick the only candidate.

| Start file | Behaviour |
| --- | --- |
| none | Extract only |
| `.p16`, `.pdf` | Native cart, started with `py16.run_cart` |
| `.py` | Conventional Python starter, run inside the cart (see below) |

### Python starter rules

The starter must contain **exactly one** conventional `py16.run` call:

- The call is made through `import py16` (or `import py16 as x` → `x.run(...)`), or through `from py16 import run` (optionally `as name`).
- It is a top-level statement, or sits directly inside a top-level `if __name__ == "__main__":`.
- `update` and `draw` are required and `init` is optional. Pass them positionally (at most three) or as the keywords `update=`, `draw=`, `init=`.
- No `*args`/`**kwargs` and no other keywords.

Accepted:

```python
import py16
from game import update, draw
py16.run(update, draw)
```

```python
# pkg/main.py inside a package (pkg/__init__.py exists)
from py16 import run as start
from .game import step, render, setup

if __name__ == "__main__":
    start(draw=render, update=step, init=setup)
```

Rejected:

```python
import py16
def boot():
    py16.run(update, draw)   # not top-level
boot()
```

```python
import py16
py16.run(update, draw, speed=2)   # unknown keyword
```

Further rules:

- The names `_p16archiv_capture` and `_p16archiv_callbacks` are reserved and may not appear in the starter.
- A starter inside a package may use relative imports, but it cannot be `__init__.py` itself.
- Top-level module names of the project must not shadow the standard library or the engine (`py16`, `pygame`, `sys`, `os`, `builtins`, `importlib`, `types`, `contextlib`). For example, a project file `random.py` is rejected.
- Top-level entries named `_p16archiv_launcher.py` or `_p16archiv_launcher.p16` (in any letter case) are reserved.
- Python caches are left out of Python carts unless you pass `--include-cache`.

### How a Python game runs

py-16 runs one engine loop, so a second `py16.run` would not work. The cart therefore:

1. Writes a small launcher (`_p16archiv_launcher.py` and a native `_p16archiv_launcher.p16`) into the installation folder and starts it with `py16.run_cart`.
2. The launcher executes your starter in its own module. Only the `py16.run` call target is replaced, by a capture function; the guard condition becomes `True` when present. Comments and line numbers stay as written, so tracebacks point at your original lines (since 3.3.2).
3. While your `init`/`update`/`draw` run, the game's folder is the working directory and comes first on `sys.path`, and the project's modules are isolated in `sys.modules`. Everything is restored after each callback, so two games with equally named modules do not interfere.

## Payload and verification

Since 3.4.0 a cart contains:

| Constant | Content |
| --- | --- |
| `MANIFEST` | `[path, size, sha256]` for each file |
| `B64_DATA` | The raw file bytes in manifest order, compressed once (`PAYLOAD_CODEC`: `zlib` or `store`) and Base64-encoded once |
| `PAYLOAD_SIZE`, `PAYLOAD_DIGEST` | Decoded size, and a SHA-256 over the manifest and the payload |
| `FRAME_BUDGET` | Extraction work per frame, 0.010 s by default |

The extraction order:

1. Decode, decompress and check the whole payload against size and digest. Nothing is written yet.
2. Check every file's SHA-256 and path.
3. Write each file atomically (temporary name, flush, best-effort `fsync`, rename).
4. Check the installed files against the manifest.

Interrupted installs:

- Files cut off by an older cart (version 3.3.0 and earlier) are completed when they are an exact prefix of the expected content.
- A file that differs in any other way is **never overwritten**: the cart stops with `Different file exists`.
- Before starting a game, the cart checks the installed files against the manifest; a changed file blocks the start (`Installed file changed`). This check does not need to decode the payload.

The work is spread over frames. In a test, a 16 MB payload took 13 frames of at most 11 ms each, where 3.3.x froze the screen for one frame of 172 ms. These are reported test results, not guaranteed frame times.

Carts built with older versions keep their own embedded runtime and behave as they always did.

## Size

Compared with 3.3.x carts, the 3.4 payload is about 24 % smaller with STORE and 31 % smaller with zlib, because the data is Base64-encoded only once. The runtime itself is about 2.5 KB larger, so carts with only a few KB of content grow slightly. `-m auto` uses zlib (level 9) when it is smaller than STORE. The payload limit is 512 MiB.

## Design

| Setting | Values |
| --- | --- |
| Preset | Classic, DOOM, Terminal, Ocean, Light |
| Title | 1–60 printable ASCII characters (default `P16ARCHIV SFX CART <version>`) |
| Colors | Palette indices 0–255 for background, title bar, title text, status, success, error, path, button, button text |
| Background | `.p16canvas` (256×224, V1 or V2, at most 512 KiB); color 0 transparent unless `--opaque-canvas` |
| Title bar | shown unless `--hide-header` |
| Manual | `--manual FILE` or the desktop tab; becomes the `@manual … @end` comment block |

The background is uploaded once to the cart's sprite sheet and drawn as 16 sprite blocks per frame.
