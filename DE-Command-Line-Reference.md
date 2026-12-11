# Kommandozeilenreferenz

[English](Command-Line-Reference) · **Deutsch** · [Startseite](DE-Home)

```text
p16archiv [--version] <command> [options]
```

Ohne Befehl startet die [Desktop-App](DE-Desktop-App). `-h` zeigt befehlsspezifische Hilfe; datenausgebende Befehle bieten `--json`, die GUI liefert kein JSON-Ergebnis. Es gibt 34 Befehle.

## Konventionen

| Thema | Verhalten |
| --- | --- |
| Ausgabe | Lesbarer Text auf stdout, mit `--json` ein JSON-Dokument |
| Fehler | `Error: <message>` auf stderr, Steuerzeichen in Pfaden/Metadaten werden maskiert |
| Überschreiben | Nur mit `--force`; Extraktion ersetzt keine abweichenden Dateien |
| Formate | Endung bestimmt Format: `.p16archiv`, `.zip`, `.tar`, `.tar.gz`/`.tgz`, `.tar.bz2`/`.tbz2`, `.tar.xz`/`.txz` |
| Eingaben | Ordnerinhalt wird zu Archivpfaden; Symlinks abgelehnt, leere Ordner nicht gespeichert |
| Passwörter | Verdeckte Eingabe; `--password-stdin` liest stattdessen eine Zeile von stdin |

### Exitcodes

| Code | Bedeutung |
| --- | --- |
| 0 | Erfolg |
| 1 | `diff`: Archive unterscheiden sich |
| 2 | Fehler, ungültige Eingabe, fehlgeschlagene Prüfung, fehlgeschlagener Batch-Job, keine Recovery-Ergebnisse oder Bedienfehler |
| 130 | Unterbrochen (Strg+C) oder abgebrochen |

### Kompression (`-m`, `--method`, `--compression`)

| Wert | Natives Archiv | ZIP | TAR |
| --- | --- | --- | --- |
| `auto` (Standard) | Kleinste je Datei, siehe [AUTO](DE-Archive-Format#auto) | DEFLATE | nach Endung |
| `store` | V1, unkomprimiert | STORE | nach Endung |
| `zlib` | V2, zlib | DEFLATE | nach Endung |
| `lzma` | V2, XZ | LZMA | nach Endung |
| `bzip2` | V2, bzip2 | BZIP2 | nach Endung |

---

## Archive

### `pack`

Archiv aus Dateien und Ordnern erzeugen. Native Archive werden mit begrenztem Speicher geschrieben und geprüft.

```text
p16archiv pack INPUT... -o OUTPUT [-m METHOD] [--author TEXT] [--note TEXT] [--link URL]... [--exclude-cache] [--force]
```

| Option | Bedeutung |
| --- | --- |
| `-o, --output` | Zielarchiv (erforderlich) |
| `--author`, `--note` | Metadaten (nur native Archive) |
| `--link` | Link in Metadaten (wiederholbar) |
| `--exclude-cache` | `__pycache__`, `.pyc`, `.pyo` auslassen |
| `--force` | Vorhandene Ausgabe ersetzen |

### `list`

```text
p16archiv list ARCHIVE [--search TEXT]
```

Geprüfte Einträge mit Größe, gepackter Größe, Codec und Pfad. `--search`: Teilstring im Pfad, Groß-/Kleinschreibung ignoriert.

### `info`

```text
p16archiv info ARCHIVE
```

Dateianzahl, Gesamtbytes, Datenhash, gepackte Bytes, Formatversion, Metadaten und Quellformat.

### `verify`

```text
p16archiv verify ARCHIVE
```

Struktur, Pfade und native Hashes prüfen, ohne zu schreiben. ZIP/TAR nutzen formatspezifische Integritätsprüfungen (siehe [ZIP und TAR](DE-ZIP-and-TAR)).

### `extract`

```text
p16archiv extract ARCHIVE -o FOLDER [--member PATH]...
```

Erst prüfen, dann extrahieren. Identische Dateien werden wiederverwendet; abweichende vorhandene Dateien stoppen die Vorprüfung. `--member`: exakte Archivpfade, wiederholbar.

### `diff`

```text
p16archiv diff OLD NEW [--content-only]
```

Vergleicht Pfade, Inhalts-Hashes und Metadaten unabhängig von Kompression und Eintragsreihenfolge. Exitcode 1 bei Unterschieden. `--content-only` ignoriert Metadatenunterschiede für den Exitcode.

---

## Bearbeiten

Alle Befehle lesen `ARCHIVE`, schreiben `-o OUTPUT` und akzeptieren `-m METHOD` sowie `--force`. Zum Ersetzen der Quelle denselben Pfad plus `--force` angeben; bei zwischenzeitlich geänderter Quelle wird Speichern verweigert.

| Befehl | Syntax | Hinweise |
| --- | --- | --- |
| `convert` | `convert ARCHIVE -o OUTPUT` | Zwischen nativ, ZIP und TAR; unterstützte Zielendung nötig |
| `recompress` | `recompress ARCHIVE -o OUTPUT -m METHOD` | Gleiche Inhalte, neue Kompression |
| `add` | `add ARCHIVE INPUT... -o OUTPUT [--prefix FOLDER] [--exclude-cache]` | `--prefix`: Zielordner im Archiv |
| `remove` | `remove ARCHIVE MEMBER... -o OUTPUT` | Exakte Archivpfade |
| `rename` | `rename ARCHIVE OLD NEW -o OUTPUT` | Eintrag umbenennen/verschieben |
| `metadata` | `metadata ARCHIVE -o OUTPUT [--author TEXT] [--note TEXT] [--link URL]... [--clear-links]` | Nicht angegebene Felder bleiben erhalten |

Beim Schreiben von ZIP/TAR erfolgt ein Hinweis auf Verlust von P16-Metadaten, Zeitstempeln, Rechten und leeren Ordnern.

---

## SFX-Carts

### `detect`

```text
p16archiv detect INPUT... [--from-archive] [--exclude-cache]
```

Listet mögliche Starter ohne Ausführung: native Carts (`.p16`, `.pdf`) und Python-Starter gemäß [Regeln](DE-SFX-Carts#startdateien).

### `sfx`

```text
p16archiv sfx INPUT... -o CART.py [--autorun PATH | --detect] [options]
```

| Option | Bedeutung |
| --- | --- |
| `--from-archive` | Ein natives, ZIP- oder TAR-Archiv als Eingabe |
| `--autorun PATH` | Exakter `.py`-, `.p16`- oder `.pdf`-Pfad zum Start nach Extraktion |
| `--detect` | Einziger erkannter Starter (Fehler bei keinem/mehreren) |
| `-m {auto,store,zlib}` | Payload-Kompression (Standard `auto`) |
| `--include-cache` | Python-Caches in Python-Carts behalten (standardmäßig ausgelassen) |
| `--exclude-cache` | Caches beim Sammeln auslassen (nicht mit `--include-cache` kombinierbar) |
| `--manual FILE` | UTF-8-Manualtext |
| `--canvas FILE` | `.p16canvas`-Hintergrund |
| `--preset NAME` | `Classic` (Standard), `DOOM`, `Terminal`, `Ocean`, `Light` |
| `--title TEXT` | Titel (1–60 druckbare ASCII-Zeichen) |
| `--opaque-canvas` | Farbe 0 zeichnen statt transparent |
| `--hide-header` | Kein Titelbalken |
| `--force` | Bestehenden Cart ersetzen |

Ohne `--autorun` oder `--detect` nur Extraktion. Siehe [SFX-Carts](DE-SFX-Carts).

---

## Verschlüsselung

### `encrypt`

```text
p16archiv encrypt FILE -o OUTPUT [--algorithm ALG] [--kdf KDF] [--password-stdin] [--force]
```

| Option | Werte |
| --- | --- |
| `--algorithm` | `aes-256-gcm` (Standard), `chacha20-poly1305`, `hypercube7d` (Legacy) |
| `--kdf` | `auto` (Argon2id, falls verfügbar, sonst scrypt), `argon2id`, `scrypt` |

Passwort wird zweimal abgefragt (interaktiv). `hypercube7d` akzeptiert nur gültige native Archive, benötigt das [Backend](DE-Installation#älteres-hypercube7d-backend-optional) und gibt einen Legacy-Hinweis aus.

### `decrypt`

```text
p16archiv decrypt FILE -o OUTPUT [--password-stdin] [--force]
```

Automatische Formaterkennung; P16A wird vollständig authentifiziert, bevor Klartext geschrieben wird.

### `crypto-info`

```text
p16archiv crypto-info FILE.p16enc
```

Zeigt Header (Algorithmus, KDF, Parameter, Klartextgröße); kein Gültigkeitsnachweis. Siehe [Verschlüsselung](DE-Encryption).

---

## Signaturen und Vertrauen

| Befehl | Syntax |
| --- | --- |
| `keygen` | `keygen --private-key KEY --public-key PUB [--password-stdin]` |
| `sign` | `sign FILE -o FILE.p16sig --private-key KEY [--password-stdin] [--force]` |
| `verify-signature` | `verify-signature FILE --signature SIG (--public-key PUB \| --fingerprint FP) [--trust-store PATH]` |
| `key-fingerprint` | `key-fingerprint --public-key PUB` |
| `trust-add` | `trust-add --public-key PUB --label TEXT --fingerprint FP [--trust-store PATH]` |
| `trust-list` | `trust-list [--trust-store PATH]` |
| `trust-remove` | `trust-remove --fingerprint FP [--trust-store PATH]` |

Standard: `~/.p16archiv/trusted_keys.json`. Ablauf siehe [Signaturen und Vertrauen](DE-Signatures-and-Trust).

---

## Stapelverarbeitung

Alle Batch-Befehle außer `batch-verify` akzeptieren `--stop-on-error`, `--private-key` und `--password-stdin`. Schlüssel und Passwort werden nur bei Signatur-Jobs verwendet bzw. abgefragt.

| Befehl | Syntax | Ausgabe je Eingabe |
| --- | --- | --- |
| `batch-verify` | `batch-verify ARCHIVE...` | keine Datei |
| `batch-pack` | `batch-pack INPUT... -o DIR [--target-format FMT] [-m METHOD] [--include-cache]` | `DIR/<name>.<FMT>` |
| `batch-extract` | `batch-extract ARCHIVE... -o DIR` | neuer Ordner `DIR/<archive name>` |
| `batch-convert` | `batch-convert ARCHIVE... -o DIR [--target-format FMT] [-m METHOD]` | `DIR/<archive name>.<FMT>` |
| `batch-recompress` | `batch-recompress ARCHIVE... -o DIR [-m METHOD]` | gleicher Name und Format in `DIR` |
| `batch-sign` | `batch-sign FILE... -o DIR --private-key KEY` | `DIR/<name>.p16sig` |
| `batch-run` | `batch-run PLAN.p16batch` | laut Plan |

`--target-format`: `p16archiv` (Standard), `zip`, `tar`, `tar.gz`, `tar.bz2`, `tar.xz`. Ausgabeordner muss existieren; kein Job ersetzt vorhandene Ausgaben. Siehe [Stapelverarbeitung](DE-Batch-Jobs-Profiles-and-Settings).

---

## Wiederherstellung

| Befehl | Syntax |
| --- | --- |
| `recover` | `recover ARCHIVE` (nur Bericht; Exitcode 2, wenn nichts gerettet wurde) |
| `repair` | `repair ARCHIVE -o NEW.p16archiv [-m METHOD]` (kein Überschreiben) |

Siehe [Wiederherstellung](DE-Recovery).

---

## Desktop

`p16archiv gui` öffnet die Desktop-App (auch Standard ohne Befehl). Siehe [Desktop-App](DE-Desktop-App).

---

## Skriptbeispiel

```sh
#!/bin/sh
set -e
mkdir -p dist
p16archiv pack build/ -o dist/game.p16archiv --force
p16archiv verify dist/game.p16archiv --json > dist/verify.json
p16archiv sfx dist/game.p16archiv --from-archive --detect -o dist/game_cart.py --force
printf '%s\n' "$SIGNING_PASSWORD" | p16archiv sign dist/game.p16archiv -o dist/game.p16sig \
    --private-key keys/publisher.key --password-stdin --force
```
