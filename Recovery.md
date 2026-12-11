# Recovery

**English** · [Deutsch](DE-Recovery) · [Home](Home)

When an archive is damaged (truncated download, bad sector, a broken copy to a USB stick), the strict parser rejects it entirely. Recovery is a separate, opt-in path that salvages the complete members whose bytes match their stored hashes.

```console
$ p16archiv recover damaged.p16archiv
$ p16archiv repair damaged.p16archiv -o rescued.p16archiv
```

In the desktop app, use the **Recovery & Streaming** tab: **Scan**, **Repair**, and export the report.

## What counts as recovered

The scanner looks for block markers (`###### i/N ######`) anywhere in the file. A member is recovered only if:

- its block is complete (all fields, payload, closing quote, end marker),
- its path passes the normal [path rules](Archive-Format#path-rules),
- its payload decodes, and decompresses to exactly the declared size,
- its SHA-256 matches the hash in the block,
- it does not conflict with a member already recovered. The first valid member wins duplicates, case conflicts and file/folder conflicts.

After corrupt metadata or a missing delimiter, the scanner resumes at the next line, so one broken block does not hide the following ones.

## The report

`recover` lists every candidate as `recovered` (with size and hash) or `rejected` (with the reason). `--json` gives the full report: source, counts, recovered bytes, the declared member counts seen, and `global_integrity_verified: false`. The exit code is 0 if at least one member was recovered, otherwise 2.

## Repair

`repair` writes the recovered members into a **new** archive with fresh metadata and hashes. The note says `Recovered from damaged archive; original global integrity not established.`

- The source is never modified, and an existing output is never replaced.
- The new archive passes strict verification.

## Limits

- Missing bytes cannot be reconstructed: a member that is damaged anywhere is lost.
- Blocks without a recognizable marker may not appear in the report at all.
- Original metadata (author, note, links, date) is not copied, because it cannot be trusted.
- The original archive's completeness and global hash cannot be established. Recovered files are internally consistent, not authenticated; a valid [signature](Signatures-and-Trust) over the exact original file would be needed to establish its authenticity.
- Only native, unencrypted archives are supported. Decrypt first (a damaged encrypted file cannot be authenticated and is not decrypted at all).
- Size and candidate limits apply (at most 100,000 candidates, 256 MiB per member, 512 MiB in total).
- No recovered content is executed.
