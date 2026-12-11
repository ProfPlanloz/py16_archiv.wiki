# py16_archiv

[English](Home) · **Deutsch** · [Startseite](DE-Home)

**Archivierungswerkzeuge und selbstextrahierende Cartridges für die Fantasy-Konsole py-16.**

py16_archiv verpackt Spieleordner in geprüfte Archive, konvertiert ZIP/TAR und erstellt selbstextrahierende Carts, die ein Spiel auf der Konsole oder im Webplayer installieren und starten. Außerdem unterstützt es Verschlüsselung und Signaturen. Desktop-App und Kommandozeile nutzen dieselbe Programmlogik.

Dieses Wiki beschreibt **Version 3.4.1**. [Quellcode auf GitHub](https://github.com/ProfPlanloz/py16_archiv)

**Namenshinweis:** Das Projekt heißt **py16_archiv**. In Version 3.4.1 heißen der installierte Befehl und das Python-Paket weiterhin `p16archiv`; native Archive behalten die Endung `.p16archiv`.

## Einstieg

| Ziel | Anleitung |
| --- | --- |
| py16_archiv installieren | [Installation](DE-Installation) |
| Erstes Spiel packen und Cart erstellen | [Erste Schritte](DE-Getting-Started) |
| Desktop-App nutzen | [Desktop-App](DE-Desktop-App) |
| Befehle und Optionen nachschlagen | [Kommandozeilenreferenz](DE-Command-Line-Reference) |
| Installation und Start von Carts verstehen | [SFX-Carts](DE-SFX-Carts) |
| Fehler beheben | [Fehlerbehebung](DE-Troubleshooting) |

## Referenz

- [FAQ](DE-FAQ): kurze Antworten auf häufige Fragen
- [Archivformat](DE-Archive-Format): natives Textformat `.p16archiv` (Version 1 und 2), Hashes, Kompression, Pfadregeln
- [Verschlüsselung](DE-Encryption): authentifiziertes P16A-Format und älteres Hypercube7D-Format
- [Signaturen und Vertrauen](DE-Signatures-and-Trust): Ed25519-Signaturen und lokaler Schlüsselspeicher
- [Stapelverarbeitung, Profile und Einstellungen](DE-Batch-Jobs-Profiles-and-Settings): `.p16batch`, `.p16profile`, `settings.json`
- [Wiederherstellung](DE-Recovery): intakte Dateien aus beschädigten Archiven retten
- [ZIP und TAR](DE-ZIP-and-TAR): unterstützte Daten und Grenzen der Konvertierung
- [Sicherheit und Grenzen](DE-Safety-and-Limits): Veröffentlichung, temporäre Dateien, Rechte, Größenlimits
- [Python-API](DE-Python-API): Einbindung in eigene Skripte
- [Entwicklung](DE-Development): Tests, FAT-Testvolume, Formatierung, CI, Releases

## Grundprinzipien

- **Prüfen vor dem Vertrauen.** Native Archive werden auf Struktur, Pfade, Datei-Hashes und globalen Datenhash geprüft, bevor Dateien veröffentlicht werden. ZIP/TAR nutzen formatspezifische Prüfungen. Native Hashes erfassen Dateidaten, nicht alle Metadaten oder Pfade; sie sind keine Signaturen.
- **Nicht versehentlich überschreiben.** Bestehende Ausgaben werden nur mit `--force` in der CLI oder ausdrücklicher Bestätigung in der Desktop-App ersetzt. Die Extraktion verweigert vorhandene abweichende Dateien. Fertige Dateien werden aus temporären Dateien veröffentlicht. Beim Platzhalter-Fallback kann ein harter Absturz eine leere Zieldatei hinterlassen. Die Extraktion ist keine Alles-oder-nichts-Transaktion (siehe [Sicherheit](DE-Safety-and-Limits)).
- **Keine Ausführung bei der Archivverarbeitung.** Packen, Prüfen und Starter-Erkennung lesen und analysieren Dateien.
- **Begrenzte Ressourcen.** Dekompression ist begrenzt; native Archive werden gestreamt, alle Formate haben explizite Grenzen.

## Dateitypen

| Endung | Bedeutung |
| --- | --- |
| `.p16archiv` | Natives Archiv (Text, Base64-Nutzdaten) |
| `.py` (aus `sfx`) | Selbstextrahierender Cart als Python-Quelltext |
| `.p16enc` | Authentifiziert verschlüsselte Datei (AES-256-GCM oder ChaCha20-Poly1305) |
| `.p16Xarc7d` | Älteres Hypercube7D-Archiv |
| `.p16sig` | Separate Ed25519-Signatur (JSON) |
| `.p16batch` | Stapelverarbeitungsplan (JSON) |
| `.p16profile` | Build-Profil (JSON) |
| `.p16canvas` | 256×224-Hintergrundbild aus dem py-16-Animator |
