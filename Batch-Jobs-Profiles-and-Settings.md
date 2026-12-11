# Batch Jobs, Profiles and Settings

**English** · [Deutsch](DE-Batch-Jobs-Profiles-and-Settings) · [Home](Home)

## Batch jobs

Batch jobs run one after another and independently of each other. No job ever replaces an existing output, and each job reports its own result.

### From the command line

```sh
p16archiv batch-verify releases/*.p16archiv
p16archiv batch-pack games/* -o dist/ --target-format p16archiv -m auto
p16archiv batch-convert dist/*.p16archiv -o zips/ --target-format zip
p16archiv batch-extract dist/*.p16archiv -o unpacked/
p16archiv batch-recompress old/*.p16archiv -o new/ -m lzma
p16archiv batch-sign dist/*.p16archiv -o dist/ --private-key keys/publisher.key
```

| Command | Output for each input |
| --- | --- |
| `batch-pack` | `DIR/<input name>.<format>` (folders are packed like `pack`) |
| `batch-extract` | a new folder `DIR/<archive name without suffix>` |
| `batch-convert` | `DIR/<archive name>.<format>` |
| `batch-recompress` | `DIR/<same name>`, in the same format |
| `batch-sign` | `DIR/<file name>.p16sig` |

- Before anything runs, the whole batch is checked: outputs may not overlap inputs or each other, and paths are compared case-insensitively to be safe on any volume.
- The output folder must exist.
- `--stop-on-error` skips the remaining jobs after the first failure. Otherwise every job runs.
- Ctrl+C cancels: completed outputs remain, the current job is cancelled at the next checkpoint, and the rest are skipped. External-format and crypto jobs may finish before the cancellation takes effect.
- The exit code is 0 if all jobs succeeded, 2 if any failed and 130 if the batch was cancelled.
- A failed `batch-extract` job may leave the files it had already completed; its folder is removed only if it is empty. There is no rollback.

### Plans (`.p16batch`)

A plan is a reviewed, reusable list of jobs. Build it in the desktop app (**Batch & Settings → Save plan**) or with the [Python API](Python-API), then run it:

```console
$ p16archiv batch-run convert.p16batch
OK convert "/tmp/wikidemo/mygame.p16archiv" -> "/tmp/wikidemo/dist/mygame.zip"
```

```json
{
  "version": 1,
  "jobs": [
    {
      "action": "convert",
      "source": "/tmp/wikidemo/mygame.p16archiv",
      "output": "/tmp/wikidemo/dist/mygame.zip",
      "method": "auto",
      "exclude_cache": true
    }
  ]
}
```

| Field | Values |
| --- | --- |
| `action` | `verify`, `pack`, `extract`, `convert`, `recompress`, `sign` |
| `source`, `output` | Absolute paths. `verify` has no output, `sign` writes a `.p16sig`, and `recompress` keeps the format. |
| `method` | `auto`, `store`, `zlib`, `lzma`, `bzip2` |
| `exclude_cache` | `true` or `false` (for `pack`) |

Plans contain no passwords, key locations or commands, and loading a plan never runs it. They are limited to 1,000 jobs and 2 MiB. A signing plan needs `--private-key` on the command line; the password is asked for at run time.

## Build profiles (`.p16profile`)

Profiles store recurring build settings for the desktop app (**Studio Tools**):

```json
{
  "version": 1,
  "author": "Ada",
  "note": "Release build",
  "links": ["https://example.com"],
  "autorun": "main.py",
  "archive_compression": "AUTO",
  "sfx_compression": "AUTO",
  "exclude_cache": true
}
```

A profile never contains source lists, output paths, passwords or design assets, and loading one never runs a cart. Unknown fields are rejected.

## Settings (`settings.json`)

The desktop app keeps local preferences in `~/.p16archiv/settings.json` (owner-only, written atomically):

| Key | Meaning |
| --- | --- |
| `archive_compression`, `sfx_compression` | Default compression |
| `exclude_cache` | Default cache policy |
| `batch_stop_on_error` | Default for the batch queue |
| `remember_recent`, `recent` | Up to 20 recently opened Explorer archives |
| `remember_history`, `history` | Up to 100 batch results (time, action, source, output, status; never passwords, keys or error texts) |

- Files from other releases with the same schema version load: missing keys get their defaults, unknown keys are kept and written back.
- An unreadable file is left untouched, and the app refuses to save until you choose **Reset** explicitly.
- Concurrent writers (two app windows) are not supported.
- Jobs run from the command line do not add to the history.
