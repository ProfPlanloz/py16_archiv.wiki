# Häufig gestellte Fragen (FAQ)

[English](FAQ) · **Deutsch** · [Startseite](DE-Home)

## Welche Kompression soll ich wählen?

`auto` für typische Spieleprojekte: Codecs werden je Datei verglichen, mit schneller Vorprüfung großer, offenbar nicht komprimierbarer Dateien. `store` für sehr große native Archive oder wenn Kompressionsverzicht wichtiger als Archivgröße ist. Siehe [Archivformat](DE-Archive-Format#auto).

## Ist ein geprüftes Archiv sicher ausführbar?

Nicht unbedingt. Verifikation prüft Struktur, Pfade und Datenintegrität, nicht den Spielcode. Ed25519-Signaturen bestätigen Dateibytes gegen einen vertrauenswürdigen Schlüssel, nicht die Sicherheit des Programms. Carts nur aus vertrauenswürdigen Quellen ausführen. Siehe [Signaturen und Vertrauen](DE-Signatures-and-Trust).

## Installiert ein neues SFX-Design das Spiel erneut?

Nein. Die Installationsidentität hängt von Inhalt und Starter ab, nicht vom Design. Änderungen an Inhalt/Starter können einen neuen Ordner ergeben. Spielstände und Einstellungen vor Entfernen alter Installationen sichern. Siehe [SFX-Carts](DE-SFX-Carts#installationsordner-und-identität).

## Kann ich mehr als 128 MiB verschlüsseln?

Nicht in einer einzelnen P16A-v1-Datei. Daten vorher komprimieren, wenn das Ergebnis unter das Limit fällt, oder in getrennt verschlüsselte Dateien aufteilen. P16A ist kein Streaming-Format. Siehe [Verschlüsselung](DE-Encryption).

## Warum gehen bei ZIP/TAR Metadaten verloren?

py16_archiv erhält Bytes und Pfade regulärer Dateien, aber keine Zeitstempel, Berechtigungen, leeren Ordner oder nativen P16-Metadaten. Bei Bedarf Originalarchiv behalten. Siehe [ZIP und TAR](DE-ZIP-and-TAR).

## Kann ich eine beschädigte verschlüsselte Datei retten?

Recovery unterstützt native, unverschlüsselte Archive und rettet nur vollständige Dateien mit passenden Hashes. Eine beschädigte authentifiziert verschlüsselte Datei lässt sich ohne Wiederherstellung gültiger Bytes aus einer Sicherung nicht erfolgreich entschlüsseln. Siehe [Wiederherstellung](DE-Recovery).

## Wo liegen lokale Einstellungen und vertrauenswürdige Schlüssel?

`~/.p16archiv/settings.json` und `~/.p16archiv/trusted_keys.json`. Bei Bedarf Sicherungen erstellen; private Schlüssel und Passwörter niemals in öffentlichen Repositories speichern.

## Wo melde ich einen Fehler?

Im [Issue-Tracker](https://github.com/ProfPlanloz/py16_archiv/issues). py16_archiv-Version, Python-Version, Betriebssystem, genauen Befehl bzw. GUI-Schritte und Fehlermeldung angeben. Keine privaten Schlüssel, Passwörter, privaten Spieldaten oder sensiblen Pfade anhängen.
