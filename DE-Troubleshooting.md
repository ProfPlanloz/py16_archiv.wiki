# Fehlerbehebung

[English](Troubleshooting) · **Deutsch** · [Startseite](DE-Home)

Fehlermeldungen erscheinen als `Error: …` auf stderr (CLI), als Dialog in der Desktop-App oder als `EXTRACT ERROR: …` / `START ERROR: …` im Cart. Die Meldungen bleiben hier im englischen Original, damit man sie direkt suchen kann.

## Dateien und Ausgaben

| Meldung | Ursache und Lösung |
| --- | --- |
| `Output already exists: … (use --force to replace it)` | Ausgabe existiert. Anderen Namen wählen oder mit `--force` ersetzen. |
| `Different file already exists: …` | Extraktion würde abweichende Datei überschreiben. In leeren Ordner extrahieren oder Datei nach Sicherung entfernen. |
| `Input and output must be different files` | Quelle und Ziel sind dieselbe Datei, eventuell über Link. |
| `Use --force to replace the source archive` | Archiv in-place bearbeitet. `--force` ergänzen oder neue Datei wählen. |
| `Source archive changed on disk; use Save As to a new file` | Archiv wurde während des Öffnens verändert. Unter neuem Namen speichern. |
| `Source changed during packing: …` | Quelle während Packens verändert. Schreibendes Programm schließen und erneut packen. |
| `Destination is a symbolic link` / `Symbolic link or junction blocked: …` | Links im Zielpfad sind verboten. Echten Ordner verwenden. |
| `No files selected (empty directories are not stored)` | Keine regulären Dateien in Eingabe. |
| `Not a regular source file: …` / `Symbolic link input: …` | Links, Geräte und Spezialdateien werden nicht gepackt. |

## Pfade

| Meldung | Ursache und Lösung |
| --- | --- |
| `Unsafe archive member: '…'` | Verstoß gegen [Pfadregeln](DE-Archive-Format#pfadregeln): `..`, absoluter Pfad, `\ : < > " \| ? *`, Leerzeichen/Punkt am Ende oder Gerätename (`CON`, `aux.txt`). Datei umbenennen. |
| `Conflicting path capitalization: …` | `Data/x` und `data/y` im selben Archiv. Einheitliche Schreibweise verwenden. |
| `Duplicate archive member: …` | Zwei Eingaben ergeben denselben Archivpfad (auch bei bloß unterschiedlicher Groß-/Kleinschreibung). |
| `File/directory collision: …` | Pfad ist gleichzeitig Datei und Ordner (`a`, `a/b`). |

## Beschädigte oder nicht unterstützte Archive

| Meldung | Bedeutung |
| --- | --- |
| `File hash mismatch: …`, `Global data hash mismatch` | Inhalt verändert/beschädigt. [Recovery](DE-Recovery) versuchen. |
| `Missing archive end marker`, `Invalid file block i/N`, `Incomplete payload` | Abgeschnitten oder fehlerhaft, z. B. unvollständiger Download. [Recovery](DE-Recovery) versuchen. |
| `Invalid or incomplete archive header` | Keine `.p16archiv`-Datei oder beschädigter Anfang. |
| `Uncompressed size limit exceeded` | [Limit](DE-Safety-and-Limits#ressourcengrenzen) komprimierter Archive überschritten. Für große Daten STORE (`-m store`) nutzen. |
| `Compressed archive exceeds 512 MiB of original data` | Daten aufteilen oder STORE verwenden. |
| `Unsupported archive extension; use P16, ZIP or TAR (decrypt encrypted archives first)` | 7z/RAR nicht unterstützt; `.p16Xarc7d` und `.p16enc` zuerst entschlüsseln. |
| `Encrypted ZIP members are not supported` | ZIP ohne Passwort neu erstellen. |
| `Non-regular ZIP member` / `Non-regular TAR member` | Archiv enthält Links oder Spezialdateien. |

## Verschlüsselung und Signaturen

| Meldung | Ursache und Lösung |
| --- | --- |
| `Authentication failed: wrong password or modified encrypted file` | Passwort falsch oder Datei verändert; kein Klartext geschrieben. |
| `Install the optional security extra: pip install .[security]` | `cryptography` fehlt (AES/ChaCha). |
| `This file was encrypted with Argon2id, but 'argon2-cffi' is not installed…` | `pip install argon2-cffi`. |
| `The Hypercube7D crypto modules could not be loaded…` | Backend fehlt. `hypercube7d` installieren oder `P16ARCHIV_HYPERCUBE7D_DIR` als absoluten Ordner setzen. |
| `P16ARCHIV_HYPERCUBE7D_DIR must be an absolute path` | Vollständigen statt relativen Pfad verwenden. |
| `Authenticated encryption supports at most 128 MiB of plaintext` | Daten auf getrennt verschlüsselte Dateien aufteilen oder vorher komprimieren, falls das Ergebnis dadurch unter 128 MiB liegt. |
| `Empty password` / `Passwords do not match` | Passwort erneut eingeben. |
| `Signed file hash mismatch` | Datei unterscheidet sich von signierter Version (auch nach Rekompres­sion/Konvertierung). |
| `Invalid signature or wrong public key` | Falscher Schlüssel oder veränderte Signatur. |
| `Fingerprint does not match the independently confirmed key` | Schlüssel entspricht nicht angekündigtem Herausgeberschlüssel. Nicht vertrauen. |
| `Trust store changed; reload before editing` | Speicher wurde durch anderes Programm geändert. Befehl erneut ausführen. |

<a name="carts"></a>
## Carts

> **Wichtig:** Vor Neuinstallation oder Entfernen eines alten Installationsordners Spielstände, Einstellungen und geänderte Dateien sichern. Wenn möglich den Ordner zunächst umbenennen statt löschen.

| Anzeige / Meldung | Ursache und Lösung |
| --- | --- |
| `EXTRACT ERROR: Archive integrity check failed` / `Archive size mismatch` / `Invalid compressed archive stream` | Cart beschädigt (unvollständige Kopie, Textmodus-Übertragung). Erneut binär kopieren. |
| `EXTRACT ERROR: Different file exists: …` | Datei im Installationsordner wurde geändert, z. B. durch das Spiel. Cart überschreibt sie nicht. Daten sichern, `extracted_p16_…` umbenennen und neu installieren. |
| `START ERROR: Installed file changed: …` | Gleiche Ursache beim Start erkannt. |
| `START ERROR: Missing game update/draw callbacks` | Starter erreichte `py16.run(...)` nicht, z. B. wegen Bedingung. |
| Fehler innerhalb des Spiels | Tracebacks zeigen Originalzeilennummern (Carts ab 3.3.2). |
| Spiel wurde in neuem Ordner installiert | Inhalte oder Starter geändert; neuer Ordner ist erwartet. Spielstände/Einstellungen sichern oder migrieren, bevor alte Ordner entfernt werden. |
| Cart von vor 3.3.2 scheitert nach Verschieben | Mit aktueller Version neu bauen oder Ordner zurückverschieben. |

Fehler beim Cart-Build:

| Meldung | Lösung |
| --- | --- |
| `…: expected exactly one conventional py16.run() call` | Genau ein `py16.run(update, draw[, init])` auf oberster Ebene oder direkt im `if __name__ == "__main__":`. Siehe [Starter-Regeln](DE-SFX-Carts#regeln-für-python-starter). |
| `…: py16.run() must be a top-level statement or in a __main__ guard` | Aufruf aus Funktion herausziehen. |
| `…: unsupported or duplicate py16.run() keyword: …` | Nur `update`, `draw`, `init` erlaubt. |
| `Project module conflicts with engine/standard library: …` | Modul umbenennen, z. B. `random.py` → `rng.py`. |
| `Start file must be .py, .p16 or .pdf` / `Start file is not in the archive: …` | `--autorun` prüfen (exakter Archivpfad mit `/`). |
| `Expected exactly one start candidate, found N; use detect and --autorun` | `p16archiv detect …` ausführen und Datei mit `--autorun` wählen. |
| `Title must contain 1–60 printable ASCII characters` | Titel kürzen oder Sonderzeichen entfernen. |
| `Canvas needs exactly 224 rows; found …` | Kein vollständiges 256×224-`.p16canvas`-Bild. |

## Desktop-App

| Symptom | Lösung |
| --- | --- |
| `No module named 'tkinter'` | Tkinter installieren, siehe [Installation](DE-Installation#tkinter); CLI funktioniert ohne. |
| Drag & Drop funktioniert nicht | `pip install ".[dnd]"`. |
| Fenster lässt sich nicht schließen | Vorgang läuft noch. Abschließen lassen oder im Tab abbrechen. |
| `Settings could not be loaded; reset explicitly before saving` | `settings.json` unlesbar, wurde nicht verändert; nach Sicherung **Reset** in Batch & Settings wählen. |
