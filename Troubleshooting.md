# Troubleshooting

**English** · [Deutsch](DE-Troubleshooting) · [Home](Home)

Error messages appear on stderr as `Error: …` (CLI), in a dialog (desktop app), or on the cart screen as `EXTRACT ERROR: …` / `START ERROR: …`.

## Files and outputs

| Message | Cause and fix |
| --- | --- |
| `Output already exists: … (use --force to replace it)` | The output file exists. Choose another name, or pass `--force` to replace it. |
| `Different file already exists: …` | Extraction would overwrite a file with different content. Nothing was written. Extract into an empty folder, or back up that file before removing it. |
| `Input and output must be different files` | Source and target are the same file, possibly through a link. |
| `Use --force to replace the source archive` | You edited an archive in place. Add `--force`, or write to a new file. |
| `Source archive changed on disk; use Save As to a new file` | The archive changed while it was open. Save under a new name. |
| `Source changed during packing: …` | A source file was modified while it was being packed. Close the program writing to it and pack again. |
| `Destination is a symbolic link` / `Symbolic link or junction blocked: …` | Extraction refuses links in the destination path. Use a real folder. |
| `No files selected (empty directories are not stored)` | The inputs contain no regular files. |
| `Not a regular source file: …` / `Symbolic link input: …` | Links, devices and special files are not packed. |

## Paths

| Message | Cause and fix |
| --- | --- |
| `Unsafe archive member: '…'` | The path breaks the [path rules](Archive-Format#path-rules): `..`, an absolute path, `\ : < > " \| ? *`, a trailing space or dot, or a device name like `CON` or `aux.txt`. Rename the file. |
| `Conflicting path capitalization: …` | `Data/x` and `data/y` in one archive. Use one spelling. |
| `Duplicate archive member: …` | Two inputs map to the same archive path (also when the paths differ only in case). |
| `File/directory collision: …` | Something is both a file and a folder (`a` and `a/b`). |

## Corrupt or unsupported archives

| Message | Meaning |
| --- | --- |
| `File hash mismatch: …`, `Global data hash mismatch` | Content was changed or damaged. Try [Recovery](Recovery). |
| `Missing archive end marker`, `Invalid file block i/N`, `Incomplete payload` | Truncated or malformed, often an incomplete download or copy. Try [Recovery](Recovery). |
| `Invalid or incomplete archive header` | Not a `.p16archiv` file, or damaged at the start |
| `Uncompressed size limit exceeded` | Over the [limits](Safety-and-Limits#resource-limits) for compressed archives. Use STORE (`-m store`) for very large data. |
| `Compressed archive exceeds 512 MiB of original data` | Same; split the data or use STORE. |
| `Unsupported archive extension; use P16, ZIP or TAR (decrypt encrypted archives first)` | 7z/RAR are not supported; `.p16Xarc7d` and `.p16enc` must be decrypted first. |
| `Encrypted ZIP members are not supported` | Re-create the ZIP without a password. |
| `Non-regular ZIP member` / `Non-regular TAR member` | The archive contains links or special files. |

## Encryption and signatures

| Message | Cause and fix |
| --- | --- |
| `Authentication failed: wrong password or modified encrypted file` | Wrong password, or the file was changed. Nothing was written. |
| `Install the optional security extra: pip install .[security]` | `cryptography` is missing (needed for AES/ChaCha). |
| `This file was encrypted with Argon2id, but 'argon2-cffi' is not installed…` | `pip install argon2-cffi`. |
| `The Hypercube7D crypto modules could not be loaded…` | Legacy format without its backend. Install `hypercube7d`, or set `P16ARCHIV_HYPERCUBE7D_DIR` to an absolute folder. |
| `P16ARCHIV_HYPERCUBE7D_DIR must be an absolute path` | Use a full path, not `.` or a relative folder. |
| `Authenticated encryption supports at most 128 MiB of plaintext` | Split the data into independently encrypted files, or compress it first if that brings the resulting file below 128 MiB. |
| `Empty password` / `Passwords do not match` | Enter the password again. |
| `Signed file hash mismatch` | The file differs from the one that was signed (also after recompressing or converting). |
| `Invalid signature or wrong public key` | Not signed by that key, or the signature was altered. |
| `Fingerprint does not match the independently confirmed key` | The key file is not the one the publisher announced. Do not trust it. |
| `Trust store changed; reload before editing` | The store was changed by another program. Run the command again. |

## Carts

> **Important:** Back up saves, settings and modified files before reinstalling or removing an old installation. Prefer renaming the folder over deleting it.

| Screen / message | Cause and fix |
| --- | --- |
| `EXTRACT ERROR: Archive integrity check failed` / `Archive size mismatch` / `Invalid compressed archive stream` | The cart file is damaged (incomplete copy, text-mode transfer). Copy it again as a binary file. |
| `EXTRACT ERROR: Different file exists: …` | A file in the installation folder was changed (for example a game that writes into its own data files). Carts never overwrite such changes. Back up saves, settings and modified files first. Rename the installation folder to keep a backup, then reinstall. Delete the old folder only when its data is no longer needed. |
| `START ERROR: Installed file changed: …` | Same cause, detected when starting. |
| `START ERROR: Missing game update/draw callbacks` | The starter did not reach its `py16.run(...)` line (for example, a condition skipped it). |
| An error inside your game | Tracebacks show your starter's original line numbers (carts built with 3.3.2 or newer). |
| The game was reinstalled into a new folder | The contents or start file changed; a new folder is expected. Back up or migrate saves and settings before manually removing old `extracted_p16_…` folders. |
| A cart from before 3.3.2 fails after its folder was moved | Rebuild it with a current version, or move the folder back. |

Errors while building a cart:

| Message | Fix |
| --- | --- |
| `…: expected exactly one conventional py16.run() call` | Exactly one `py16.run(update, draw[, init])` call, as a top-level statement or directly in `if __name__ == "__main__":`. See [starter rules](SFX-Carts#python-starter-rules). |
| `…: py16.run() must be a top-level statement or in a __main__ guard` | Move the call out of the function. |
| `…: unsupported or duplicate py16.run() keyword: …` | Only `update`, `draw`, `init` are allowed. |
| `Project module conflicts with engine/standard library: …` | Rename the module (for example `random.py` → `rng.py`). |
| `Start file must be .py, .p16 or .pdf` / `Start file is not in the archive: …` | Check `--autorun` (exact archive path, `/` separators). |
| `Expected exactly one start candidate, found N; use detect and --autorun` | Run `p16archiv detect …` and pass the file with `--autorun`. |
| `Title must contain 1–60 printable ASCII characters` | Shorten the title or remove special characters. |
| `Canvas needs exactly 224 rows; found …` | Not a complete 256×224 `.p16canvas` painting. |

## Desktop app

| Symptom | Fix |
| --- | --- |
| `No module named 'tkinter'` | Install Tkinter (see [Installation](Installation#tkinter)). The CLI works without it. |
| Drag and drop does nothing | `pip install ".[dnd]"`. |
| The window does not close | An operation is still running. Wait, or cancel it in its tab. |
| `Settings could not be loaded; reset explicitly before saving` | `settings.json` is unreadable. It was left untouched; back it up before using **Reset** in Batch & Settings. |
