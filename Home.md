# py16_archiv

**English** · [Deutsch](DE-Home) · [Home](Home)

**Archive and self-extracting cartridge tools for the py-16 fantasy console.**

py16_archiv packs game folders into verified archives, converts them to and from ZIP/TAR, and turns them into self-extracting carts that install and start a game on the console or in the web player. It also encrypts and signs archives. A desktop app and a command line share the same code.

This wiki describes **version 3.4.1**. [Source repository](https://github.com/ProfPlanloz/py16_archiv)

**Naming:** The project is called **py16_archiv**. In version 3.4.1, the installed command and Python package remain `p16archiv`; native archives retain the `.p16archiv` extension.

## Start here

| If you want to… | Read |
| --- | --- |
| install py16_archiv | [Installation](Installation) |
| pack your first game and build a cart | [Getting Started](Getting-Started) |
| use the desktop app | [Desktop App](Desktop-App) |
| look up a command or an option | [Command-Line Reference](Command-Line-Reference) |
| understand how carts install and start games | [SFX Carts](SFX-Carts) |
| fix an error message | [Troubleshooting](Troubleshooting) |

## Reference

- [FAQ](FAQ): short answers to common questions
- [Archive Format](Archive-Format): the native `.p16archiv` text format (version 1 and 2), hashes, compression, path rules
- [Encryption](Encryption): the authenticated P16A envelope (`.p16enc`) and the legacy Hypercube7D format
- [Signatures and Trust](Signatures-and-Trust): detached Ed25519 signatures and the local trusted-key store
- [Batch Jobs, Profiles and Settings](Batch-Jobs-Profiles-and-Settings): `.p16batch` plans, `.p16profile`, `settings.json`
- [Recovery](Recovery): salvaging damaged archives
- [ZIP and TAR](ZIP-and-TAR): what interchange keeps and what it drops
- [Safety and Limits](Safety-and-Limits): no-overwrite guarantees, temporary files, permissions, size limits
- [Python API](Python-API): using py16_archiv from your own scripts
- [Development](Development): tests, the FAT test volume, formatting, CI, releases

## Design principles

- **Verify before trusting.** Native archives are checked for structure, paths, per-file SHA-256 and the global data hash before files are published. ZIP/TAR use format-specific checks. Native hashes cover member data, not all metadata and paths; they are not signatures.
- **Never overwrite by accident.** Existing outputs are replaced only with `--force` in the CLI or explicit confirmation in the desktop app. Extraction refuses existing files with different content. Completed files are published from temporary files. On file systems that need the exclusive-placeholder fallback, a hard crash can leave an empty destination file. Extraction is not an all-or-nothing transaction; see [Safety and Limits](Safety-and-Limits).
- **Never execute content.** Packing, verifying and start-file detection only read and parse files.
- **Bounded resources.** Decompression is limited to the declared sizes, native archives are streamed, and every format has explicit limits.

## File types at a glance

| Extension | What it is |
| --- | --- |
| `.p16archiv` | Native archive (text, Base64 payloads) |
| `.py` (from `sfx`) | Self-extracting cart: Python source for the console |
| `.p16enc` | Authenticated encrypted file (AES-256-GCM or ChaCha20-Poly1305) |
| `.p16Xarc7d` | Legacy Hypercube7D encrypted archive |
| `.p16sig` | Detached Ed25519 signature (JSON) |
| `.p16batch` | Batch plan (JSON) |
| `.p16profile` | Build profile (JSON) |
| `.p16canvas` | 256×224 background painting for carts (from the py-16 Animator) |
