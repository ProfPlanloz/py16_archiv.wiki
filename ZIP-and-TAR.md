# ZIP and TAR

**English** · [Deutsch](DE-ZIP-and-TAR) · [Home](Home)

py16_archiv reads and writes ZIP and TAR (plain, gzip, bzip2, XZ), so that archives can travel to and from other tools. The [Archive Explorer](Desktop-App#archive-explorer), `list`, `info`, `verify`, `extract`, `convert`, the editing commands and `sfx --from-archive` all accept them.

| Format | Suffixes |
| --- | --- |
| ZIP | `.zip` |
| TAR | `.tar` |
| TAR + gzip | `.tar.gz`, `.tgz` |
| TAR + bzip2 | `.tar.bz2`, `.tbz2` |
| TAR + XZ | `.tar.xz`, `.txz` |

## What is kept

Only **regular files: their paths and bytes.** These are not kept:

- empty folders
- timestamps and permissions
- owners, links and devices
- P16 metadata (author, note, links, date)

Commands that write ZIP or TAR print a note about this; the desktop app asks for confirmation.

## Reading

Reading is as strict as for native archives:

- Paths must follow the [path rules](Archive-Format#path-rules). Leading `./` is accepted; absolute paths and `..` are not.
- No duplicates, case conflicts or file/folder collisions.
- Only regular files and folders. Symbolic links, hard links, devices and sparse TAR entries are refused, as are encrypted ZIP entries.
- ZIP: CRC-32 checked, sizes bounded; methods stored, DEFLATE, BZIP2, LZMA.
- TAR: headers, end blocks and the compressed stream are checked. A single complete gzip/XZ stream is required, with zero padding allowed only where the formats permit it.

SHA-256 values for ZIP/TAR members are calculated while reading. Unlike native archives, nothing is stored to compare them against, so they do not prove anything about the original.

## Writing

- ZIP: `auto` and `zlib` use DEFLATE, `store`, `lzma` and `bzip2` map to the ZIP methods of the same name. Files get mode 0644.
- TAR: PAX format, with compression taken from the suffix and mode 0644.
- Every export is read back and compared with the source hashes before it is published.

## Limits

- ZIP and TAR are processed in memory. The container may be at most 640 MiB, with at most 512 MiB of decoded data, 256 MiB per file and 100,000 entries.
- Peak memory usage may exceed the container size. Not supported: encrypted ZIP, 7z, RAR. Decrypt `.p16enc` and `.p16Xarc7d` files first.
