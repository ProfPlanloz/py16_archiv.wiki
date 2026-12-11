# Sicherheit und Grenzen

[English](Safety-and-Limits) · **Deutsch** · [Startseite](DE-Home)

## Schutz vor unbeabsichtigtem Überschreiben

| Situation | Verhalten |
| --- | --- |
| Ausgabe existiert | Abgelehnt außer bei `--force` (CLI) oder Bestätigung (Desktop) |
| Ein- und Ausgabe sind dieselbe Datei | Normalerweise abgelehnt (auch Links/Aliasse); Archivbearbeitung darf unveränderte Quelle mit `--force` bzw. Bestätigung ersetzen |
| Identische Zieldatei bei Extraktion | Wiederverwendet |
| Abweichende Zieldatei bei Extraktion | Vor dem Schreiben bei der Vorprüfung abgelehnt |
| Bearbeitetes Archiv über Quelle speichern | Bestätigung nötig; bei zwischenzeitlich geänderter Quelle abgelehnt |
| Batch-Jobs | Ersetzen keine Ausgaben, Überschneidungen werden vorab abgelehnt |
| SFX-Carts | Vervollständigen durch ältere Carts abgeschnittene Dateien; andere Änderungen bleiben unangetastet |

## Atomare Veröffentlichung

Ausgaben werden zunächst in eine versteckte temporäre Datei im Zielordner geschrieben, geleert (Flush) und synchronisiert. Die fertige Datei erhält dann ihren endgültigen Namen. Beim Platzhalter-Fallback kann ein harter Absturz oder Stromausfall eine leere Zieldatei hinterlassen.

Wenn eine bestehende Datei nicht ersetzt werden soll, werden diese Verfahren der Reihe nach versucht:

1. **Atomare Umbenennung ohne Ersetzen:** Linux `renameat2(RENAME_NOREPLACE)`, macOS `renamex_np(RENAME_EXCL)`, Windows `os.rename`.
2. **Hardlink**, falls Schritt 1 nicht unterstützt wird.
3. **Exklusiver Platzhalter:** Name mit `O_EXCL` reservieren, danach durch temporäre Datei ersetzen; für Dateisysteme ohne die ersten beiden Verfahren (manche FAT/exFAT/NTFS-Treiber).

Schritte 1 und 2 bieten No-Replace-Semantik. Schritt 3 reserviert einen unbenutzten Namen und ersetzt den eigenen leeren Platzhalter; wenn ein anderer Prozess das Ziel in der Zwischenzeit ändert, ist das keine gleichwertige atomare No-Replace-Operation. Gleichzeitige oder nicht vertrauenswürdige Schreiber im Zielordner vermeiden. Seit 3.3.2 funktioniert der Fallback auf FAT/exFAT-USB-Sticks und SD-Karten; zuvor waren Hardlinks nötig. Neue Verzeichniseinträge werden unter POSIX nach Möglichkeit synchronisiert.

### Temporäre Dateien

| Name | Ort | Verwendung |
| --- | --- | --- |
| `.p16archiv-*.tmp` | neben Ausgabe | Schreibvorgänge |
| `.p16pack-*/` | neben Ausgabe | AUTO-Kandidaten |
| `.p16archiv-stage-*/` | Ziel oder nächster vorhandener Elternordner | verifizierte Dateien vor Veröffentlichung |
| `.<name>.p16part` | Cart-Installationsordner | SFX-Carts |

Bei Erfolg, Fehler oder Abbruch werden sie entfernt; nach hartem Absturz oder Stromausfall können Reste bleiben. Erst nach Ende aller Jobs entfernen. Staging erfolgt nicht im oft RAM-basierten System-Tempordner.

## Berechtigungen

Unter POSIX:

- Archive, Carts, Berichte und extrahierte Dateien: 0666 abzüglich umask (typisch 0644).
- **Private Schlüssel, Vertrauensspeicher, `settings.json`, entschlüsselte Dateien:** nur Besitzer (0600).

Vor 3.4.1 erhielten die meisten Ausgaben 0600.

## Pfade und Links

- Strenge [Pfadregeln](DE-Archive-Format#pfadregeln) für Windows, macOS und Linux; absolute Pfade, `..` und Gerätenamen sind verboten.
- Extraktion verweigert symbolische Links als Ziel sowie Symlinks/Junctions auf dem Zielpfad.
- Normale Archiv-Workflows verweigern symbolische Ein- und Ausgaben. Pfadprüfungen garantieren keinen Schutz vor gleichzeitigen feindlichen Dateisystemänderungen; kontrolliere Quell- und Zielverzeichnis.

## Keine Codeausführung bei Archivverarbeitung

Packen, Prüfen, Vorschau und Starter-Erkennung lesen Daten; Python-Starter werden analysiert, nicht importiert. Explorer zeigt Text und Hexdaten. Spielcode läuft beim Start auf der Konsole bzw. im Webplayer.

<a name="resource-limits"></a>
## Ressourcengrenzen

| Grenze | Wert |
| --- | --- |
| Dekodierte V2-Datei | 256 MiB |
| Dekodiertes V2-Archiv | 512 MiB |
| Native Archiveinträge | 100.000 |
| Metadatenzeile (Streaming-Parser) | 1 MiB |
| ZIP/TAR-Container im RAM | 640 MiB |
| SFX-Payload | 512 MiB |
| P16A-Klartext | 128 MiB |
| `.p16canvas` | 512 KiB |
| Batch-Plan | 1.000 Jobs, 2 MiB |
| Einstellungen, Profile, Vertrauensspeicher | je 1 MiB |
| Vertrauenswürdige Schlüssel | 1.000 |
| Schlüssel- und Signaturdateien | 64 KiB |

- Native Dekompression ist durch die deklarierte Größe begrenzt; externe Formate haben eigene Limits. Das garantiert keinen niedrigen Spitzenverbrauch an RAM oder CPU.
- KDF-Parameter verschlüsselter Dateien sind begrenzt (siehe [Verschlüsselung](DE-Encryption#schlüsselableitung)).
- Native Prüfung, Extraktion und Packen nutzen begrenzten Speicher: etwa 0,3 MiB Python-Allokationen für STORE. AUTO hält zusätzlich den LZMA-Encoder (ca. 94 MiB bei Preset 6). Diese Zahlen sind keine Obergrenze des gesamten Prozessspeichers.

## Bekannte Einschränkungen

- Hashes erkennen Beschädigungen, keine Authentizität. [Signaturen](DE-Signatures-and-Trust) authentifizieren exakte Dateibytes gegen unabhängig bestätigte Schlüssel.
- P16A ist One-shot (128 MiB), kein Streaming.
- ZIP/TAR, Explorer und In-Memory-APIs halten ganze Archive im Speicher.
- Extraktion veröffentlicht Datei für Datei; bereits veröffentlichte Dateien werden bei späterem Fehler nicht zurückgerollt.
- Gleichzeitige Schreiber für Einstellungen oder Vertrauensspeicher sind nicht unterstützt.
- Windows-/macOS-Rename-Primitiven, echte FAT/exFAT-Hardware und die echte py-16-Konsole sind nicht von den automatisierten Tests abgedeckt. FAT-Verhalten wird per FUSE emuliert (siehe [Entwicklung](DE-Development#fat-testvolume)).
