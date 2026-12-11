# Command-Line Reference

**English** · [Deutsch](DE-Command-Line-Reference) · [Home](Home)

```text
p16archiv [--version] <command> [options]
```

Without a command, the [desktop app](Desktop-App) opens. Use `-h` for command-specific help. Data-oriented commands offer `--json`; the GUI does not produce a JSON result. There are 34 commands.

## Conventions

| Topic | Behaviour |
| --- | --- |
| Output | Human-readable text on stdout; with `--json`, a JSON document instead |
| Errors | `Error: <message>` on stderr; control characters in paths and metadata are escaped |
| Overwriting | Existing outputs are only replaced with `--force`. Extraction never replaces different files. |
| Formats | The output suffix picks the format: `.p16archiv`, `.zip`, `.tar`, `.tar.gz`/`.tgz`, `.tar.bz2`/`.tbz2`, `.tar.xz`/`.txz` |
| Inputs | Folder contents become archive paths. Symbolic links are refused, and empty folders are not stored. |
| Passwords | Asked for with a hidden prompt (never echoed). `--password-stdin` reads one line from stdin instead. |

### Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | `diff`: the archives differ |
| 2 | Error, invalid input, failed verification, a failed batch job, `recover` found nothing, or a usage error |
| 130 | Interrupted (Ctrl+C) or cancelled |

### Compression (`-m`, `--method`, `--compression`)

| Value | Native archive | ZIP | TAR |
| --- | --- | --- | --- |
| `auto` (default) | Smallest per file (see [AUTO](Archive-Format#auto)) | DEFLATE | from the suffix |
| `store` | Version 1, uncompressed | stored | from the suffix |
| `zlib` | Version 2, zlib | DEFLATE | from the suffix |
| `lzma` | Version 2, XZ | LZMA | from the suffix |
| `bzip2` | Version 2, bzip2 | BZIP2 | from the suffix |

---

## Archives

### `pack`

Create an archive from files and folders. Native archives are written and verified with bounded memory.

```text
p16archiv pack INPUT... -o OUTPUT [-m METHOD] [--author TEXT] [--note TEXT] [--link URL]... [--exclude-cache] [--force]
```

| Option | Meaning |
| --- | --- |
| `-o, --output` | Archive to create (required) |
| `--author`, `--note` | Metadata (native archives only) |
| `--link` | A link to store in the metadata (repeatable) |
| `--exclude-cache` | Leave out `__pycache__`, `.pyc`, `.pyo` |
| `--force` | Replace an existing output |

### `list`

```text
p16archiv list ARCHIVE [--search TEXT]
```

Lists the verified members with size, packed size, codec and path. `--search` filters by a case-insensitive substring of the path.

### `info`

```text
p16archiv info ARCHIVE
```

Shows file count, total bytes, data hash, packed bytes, format version, metadata and source format.

### `verify`

```text
p16archiv verify ARCHIVE
```

Checks structure, paths and native hashes without writing anything. ZIP and TAR are checked with their format-specific integrity checks; see [ZIP and TAR](ZIP-and-TAR).

### `extract`

```text
p16archiv extract ARCHIVE -o FOLDER [--member PATH]...
```

Verifies first, then extracts. Identical existing files are reused; a different existing file stops the run before anything is written. `--member` selects exact archive paths (repeatable).

### `diff`

```text
p16archiv diff OLD NEW [--content-only]
```

Compares paths, content hashes and metadata, independently of compression and member order. It exits with 1 if the archives differ. `--content-only` ignores metadata differences when choosing the exit code.

---

## Editing

All editing commands read `ARCHIVE`, write `-o OUTPUT` and accept `-m METHOD` and `--force`. To replace the source archive itself, pass the same path and `--force`; the save is refused if the source changed on disk in the meantime.

| Command | Synopsis | Notes |
| --- | --- | --- |
| `convert` | `convert ARCHIVE -o OUTPUT` | Between native, ZIP and TAR. The output needs a supported suffix. |
| `recompress` | `recompress ARCHIVE -o OUTPUT -m METHOD` | Same contents, new compression |
| `add` | `add ARCHIVE INPUT... -o OUTPUT [--prefix FOLDER] [--exclude-cache]` | `--prefix` is the archive folder to add into |
| `remove` | `remove ARCHIVE MEMBER... -o OUTPUT` | Exact archive paths |
| `rename` | `rename ARCHIVE OLD NEW -o OUTPUT` | Rename or move one member |
| `metadata` | `metadata ARCHIVE -o OUTPUT [--author TEXT] [--note TEXT] [--link URL]... [--clear-links]` | Unspecified fields are kept |

Writing ZIP or TAR prints a note that P16 metadata, timestamps, permissions and empty folders are not kept.

---

## SFX carts

### `detect`

```text
p16archiv detect INPUT... [--from-archive] [--exclude-cache]
```

Lists possible start files without running them: native carts (`.p16`, `.pdf`) and Python starters that pass the [starter rules](SFX-Carts#start-files).

### `sfx`

```text
p16archiv sfx INPUT... -o CART.py [--autorun PATH | --detect] [options]
```

| Option | Meaning |
| --- | --- |
| `--from-archive` | Use one existing native, ZIP or TAR archive as the input |
| `--autorun PATH` | Exact `.py`, `.p16` or `.pdf` member to start after extraction |
| `--detect` | Use the single detected start file (fails if there are none or several) |
| `-m {auto,store,zlib}` | Payload compression (default `auto`) |
| `--include-cache` | Keep Python caches in Python carts (omitted by default) |
| `--exclude-cache` | Leave caches out while collecting inputs (cannot be combined with `--include-cache`) |
| `--manual FILE` | UTF-8 manual text |
| `--canvas FILE` | `.p16canvas` background |
| `--preset NAME` | `Classic` (default), `DOOM`, `Terminal`, `Ocean`, `Light` |
| `--title TEXT` | Screen title (1–60 printable ASCII characters) |
| `--opaque-canvas` | Draw the background with color 0 instead of treating it as transparent |
| `--hide-header` | No title bar |
| `--force` | Replace an existing cart |

Without `--autorun` or `--detect`, the cart only extracts. See [SFX Carts](SFX-Carts).

---

## Encryption

### `encrypt`

```text
p16archiv encrypt FILE -o OUTPUT [--algorithm ALG] [--kdf KDF] [--password-stdin] [--force]
```

| Option | Values |
| --- | --- |
| `--algorithm` | `aes-256-gcm` (default), `chacha20-poly1305`, `hypercube7d` (legacy) |
| `--kdf` | `auto` (Argon2id if available, otherwise scrypt), `argon2id`, `scrypt` |

The password is asked for twice. `hypercube7d` only encrypts valid native archives, needs the [backend](Installation#legacy-hypercube7d-backend-optional) and prints a legacy note.

### `decrypt`

```text
p16archiv decrypt FILE -o OUTPUT [--password-stdin] [--force]
```

Detects the format itself. P16A envelopes are fully authenticated before any plaintext is written.

### `crypto-info`

```text
p16archiv crypto-info FILE.p16enc
```

Shows the header (algorithm, KDF, parameters, plaintext size). It does not prove that the file is valid. See [Encryption](Encryption).

---

## Signatures and trust

| Command | Synopsis |
| --- | --- |
| `keygen` | `keygen --private-key KEY --public-key PUB [--password-stdin]` |
| `sign` | `sign FILE -o FILE.p16sig --private-key KEY [--password-stdin] [--force]` |
| `verify-signature` | `verify-signature FILE --signature SIG (--public-key PUB \| --fingerprint FP) [--trust-store PATH]` |
| `key-fingerprint` | `key-fingerprint --public-key PUB` |
| `trust-add` | `trust-add --public-key PUB --label TEXT --fingerprint FP [--trust-store PATH]` |
| `trust-list` | `trust-list [--trust-store PATH]` |
| `trust-remove` | `trust-remove --fingerprint FP [--trust-store PATH]` |

The default trust store is `~/.p16archiv/trusted_keys.json`. For a full workflow, see [Signatures and Trust](Signatures-and-Trust).

---

## Batch

All batch commands except `batch-verify` take `--stop-on-error`, `--private-key` and `--password-stdin`. The private key and password are only used, and only asked for, when signing jobs are present.

| Command | Synopsis | Output per input |
| --- | --- | --- |
| `batch-verify` | `batch-verify ARCHIVE...` | none |
| `batch-pack` | `batch-pack INPUT... -o DIR [--target-format FMT] [-m METHOD] [--include-cache]` | `DIR/<name>.<FMT>` |
| `batch-extract` | `batch-extract ARCHIVE... -o DIR` | a new folder `DIR/<archive name>` |
| `batch-convert` | `batch-convert ARCHIVE... -o DIR [--target-format FMT] [-m METHOD]` | `DIR/<archive name>.<FMT>` |
| `batch-recompress` | `batch-recompress ARCHIVE... -o DIR [-m METHOD]` | same name and format in `DIR` |
| `batch-sign` | `batch-sign FILE... -o DIR --private-key KEY` | `DIR/<name>.p16sig` |
| `batch-run` | `batch-run PLAN.p16batch` | as defined in the plan |

`--target-format` is one of `p16archiv` (default), `zip`, `tar`, `tar.gz`, `tar.bz2`, `tar.xz`. The output folder must exist; no job ever replaces an existing output. See [Batch Jobs, Profiles and Settings](Batch-Jobs-Profiles-and-Settings).

---

## Recovery

| Command | Synopsis |
| --- | --- |
| `recover` | `recover ARCHIVE` (report only; exit 2 if nothing could be recovered) |
| `repair` | `repair ARCHIVE -o NEW.p16archiv [-m METHOD]` (never overwrites) |

See [Recovery](Recovery).

---

## Desktop

`p16archiv gui` opens the desktop app (also the default with no command). See [Desktop App](Desktop-App).

---

## Scripting example

```sh
#!/bin/sh
set -e
mkdir -p dist
p16archiv pack build/ -o dist/game.p16archiv --force
p16archiv verify dist/game.p16archiv --json > dist/verify.json
p16archiv sfx dist/game.p16archiv --from-archive --detect -o dist/game_cart.py --force
printf '%s\n' "$SIGNING_PASSWORD" | p16archiv sign dist/game.p16archiv -o dist/game.p16sig \
    --private-key keys/publisher.key --password-stdin --force
```
