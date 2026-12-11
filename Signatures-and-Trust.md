# Signatures and Trust

**English** · [Deutsch](DE-Signatures-and-Trust) · [Home](Home)

Signatures let players check that a file was signed by your key and was not changed, provided they have independently confirmed your public key. py16_archiv uses detached Ed25519 signatures (`.p16sig`) and a local store of public keys you have decided to trust. You need the `security` (or `signatures`) extra.

## For publishers

### 1. Create a key pair (once)

```console
$ p16archiv keygen --private-key publisher.key --public-key publisher.pub
Private key password:
Confirm password:
Created encrypted private key and public key
```

- `publisher.key` is an encrypted PKCS#8 private key, owner-only (0600). Keep it secret and back it up; nothing can recover it.
- `publisher.pub` is the PEM public key, which you share.

### 2. Publish your fingerprint

```console
$ p16archiv key-fingerprint --public-key publisher.pub
37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
```

The fingerprint is the SHA-256 of the raw 32-byte public key. Publish it somewhere players already trust: your website, a pinned forum post, your profile. That is what makes the key verifiable.

### 3. Sign each release

```console
$ p16archiv sign mygame.p16archiv -o mygame.p16sig --private-key publisher.key
Created detached signature: "mygame.p16sig"
```

Distribute `mygame.p16sig` next to the file. To sign many files, use `batch-sign` (see [Batch Jobs](Batch-Jobs-Profiles-and-Settings)).

## For players

### Trust a publisher (once)

Compare the fingerprint with the one the publisher published, then add the key:

```console
$ p16archiv trust-add --public-key publisher.pub --label "Ada (publisher)" \
      --fingerprint 37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
Trusted: 37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
```

`trust-add` refuses the key unless the fingerprint you type matches it. You must still perform the independent comparison yourself.

### Verify a download

```console
$ p16archiv verify-signature mygame.p16archiv --signature mygame.p16sig \
      --fingerprint 37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
Signature valid for supplied public key
```

Or, without the store, with an explicit key file: `--public-key publisher.pub`. Check that a signature is valid **and** comes from the key you expect; also verify the archive itself (`p16archiv verify`).

### Manage the store

```sh
p16archiv trust-list
p16archiv trust-remove --fingerprint <fp>
```

The store lives in `~/.p16archiv/trusted_keys.json` (owner-only); `--trust-store PATH` selects another file. The desktop app's **Security Manager** offers the same functions.

## Formats

### `.p16sig`

```json
{
  "version": 1,
  "algorithm": "ed25519-sha256-p16",
  "sha256": "cc5d44f201bdb2a39969c146d37365f34060cdb4a10fdc8bd23cc547fcedb7b9",
  "signature": "APKBw2j3J/+JLrKkk3g3b1be7jx7tB7CENOUohazAbnem7DOv9VG9Pg/KbJs78YEdCRXNmzypLo33V7YC/5SBA=="
}
```

- The signed message is `"P16ARCHIV detached signature v1\0"` (ASCII, ending with a NUL byte) followed by the 32-byte SHA-256 of the exact file bytes.
- `signature` is the 64-byte Ed25519 signature in Base64.
- A signature covers the file's bytes, not its logical contents. Recompressing or converting an archive needs a new signature.

### Trust store

```json
{
  "version": 1,
  "keys": {
    "<fingerprint>": {"label": "Ada (publisher)", "key": "<Base64 raw public key>"}
  }
}
```

- Labels have 1–200 printable characters, and the store holds at most 1,000 keys.
- On loading, every entry is checked: the fingerprint must match its key.
- If the file changed on disk since it was loaded, saving is refused (`Trust store changed; reload before editing`).

## Limits

- The store is a local list protected by your OS account. It is not a certificate authority: there is no revocation, expiry or key rotation. To stop trusting a key, remove it.
- Signatures authenticate file bytes against the supplied public key. Publisher identity depends on independently confirming that key. They do not make the content safe to run.
- Carts do not check signatures themselves. Verify a cart file before copying it to the console.
