# Python API

**English** · [Deutsch](DE-Python-API) · [Home](Home)

Everything the CLI and the desktop app do is available from Python. The modules below never import Tkinter or py16.

```python
import p16archiv
print(p16archiv.__version__)   # "3.4.1"
```

## Packing, verifying and extracting (streaming)

These functions work on files and use bounded memory. Use them for real archives.

```python
from p16archiv import pack_file, verify_file, extract_file
from p16archiv.sources import collect

entries = collect(["mygame"], exclude_cache=True)        # [(disk path, archive path), ...]
info = pack_file(entries, "mygame.p16archiv", author="Ada", note="Release",
                 links=["https://example.com"], compression="auto")
print(info.file_count, info.total_bytes, info.packed_bytes, info.format_version)

info = verify_file("mygame.p16archiv")                     # raises ValueError if anything is wrong
result = extract_file("mygame.p16archiv", "out", members=["main.py"])
print(result.extracted, result.reused)
```

| Function | Returns | Notes |
| --- | --- | --- |
| `pack_file(entries, output, author='', note='', links=None, *, compression='auto', overwrite=False, deduplicate=False, ...)` | `ArchiveInfo` | `entries` are `(source path, archive path)` pairs. Raises `FileExistsError` unless `overwrite=True`. `deduplicate=True` renames colliding names (`name_2.ext`). |
| `verify_file(path, ...)` | `ArchiveInfo` | Native archives only (for ZIP/TAR use `ArchiveDocument.open`) |
| `extract_file(path, dest, *, members=None, ...)` | `ExtractResult` | `members`: exact archive paths |
| `recover_file(path, output=None, *, compression='auto', ...)` | `dict` report | With `output`, also writes a repaired archive |

`ArchiveInfo` has the fields `file_count`, `total_bytes`, `data_hash`, `packed_bytes` and `format_version`. `ExtractResult` reports `extracted` and `reused` (the number of identical files left in place).

### Progress and cancellation

Long streaming operations accept these keyword callbacks:

```python
from p16archiv import Cancelled

def progress(percent):  # float 0..100
    ...

def status(text):
    ...

stop = False
try:
    pack_file(entries, "big.p16archiv", progress_cb=progress, status_cb=status, cancel=lambda: stop)
except Cancelled:
    print("cancelled; nothing was published")
```

`pack_file` also takes `metrics_cb`, which receives dicts with `bytes`, `total_bytes`, `bytes_per_second` and `read_eta_seconds`. Callbacks run in the calling thread. In a GUI, hand the values to the main thread yourself, for example with `p16archiv.uiqueue.UiQueue`.

## In-memory archives

For small archives and tests:

```python
from p16archiv import build_archive, parse_archive, verify_archive, extract_archive

content = build_archive([("mygame/main.py", "main.py")], author="Ada", compression="zlib")  # str
info = verify_archive(content)
for record in parse_archive(content):          # yields only after the whole archive verified
    print(record.path, len(record.contents), record.compression, record.stored_hash)
extract_archive(content, "out")
```

## Editing: `ArchiveDocument`

```python
from p16archiv import ArchiveDocument

doc = ArchiveDocument.open("mygame.p16archiv")        # also .zip and .tar*; fully verified
print(doc.metadata.author, [r.path for r in doc.records])
doc.add([("new_level.dat", "assets/level2.dat")])
doc.rename("assets/level1.dat", "assets/intro.dat")
doc.remove(["game/old.py"])
doc.edit_metadata("Ada", "v1.1", ["https://example.com"])
saved = doc.save("mygame-1.1.p16archiv", "auto")       # suffix selects the format; returns a new document
doc.extract(["main.py"], "out")
```

Edits stay in memory until `save`. Saving over the source needs `overwrite=True` and is refused if the source changed on disk.

## SFX carts

```python
from p16archiv import build_archive, build_sfx_script
from p16archiv.canvas import load_p16canvas
from p16archiv.design import PRESETS

content = build_archive(entries, compression="store")
design = dict(PRESETS["DOOM"], title="MY GAME", canvas=load_p16canvas("title.p16canvas"))
script = build_sfx_script(content, "main.py", design=design, compression="auto")
open("mygame_cart.py", "w", encoding="utf-8").write(script)
```

`build_sfx_script(archive_content, autorun_file='', manual_text='', *, exclude_cache=True, design=None, compression='auto')` returns the cart's Python source. The keys of `design` are those of `p16archiv.design.DEFAULT_DESIGN`. The example writes source directly with Python `open`; the CLI no-clobber behaviour does not automatically apply.

## Encryption

```python
from p16archiv import security

security.encrypt_file("mygame.p16archiv", "mygame.p16enc", "passphrase", algorithm="aes-256-gcm", kdf="auto")
print(security.inspect_file("mygame.p16enc"))          # unauthenticated header
security.decrypt_file("mygame.p16enc", "plain.p16archiv", "passphrase")
```

`security.*` is the P16A envelope. The top-level `p16archiv.encrypt_file` and `decrypt_file` are the **legacy Hypercube7D** functions; they need the backend and replace existing outputs unless `overwrite=False`.

## Signatures and trust

```python
from p16archiv import signatures, trust

signatures.generate_keys("publisher.key", "publisher.pub", b"key password")
signatures.sign("mygame.p16archiv", "publisher.key", "mygame.p16sig", b"key password")
print(signatures.verify("mygame.p16archiv", "publisher.pub", "mygame.p16sig"))   # includes 'fingerprint'

fingerprint, _ = trust.identify("publisher.pub")
store = trust.TrustStore("trusted_keys.json")
store.add("publisher.pub", "Ada (publisher)", fingerprint)
store.verify("mygame.p16archiv", "mygame.p16sig", fingerprint)
```

Key passwords are `bytes`. Example passwords are placeholders; never hard-code real secrets. Independently confirm the fingerprint before trusting a key; calculating it from a supplied key is not enough.

## Batch jobs

```python
from p16archiv import Job, run_jobs, save_plan, load_plan
from p16archiv.batch import make_jobs

jobs = make_jobs("convert", ["/abs/a.p16archiv", "/abs/b.p16archiv"], "/abs/zips", target_format="zip")
jobs.append(Job("verify", "/abs/c.p16archiv"))
save_plan("/abs/convert.p16batch", jobs)
result = run_jobs(load_plan("/abs/convert.p16batch"), stop_on_error=True)
print(result["ok"], [(row["status"], row["output"]) for row in result["results"]])
```

## Comparing archives

```python
from p16archiv import studio

diff = studio.compare("old.p16archiv", "new.p16archiv", content_only=False)
print(diff["added"], diff["removed"], diff["changed"], diff["identical"])
```

## Errors

- `ValueError` means invalid or unsafe input: format, hash, path, limit or parameter.
- `FileExistsError` means an output exists or a different file is in the way.
- `RuntimeError` means an optional backend is missing.
- `OSError` covers file-system problems.
- `p16archiv.Cancelled` is raised when a `cancel` callback returned `True`.

Publication of a single output uses temporary files. Extraction publishes files individually; already published files are not rolled back if a later operation fails. See [Safety and Limits](Safety-and-Limits) for crash and file-system caveats.
