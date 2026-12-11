# Verschlüsselung

[English](Encryption) · **Deutsch** · [Startseite](DE-Home)

| | P16A (`.p16enc`) | Hypercube7D (`.p16Xarc7d`) |
| --- | --- | --- |
| Status | **Standard** seit 3.3.1 | Älteres Format zur Kompatibilität |
| Verfahren | AES-256-GCM (Standard), ChaCha20-Poly1305 | Hypercube7D (extern, nicht unabhängig geprüft) |
| Eingabe | Beliebige Datei bis 128 MiB | Native Archive (CLI prüft sie) |
| Voraussetzung | `cryptography` (Extra `security`) | Hypercube7D-Backend |

## Verwendung

```console
$ p16archiv encrypt mygame.p16archiv -o mygame.p16enc
Password:
Confirm password:
Created "mygame.p16enc"

$ p16archiv decrypt mygame.p16enc -o mygame.p16archiv
Password:
```

- `--algorithm chacha20-poly1305` wählt ChaCha20-Poly1305.
- `--kdf argon2id|scrypt` wählt die Schlüsselableitung (Standard `auto`).
- `--password-stdin` liest für Skripte eine Passwortzeile von stdin.
- `decrypt` erkennt das Format selbst.
- In der Desktop-App: **Security Manager**.

Ein falsches Passwort und eine manipulierte Datei führen zum selben Fehler. Es wird keine Ausgabedatei geschrieben:

```text
Error: Authentication failed: wrong password or modified encrypted file
```

## P16A-v1-Format

| Offset | Größe | Feld |
| ---: | ---: | --- |
| 0 | 4 | Magic `P16A` |
| 4 | 1 | Version `1` |
| 5 | 1 | Algorithmus: `1` = AES-256-GCM, `2` = ChaCha20-Poly1305 |
| 6 | 1 | KDF: `1` = Argon2id, `2` = scrypt |
| 7 | 9 | KDF-Parameter, Big Endian. Argon2id: `>IIB` = Zeitkosten, Speicher in KiB, Parallelität. scrypt: `>BII` = log2 N, r, p |
| 16 | 16 | Zufälliges Salt |
| 32 | 12 | Zufällige Nonce |
| 44 | n + 16 | Chiffretext, gefolgt vom 16-Byte-Authentifizierungstag |

Der 32-Byte-Schlüssel wird aus dem UTF-8-Passwort mit der gespeicherten KDF abgeleitet. Der gesamte 44-Byte-Header ist AEAD-Zusatzinformation (Associated Data); Veränderungen an Algorithmus, KDF-Parametern, Salt oder Nonce führen zum Fehlschlagen der Entschlüsselung.

<a name="key-derivation"></a>
### Schlüsselableitung

| KDF | Standardparameter | Wann verwendet |
| --- | --- | --- |
| Argon2id | t = 3, m = 64 MiB, p = 4 | `argon2-cffi` installiert (`--kdf auto`) oder `--kdf argon2id` |
| scrypt | N = 2^16, r = 8, p = 1 | sonst oder `--kdf scrypt` |

Beim Entschlüsseln werden nur Parameter innerhalb fester Grenzen akzeptiert:

- Argon2id: t ≤ 10, p ≤ 16, 8·p KiB ≤ m ≤ 256 MiB und t × m ≤ 1.048.576 (m in KiB)
- scrypt: log2 N ≤ 20, r ≤ 32, p ≤ 8, 128·r·N ≤ 256 MiB und dieser Wert × p ≤ 512 MiB

Diese Prüfungen begrenzen die akzeptierten Parameter und reduzieren das Risiko einer Ressourcenerschöpfung. Sie garantieren keine niedrige CPU- oder Speichernutzung, insbesondere bei parallelen Vorgängen.

### Eigenschaften und Grenzen

- Jede Verschlüsselung verwendet frisches Salt und eine frische Nonce.
- Vor dem Schreiben von Klartext wird die gesamte Datei authentifiziert. Entschlüsselte Dateien erhalten unter POSIX Rechte 0600.
- One-shot, kein Streaming: höchstens 128 MiB Klartext.
- `crypto-info` zeigt den Header ohne Passwort, beweist aber **nicht** die Integrität:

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

## Älteres Hypercube7D

- Explizit wählen mit `p16archiv encrypt ARCHIVE -o OUT.p16Xarc7d --algorithm hypercube7d` oder den Verschlüsselungsschaltflächen im Haupttab der Desktop-App.
- Die CLI akzeptiert nur gültige native Archive und weist auf das alte Format hin.
- Das Format (`P16E`, Version 2) speichert KDF (Argon2id oder scrypt), Parameter, Salt und Nonce in einem durch das Verfahren authentifizierten Header.
- Das Backend wird nur aus einem installierten Paket `hypercube7d` oder dem absoluten Pfad `P16ARCHIV_HYPERCUBE7D_DIR` geladen (siehe [Installation](DE-Installation#älteres-hypercube7d-backend-optional)).

Hypercube7D wurde nicht unabhängig geprüft. Für neue Dateien P16A verwenden.

## Empfehlungen

- Lange Passphrase nutzen; eine KDF verlangsamt Raten, rettet aber kein schwaches Passwort.
- Verschlüsselung verbirgt Inhalte, nicht die Herkunft. Dafür das Archiv zusätzlich [signieren](DE-Signatures-and-Trust).
- Passwort getrennt aufbewahren. `--password-stdin` ist für Secret-Stores und CI-Variablen gedacht, nicht für Passwörter im Shell-Verlauf.
