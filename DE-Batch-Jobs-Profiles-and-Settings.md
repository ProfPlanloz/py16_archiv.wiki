# Stapelverarbeitung, Profile und Einstellungen

[English](Batch-Jobs-Profiles-and-Settings) · **Deutsch** · [Startseite](DE-Home)

## Stapelverarbeitung

Jobs laufen nacheinander und unabhängig. Kein Job ersetzt bestehende Ausgaben; jeder meldet sein eigenes Ergebnis.

### Kommandozeile

```sh
p16archiv batch-verify releases/*.p16archiv
p16archiv batch-pack games/* -o dist/ --target-format p16archiv -m auto
p16archiv batch-convert dist/*.p16archiv -o zips/ --target-format zip
p16archiv batch-extract dist/*.p16archiv -o unpacked/
p16archiv batch-recompress old/*.p16archiv -o new/ -m lzma
p16archiv batch-sign dist/*.p16archiv -o dist/ --private-key keys/publisher.key
```

| Befehl | Ausgabe je Eingabe |
| --- | --- |
| `batch-pack` | `DIR/<input name>.<format>` (Ordner wie bei `pack`) |
| `batch-extract` | neuer Ordner `DIR/<archive name without suffix>` |
| `batch-convert` | `DIR/<archive name>.<format>` |
| `batch-recompress` | `DIR/<same name>`, gleiches Format |
| `batch-sign` | `DIR/<file name>.p16sig` |

- Vor dem Start werden sämtliche Jobs geprüft: Ausgaben dürfen sich weder mit Eingaben noch miteinander überschneiden, Pfade werden ohne Beachtung der Groß-/Kleinschreibung verglichen.
- Der Ausgabeordner muss existieren.
- `--stop-on-error` überspringt verbleibende Jobs nach dem ersten Fehler; andernfalls laufen alle.
- Strg+C bricht ab: fertige Ausgaben bleiben erhalten, laufender Job stoppt am nächsten Prüfpunkt, restliche Jobs werden übersprungen. Externe Formate und Kryptojobs können vorher noch fertig werden.
- Exitcode 0 bei Gesamterfolg, 2 bei einem Fehler, 130 bei Abbruch.
- Ein fehlgeschlagener `batch-extract` kann bereits fertige Dateien hinterlassen. Der Zielordner wird nur entfernt, wenn er leer ist. Kein Rollback.

### Pläne (`.p16batch`)

Wiederverwendbare, vorab geprüfte Jobliste. Erstellen in **Batch & Settings → Save plan** oder per [Python-API](DE-Python-API):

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

| Feld | Werte |
| --- | --- |
| `action` | `verify`, `pack`, `extract`, `convert`, `recompress`, `sign` |
| `source`, `output` | Absolute Pfade. `verify` ohne Ausgabe, `sign` schreibt `.p16sig`, `recompress` behält das Format. |
| `method` | `auto`, `store`, `zlib`, `lzma`, `bzip2` |
| `exclude_cache` | `true` oder `false` (bei `pack`) |

Pläne enthalten keine Passwörter, Schlüsselpfade oder Befehle; Laden startet nichts. Grenze: 1.000 Jobs und 2 MiB. Ein Signaturplan benötigt `--private-key`; Passwortabfrage zur Laufzeit.

## Build-Profile (`.p16profile`)

Wiederkehrende Build-Einstellungen der Desktop-App (**Studio Tools**):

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

Profile enthalten keine Quellenlisten, Ausgabepfade, Passwörter oder Design-Assets; Laden führt keinen Cart aus. Unbekannte Felder werden abgelehnt.

## Einstellungen (`settings.json`)

Lokale Einstellungen in `~/.p16archiv/settings.json` (nur Besitzer, atomar geschrieben):

| Schlüssel | Bedeutung |
| --- | --- |
| `archive_compression`, `sfx_compression` | Standardkompression |
| `exclude_cache` | Standard-Cache-Regel |
| `batch_stop_on_error` | Standard für die Jobliste |
| `remember_recent`, `recent` | Bis zu 20 zuletzt geöffnete Archive |
| `remember_history`, `history` | Bis zu 100 Batch-Ergebnisse (Zeit, Aktion, Quelle, Ausgabe, Status; keine Passwörter, Schlüssel oder Fehlertexte) |

- Dateien anderer Releases mit gleicher Schemaversion sind ladbar: fehlende Werte erhalten Standards, unbekannte bleiben erhalten.
- Unlesbare Dateien bleiben unangetastet; Speichern wird bis zur ausdrücklichen Wahl von **Reset** verweigert.
- Gleichzeitiges Schreiben durch zwei App-Fenster wird nicht unterstützt.
- CLI-Jobs werden nicht in die Historie aufgenommen.
