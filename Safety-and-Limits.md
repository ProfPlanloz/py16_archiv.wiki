# Safety and Limits

**English** · [Deutsch](DE-Safety-and-Limits) · [Home](Home)

## No accidental overwrites

| Situation | Behaviour |
| --- | --- |
| Output exists | Refused unless `--force` (CLI) or you confirm (desktop) |
| Input and output are the same file | Normally refused (also through links and aliases); archive editing can replace its source with `--force` / confirmation if unchanged |
| Extracting onto an identical file | Reused |
| Extracting onto a different file | Refused, before anything is written |
| Saving an edited archive over its source | Needs confirmation, and is refused if the source changed on disk since it was opened |
| Batch jobs | Never replace outputs; overlaps are rejected before the batch runs |
| SFX carts | Complete files cut off by older carts; never overwrite other changes |

### Atomic publication

Every output is written to a hidden temporary file in the target folder, flushed and synced, and only then given its final name. A completed file is normally published under its final name only after writing and syncing. The placeholder fallback can leave an empty final-name file after a hard crash or power loss.

When an existing file must not be replaced, the final step is one of the following, chosen in this order:

1. **Atomic rename without replace:** Linux `renameat2(RENAME_NOREPLACE)`, macOS `renamex_np(RENAME_EXCL)`, Windows `os.rename`.
2. **Hard link**, if the file system does not support step 1.
3. **Exclusive placeholder:** the name is created with `O_EXCL` and then replaced by the temporary file. This is for file systems with neither, such as some FAT/exFAT/NTFS drivers.

Steps 1 and 2 provide no-replace semantics. Step 3 reserves an unused name and then replaces its own empty placeholder; it is not equivalent to an atomic no-replace primitive if another process changes the destination between those operations. Avoid concurrent or untrusted writers in the destination directory. Since 3.3.2 this works on FAT/exFAT USB sticks and SD cards; until then it required hard links. New directory entries are synced on POSIX systems (best effort).

### Temporary files

| Name | Where | Used by |
| --- | --- | --- |
| `.p16archiv-*.tmp` | beside the output | every write |
| `.p16pack-*/` | beside the output | AUTO packing (codec candidates) |
| `.p16archiv-stage-*/` | in the destination, or its nearest existing parent | extraction (verified files before publication) |
| `.<name>.p16part` | in the cart's installation folder | SFX carts |

They are removed on success, on errors and on cancellation. After a hard crash or power loss they can remain; remove them only after all jobs using them have ended. Nothing is staged in the system temporary folder, which is often held in RAM.

## Permissions

On POSIX systems:

- Archives, carts, reports and extracted files get the usual permissions for new files (0666 minus your umask, typically 0644).
- **Private keys, the trust store, `settings.json` and decrypted files** are owner-only (0600).

Before 3.4.1, most outputs were 0600.

## Paths and links

- Archive paths follow strict [rules](Archive-Format#path-rules) that make them safe on Windows, macOS and Linux. Absolute paths, `..` and device names are rejected.
- Extraction refuses a destination that is a symbolic link, and any symbolic link or junction along a target path.
- Symbolic-link inputs and outputs are refused by the normal archive workflows. Path checks are not a guarantee against concurrent hostile changes to the file system; use a destination and source tree you control.

## Nothing is executed

- Packing, verifying, previewing and start-file detection only read data; Python starters are parsed, not imported.
- The Explorer previews text and hex only.
- Code runs only on the console, when the player starts the game from a cart.

## Resource limits

| Limit | Value |
| --- | --- |
| Compressed (V2) member, decoded | 256 MiB |
| Compressed (V2) archive, decoded | 512 MiB |
| Members per native archive | 100,000 |
| Metadata line (streaming parser) | 1 MiB |
| ZIP/TAR container (in memory) | 640 MiB |
| SFX payload | 512 MiB |
| P16A plaintext | 128 MiB |
| `.p16canvas` file | 512 KiB |
| Batch plan | 1,000 jobs, 2 MiB |
| Settings, profiles, trust store files | 1 MiB each |
| Trusted keys | 1,000 |
| Key and signature files | 64 KiB |

- Native decompression is bounded by the declared size; external formats also have format-specific limits. These are not a guarantee of low peak memory or CPU usage.
- Key derivation parameters read from encrypted files are capped (see [Encryption](Encryption#key-derivation)).
- Native verification, extraction and packing run in bounded memory: about 0.3 MiB of Python allocations for STORE. AUTO additionally holds the LZMA encoder (about 94 MiB at preset 6). These figures are not a cap on total process memory.

## Known limitations

- Hashes detect corruption, not authenticity. [Signatures](Signatures-and-Trust) authenticate exact file bytes against an independently trusted public key.
- The P16A envelope is one-shot (128 MiB), not streaming.
- ZIP/TAR, the Explorer and the in-memory APIs hold whole archives in memory.
- Extraction publishes file by file. There is no rollback of files already published when a later one fails.
- Concurrent writers to the same settings or trust store file are not supported.
- Windows and macOS rename primitives, real FAT/exFAT hardware and the real py-16 console are not covered by the automated tests (a FUSE file system emulates FAT behaviour; see [Development](Development#fat-test-volume)).
