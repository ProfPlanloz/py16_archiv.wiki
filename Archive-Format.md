# Archive Format

**English** · [Deutsch](DE-Archive-Format) · [Home](Home)

`.p16archiv` is a UTF-8 text format. It is easy to inspect, diff and transport, and strict to parse. There are two versions:

- **Version 1:** STORE only, unchanged since the earliest releases
- **Version 2:** per-member compression (added in 2.2.0)

Every reader since 2.2.0 reads both. Older readers cannot read version 2.

## Version 1 (STORE)

```text
###### head ######
author = "Ada"
creation date = "2026-12-11"
links = ["https://example.com"]
directory numbers = 2
data hash = "feb8229addb3a1fce8f245f52250b4503b34dc90bb97eb70b8b1aa7ae1b7d6a1"
note = "Demo"
###### 1/2 ######
id = 1
hash = "98ea6e4f216f2fb4b69fff9b3a44842c38686ca685f3f55dc48c5d3fb1107be4"
directory = ""
name = "readme.txt"
contents = "aGkK"
>>>>>>END FILE<<<<<<
###### 2/2 ######
id = 2
hash = "36d6c653feb96ec9a161c92cea473be989d8c4126561618a544306faff263a7b"
directory = "game/"
name = "main.py"
contents = "aW1wb3J0IHB5MTYK"
>>>>>>END FILE<<<<<<
>>>>>>END DATA<<<<<<
```

## Version 2 (compressed)

The first line is `# P16ARCHIV v2`. Each member replaces `contents` with three fields:

```text
# P16ARCHIV v2
###### head ######
…
###### 1/2 ######
id = 1
hash = "98ea6e4f216f2fb4b69fff9b3a44842c38686ca685f3f55dc48c5d3fb1107be4"
directory = ""
name = "readme.txt"
compression = "zlib"
size = 3
payload = "eJzLyOQCAAIXANw="
>>>>>>END FILE<<<<<<
…
```

The different field name (`payload` instead of `contents`) keeps older readers from mistaking compressed bytes for file contents.

## Fields

### Header

| Field | Format | Meaning |
| --- | --- | --- |
| `author` | JSON string | Free text |
| `creation date` | JSON string | ISO date the archive was created (kept when it is edited) |
| `links` | JSON array of strings | URLs or references |
| `directory numbers` | integer ≥ 1 | Number of members N |
| `data hash` | 64 hex digits | SHA-256 of all original member bytes, concatenated in member order |
| `note` | JSON string | Free text |

### Member block `###### i/N ######`

| Field | Meaning |
| --- | --- |
| `id` | Must equal `i`. Members are numbered 1…N in order. |
| `hash` | SHA-256 (hex) of the **original** bytes |
| `directory` | Folder part of the path, ending in `/`, or `""` |
| `name` | File name (no `/`) |
| `contents` (v1) | Base64 of the original bytes |
| `compression` (v2) | `store`, `zlib`, `lzma` (XZ container) or `bzip2` |
| `size` (v2) | Original size in bytes |
| `payload` (v2) | Base64 of the compressed bytes |

The file ends with `>>>>>>END DATA<<<<<<`, optionally followed by line breaks. Anything else after it is an error. CRLF line endings are accepted when reading.

## Path rules

Paths are checked when packing, when reading and again when extracting.

- Relative POSIX paths. No empty, `.` or `..` parts, no leading `/` and no drive letters.
- None of the characters `\ : < > " | ? *` and no control characters.
- No part may end in a space or a dot.
- No Windows device names, with or without an extension: `CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9` (including the superscript variants ¹ ² ³).
- No two paths may differ only in case, and folder names must be spelled consistently (`Data/a` and `data/b` conflict).
- No path may be both a file and a folder (`a` and `a/b`).

In the desktop app's file list (and in `build_archive`), colliding names get a suffix: `name_2.ext`, `name_3.ext`, … The command line and archive editing report collisions as errors.

## Verification

An archive is only accepted when all of the following hold:

- The header, every block and both end markers are well-formed, and the members appear in order.
- Every path follows the rules above.
- Base64 is valid, and compressed streams are complete, have no trailing data and decode to exactly `size` bytes.
- Every per-member `hash` and the `data hash` match.

Decompression never produces more than the declared size, plus one byte to detect an overrun. Native archives are verified and extracted as a stream with bounded memory, and nothing reaches the destination folder before the whole archive has verified.

## AUTO

With `auto`, each member gets the smallest of STORE, zlib (level 6), bzip2 (level 9) and LZMA (preset 6); on a tie, STORE wins.

To save time, a member of **1 MiB or more** is stored without trying the codecs when both of these hold:

1. Four 64 KiB samples, spread evenly over the member, each shrink by less than 0.5 % with zlib level 1, so the data looks already compressed.
2. None of 16 anchors (64 bytes each, spread over the member) occurs a second time anywhere in it.

The second check catches long-range repetition, such as the same compressed asset stored twice in a ZIP, which LZMA's 8 MiB dictionary could halve. Repetition missed by every anchor can still cost a little compression. Members under 1 MiB always try every codec.

Packing and in-memory saving (Explorer, `build_archive`) make the same choice. AUTO produces version 2 even when every member ends up as STORE.

## Limits

| Limit | Value |
| --- | --- |
| Decoded size per compressed (v2) member | 256 MiB |
| Decoded size per compressed (v2) archive | 512 MiB |
| Members in a native archive (streaming parser) | 100,000 |
| Metadata line length (streaming parser) | 1 MiB |

STORE archives (version 1) have no decoded-size limit when they are streamed.

## Hashes are not signatures

The SHA-256 values detect corruption in file data. The global data hash is calculated from concatenated original member bytes, not a canonical serialization of paths, metadata or member boundaries. Anyone who changes an archive can recompute its hashes. To authenticate the exact archive bytes against a trusted publisher key, use [signatures](Signatures-and-Trust).
