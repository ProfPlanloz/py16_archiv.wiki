# Desktop App

**English** · [Deutsch](DE-Desktop-App) · [Home](Home)

Start it with `p16archiv` (no arguments), `p16archiv gui` or `python -m p16archiv`. It needs Tkinter (see [Installation](Installation#tkinter)). With the `dnd` extra you can drag files and folders into the file list.

Long operations run in background threads, so the window stays responsive. Workers never call Tk directly: progress, status and results reach the window through a queue that the main thread reads every 40 ms. If an operation is still running, the window refuses to close.

## Tabs

### Archive & Unpack

The main workflow.

- **Files:** add files or a project folder. The list shows the archive path for each file.
- **Metadata:** author, note and links (comma-separated).
- **Compression:** AUTO, STORE, ZLIB, LZMA or BZIP2 for archives; AUTO, STORE or ZLIB for carts.
- **Save archive:** writes a `.p16archiv` (verified before it is published).
- **Verify / Unpack:** checks an archive, or extracts it without replacing different files.
- **Start file:** pick from the list, or let **Detect** find the single conventional starter.
- **Save SFX cart:** builds the self-extracting cart, using the manual and design from the next two tabs.
- **Encryption (Hypercube7D):** the legacy format. Without the backend the tab shows "Crypto modules missing!" and the buttons report an error; for new files, use the Security Manager.

### PDF Manual (SFX-Cart)

The py-16 manual block (`@manual … @end`) that is embedded as comment lines at the top of generated carts. If you load the cart into py-16 and export it as a PDF (F7), this text is printed on the cover. The tab starts with a default manual.

### SFX Design Editor

What the cart screen looks like, with a live preview.

- Presets: Classic, DOOM, Terminal, Ocean, Light
- Title: 1–60 printable ASCII characters
- Palette indices (0–255) for background, title bar, texts, path and button
- A `.p16canvas` background (256×224, V1 or V2), optionally with color 0 transparent, and an option to hide the title bar

Changing the design never changes where a game installs (see [SFX Carts](SFX-Carts#installation-folder-and-identity)).

### Archive Explorer

Opens native, ZIP and TAR archives. Everything is verified first.

- Tree view, case-insensitive search, sizes, codec, savings and SHA-256 per file
- Read-only text and hex previews (nothing is executed or rendered)
- Extract selected files or folders, add files and folders, rename or move, remove, edit metadata
- **Save**, **Save As** (the suffix picks the format) and **Recompress**

Edits stay in memory until you save. Saving over the source asks for confirmation and refuses if the file changed on disk in the meantime.

### Studio Tools

- **Batch verification** of many archives, with a result per archive and cancellation
- **Compare** two archives by path, content hash and metadata
- **Build profiles** (`.p16profile`): save or apply author, note, links, start file, compression and cache policy
- Export results as JSON

### Security Manager

- AES-256-GCM / ChaCha20-Poly1305 encryption of any file up to 128 MiB, with automatic format detection when decrypting
- Header inspection
- Ed25519 key pairs (encrypted private key), detached signing, verification against an explicit public key
- The trusted publisher key store: add (with an independently confirmed fingerprint), list, remove

See [Encryption](Encryption) and [Signatures and Trust](Signatures-and-Trust).

### Recovery & Streaming

- **Scan** a damaged native archive and see which members are intact
- **Repair** into a new archive
- A cancellable streaming pack of the current file list, with read throughput and ETA
- Export the report as JSON

See [Recovery](Recovery).

### Batch & Settings

- **Task queue:** add jobs, reorder, remove, run with confirmation, cancel, per-job results, JSON report
- **Plans:** load and save `.p16batch` files (loading never runs them)
- **Settings & history:** compression defaults, recent Explorer archives, batch history, clear or reset

Signing jobs use one private key and password that you choose at run time. Neither is ever saved.

The View menu gives access to all tabs on narrow screens.
