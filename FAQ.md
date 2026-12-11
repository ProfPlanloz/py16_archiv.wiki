# Frequently asked questions

**English** · [Deutsch](DE-FAQ) · [Home](Home)

## Which compression should I choose?

Use `auto` for typical game projects. It compares codecs per file, with a fast pre-check for large, apparently incompressible files. Use `store` for very large native archives or when avoiding compression matters more than archive size. See [Archive Format](Archive-Format#auto).

## Is a verified archive safe to run?

Not necessarily. Verification checks archive structure, paths and data integrity; it does not review game code. An Ed25519 signature confirms file bytes against a trusted key, not the safety of the program. Only run carts from sources you trust. See [Signatures and Trust](Signatures-and-Trust).

## Does changing the SFX design reinstall my game?

No. The installation identity depends on content and start file, not design. Changing content or the start file can create a new directory. Back up saves and settings before removing old installations. See [SFX Carts](SFX-Carts#installation-folder-and-identity).

## Can I encrypt a file larger than 128 MiB?

Not in a single P16A v1 envelope. Compress the data if it reduces the file below the limit, or divide it into independently encrypted files. The modern envelope is not a streaming format. See [Encryption](Encryption).

## Why is ZIP/TAR conversion not lossless for metadata?

py16_archiv keeps regular-file bytes and paths, but not timestamps, permissions, empty directories or native P16 metadata. Keep the original archive when those properties matter. See [ZIP and TAR](ZIP-and-TAR).

## Can I recover a damaged encrypted file?

Recovery works on native, unencrypted archives and only salvages complete, hash-matching members. A damaged authenticated encrypted file cannot be decrypted successfully without restoring valid bytes from a backup. See [Recovery](Recovery).

## Where are local settings and trusted keys stored?

`~/.p16archiv/settings.json` and `~/.p16archiv/trusted_keys.json`. Keep backups when they matter; never put private keys or passwords in a public repository.

## Where can I report a bug?

See the [repository issues](https://github.com/ProfPlanloz/py16_archiv/issues). Include the py16_archiv version, Python version, operating system, exact command or GUI steps, and the error message. Do not attach private keys, passwords, private game data or sensitive paths.
