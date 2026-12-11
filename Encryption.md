# Encryption

**English** · [Deutsch](DE-Encryption) · [Home](Home)

py16_archiv has two encryption formats:

| | P16A envelope (`.p16enc`) | Hypercube7D (`.p16Xarc7d`) |
| --- | --- | --- |
| Status | **Default** since 3.3.1 | Legacy, for compatibility |
| Ciphers | AES-256-GCM (default), ChaCha20-Poly1305 | Hypercube7D (external, not independently reviewed) |
| Input | Any file up to 128 MiB | Native archives (checked by the CLI) |
| Requires | `cryptography` (extra `security`) | the Hypercube7D backend |

## Using it

```console
$ p16archiv encrypt mygame.p16archiv -o mygame.p16enc
Password:
Confirm password:
Created "mygame.p16enc"

$ p16archiv decrypt mygame.p16enc -o mygame.p16archiv
Password:
```

- `--algorithm chacha20-poly1305` selects ChaCha20-Poly1305.
- `--kdf argon2id|scrypt` selects the key derivation (default `auto`).
- `--password-stdin` reads one password line from stdin, for scripts.
- `decrypt` detects the format itself.
- In the desktop app, use the **Security Manager** tab.

A wrong password and a modified file give the same error, and no output is written:

```text
Error: Authentication failed: wrong password or modified encrypted file
```

## P16A v1 envelope

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 4 | Magic `P16A` |
| 4 | 1 | Version `1` |
| 5 | 1 | Algorithm: `1` = AES-256-GCM, `2` = ChaCha20-Poly1305 |
| 6 | 1 | KDF: `1` = Argon2id, `2` = scrypt |
| 7 | 9 | KDF parameters, big-endian. Argon2id: `>IIB` = time cost, memory cost in KiB, parallelism. scrypt: `>BII` = log2 N, r, p |
| 16 | 16 | Random salt |
| 32 | 12 | Random nonce |
| 44 | n + 16 | Ciphertext followed by the 16-byte authentication tag |

- The key is 32 bytes, derived from the UTF-8 password with the recorded KDF.
- The whole 44-byte header is the AEAD associated data, so a changed algorithm, KDF parameter, salt or nonce makes decryption fail.

### Key derivation

| KDF | Default parameters | Used when |
| --- | --- | --- |
| Argon2id | t = 3, m = 64 MiB, p = 4 | `argon2-cffi` is installed (`--kdf auto`) or `--kdf argon2id` |
| scrypt | N = 2^16, r = 8, p = 1 | otherwise, or `--kdf scrypt` |

When decrypting, parameters from the header are only accepted within fixed limits:

- Argon2id: t ≤ 10, p ≤ 16, 8·p KiB ≤ m ≤ 256 MiB, and t × m ≤ 1,048,576 (m in KiB)
- scrypt: log2 N ≤ 20, r ≤ 32, p ≤ 8, 128·r·N ≤ 256 MiB, and that value × p ≤ 512 MiB

These checks bound accepted KDF parameters and reduce resource-exhaustion risk. They do not guarantee low CPU or memory use, especially for concurrent operations.

### Properties and limits

- Every encryption uses a fresh salt and nonce.
- Decryption authenticates the whole file before writing any plaintext. Decrypted files are created owner-only (0600).
- One-shot, not streaming: at most 128 MiB of plaintext.
- `crypto-info` shows the header without the password. It does **not** prove the file is intact:

```console
$ p16archiv crypto-info mygame.p16enc --json
{
  "algorithm": "aes-256-gcm",
  "version": 1,
  "kdf": "argon2id",
  "parameters": {
    "time_cost": 3,
    "memory_cost": 65536,
    "parallelism": 4
  },
  "plaintext_bytes": 1241,
  "authenticated": false
}
```

## Legacy Hypercube7D

- Select it explicitly with `p16archiv encrypt ARCHIVE -o OUT.p16Xarc7d --algorithm hypercube7d`, or with the encryption buttons on the desktop app's main tab.
- The CLI accepts only valid native archives and prints a legacy note.
- The format (`P16E`, version 2) records the KDF (Argon2id or scrypt) and its parameters, salt and nonce in a header that is authenticated by the cipher.
- The backend is loaded only from an installed `hypercube7d` package or from `P16ARCHIV_HYPERCUBE7D_DIR` (absolute path); see [Installation](Installation#legacy-hypercube7d-backend-optional).

Hypercube7D has not been independently reviewed. Use the P16A envelope for new files.

## Good practice

- Use a long passphrase. The KDF slows down guessing but cannot save a weak password.
- Encryption hides content, not who published it; for that, [sign](Signatures-and-Trust) the archive as well.
- Keep the password separate from the encrypted file. `--password-stdin` is meant for secret stores and CI variables, not for passwords in shell history.
