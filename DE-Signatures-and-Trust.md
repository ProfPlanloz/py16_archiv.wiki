# Signaturen und Vertrauen

[English](Signatures-and-Trust) · **Deutsch** · [Startseite](DE-Home)

Signaturen ermöglichen Spielern, die Herkunft und Unverändertheit einer Datei zu prüfen, sofern der öffentliche Schlüssel unabhängig bestätigt wurde. py16_archiv verwendet separate Ed25519-Signaturen (`.p16sig`) und einen lokalen Speicher vertrauenswürdiger öffentlicher Schlüssel. Benötigt wird das Extra `security` oder `signatures`.

## Für Herausgeber

### 1. Schlüsselpaar erstellen (einmalig)

```console
$ p16archiv keygen --private-key publisher.key --public-key publisher.pub
Private key password:
Confirm password:
Created encrypted private key and public key
```

- `publisher.key`: verschlüsselter privater PKCS#8-Schlüssel, nur für den Besitzer (0600). Geheim halten und sichern; ein verlorener Schlüssel ist nicht wiederherstellbar.
- `publisher.pub`: öffentlicher PEM-Schlüssel zum Weitergeben.

### 2. Fingerabdruck veröffentlichen

```console
$ p16archiv key-fingerprint --public-key publisher.pub
37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
```

Der Fingerabdruck ist der SHA-256 des rohen 32-Byte-Public-Keys. Veröffentliche ihn über einen bereits vertrauenswürdigen Kanal (Website, angehefteter Forenbeitrag, Profil).

### 3. Jedes Release signieren

```console
$ p16archiv sign mygame.p16archiv -o mygame.p16sig --private-key publisher.key
Created detached signature: "mygame.p16sig"
```

Die `.p16sig` zusammen mit der Datei verteilen. Für viele Dateien: `batch-sign` (siehe [Stapelverarbeitung](DE-Batch-Jobs-Profiles-and-Settings)).

## Für Spieler

### Herausgeber vertrauen (einmalig)

Den Fingerabdruck unabhängig mit der veröffentlichten Angabe vergleichen, dann den Schlüssel hinzufügen:

```console
$ p16archiv trust-add --public-key publisher.pub --label "Ada (publisher)" \
      --fingerprint 37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
Trusted: 37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
```

`trust-add` akzeptiert den Schlüssel nur bei übereinstimmendem eingegebenem Fingerabdruck. Der Benutzer muss die unabhängige Bestätigung tatsächlich selbst durchführen.

### Download prüfen

```console
$ p16archiv verify-signature mygame.p16archiv --signature mygame.p16sig \
      --fingerprint 37524c510685983c5c57077c0a93bcda1e3d4ad2f1e090f3b3a48355491f3bcd
Signature valid for supplied public key
```

Alternativ ohne Vertrauensspeicher: `--public-key publisher.pub`. Nicht nur die Gültigkeit der Signatur prüfen, sondern auch, ob der Schlüssel der erwartete ist. Das Archiv selbst zusätzlich mit `p16archiv verify` prüfen.

### Speicher verwalten

```sh
p16archiv trust-list
p16archiv trust-remove --fingerprint <fp>
```

Standardpfad: `~/.p16archiv/trusted_keys.json` (nur Besitzer); `--trust-store PATH` wählt eine andere Datei. Der **Security Manager** bietet dieselben Funktionen.

## Formate

### `.p16sig`

```json
{
  "version": 1,
  "algorithm": "ed25519-sha256-p16",
  "sha256": "cc5d44f201bdb2a39969c146d37365f34060cdb4a10fdc8bd23cc547fcedb7b9",
  "signature": "APKBw2j3J/+JLrKkk3g3b1be7jx7tB7CENOUohazAbnem7DOv9VG9Pg/KbJs78YEdCRXNmzypLo33V7YC/5SBA=="
}
```

- Signiert wird `"P16ARCHIV detached signature v1\0"` (ASCII mit abschließendem NUL-Byte), gefolgt vom 32-Byte-SHA-256 der exakten Dateibytes.
- `signature` enthält die 64-Byte-Ed25519-Signatur als Base64.
- Die Signatur erfasst Dateibytes, nicht logischen Inhalt. Nach Rekompres­sion oder Konvertierung ist eine neue Signatur nötig.

### Vertrauensspeicher

```json
{
  "version": 1,
  "keys": {
    "<fingerprint>": {"label": "Ada (publisher)", "key": "<Base64 raw public key>"}
  }
}
```

- Bezeichnungen: 1–200 druckbare Zeichen; maximal 1.000 Schlüssel.
- Beim Laden wird jeder Eintrag geprüft: Fingerabdruck und Schlüssel müssen übereinstimmen.
- Hat sich die Datei seit dem Laden geändert, wird das Speichern verweigert (`Trust store changed; reload before editing`).

## Grenzen

- Lokale, vom Betriebssystemkonto geschützte Liste, keine Zertifizierungsstelle; kein Widerruf, Ablaufdatum oder Schlüsselwechsel. Nicht mehr vertrauenswürdige Schlüssel entfernen.
- Signaturen authentifizieren Dateibytes gegen den angegebenen öffentlichen Schlüssel; die Herausgeberidentität hängt von dessen unabhängiger Bestätigung ab. Sie garantieren keine ungefährliche Ausführung.
- Carts prüfen selbst keine Signaturen. Cart-Datei vor dem Kopieren auf die Konsole verifizieren.
