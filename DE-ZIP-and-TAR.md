# ZIP und TAR

[English](ZIP-and-TAR) · **Deutsch** · [Startseite](DE-Home)

py16_archiv liest und schreibt ZIP und TAR (unkomprimiert, gzip, bzip2, XZ) zum Austausch mit anderen Werkzeugen. [Archive Explorer](DE-Desktop-App#archive-explorer), `list`, `info`, `verify`, `extract`, `convert`, Bearbeitungsbefehle und `sfx --from-archive` akzeptieren diese Formate.

| Format | Endungen |
| --- | --- |
| ZIP | `.zip` |
| TAR | `.tar` |
| TAR + gzip | `.tar.gz`, `.tgz` |
| TAR + bzip2 | `.tar.bz2`, `.tbz2` |
| TAR + XZ | `.tar.xz`, `.txz` |

## Erhaltene Daten

Nur **reguläre Dateien: Pfade und Bytes**. Verloren gehen leere Ordner, Zeitstempel und Rechte, Besitzer, Links und Geräte sowie P16-Metadaten (Autor, Notiz, Links, Datum). Beim Schreiben von ZIP/TAR gibt die CLI einen Hinweis aus, die Desktop-App fragt nach Bestätigung.

## Lesen

- [Pfadregeln](DE-Archive-Format#pfadregeln) gelten; führendes `./` erlaubt, absolute Pfade und `..` nicht.
- Keine Duplikate, Konflikte der Groß-/Kleinschreibung oder Datei-/Ordnerkollisionen.
- Nur reguläre Dateien und Ordner; symbolische Links, Hardlinks, Geräte, Sparse-TAR-Einträge und verschlüsselte ZIP-Einträge werden abgelehnt.
- ZIP: CRC-32-Prüfung, begrenzte Größen; Methoden STORE, DEFLATE, BZIP2, LZMA.
- TAR: Header, Endblöcke und komprimierter Stream werden geprüft. Ein einzelner vollständiger gzip-/XZ-Stream ist erforderlich; Null-Padding nur gemäß Format.

SHA-256-Werte werden beim Lesen berechnet. Anders als beim nativen Archiv gibt es keine gespeicherten SHA-256-Referenzen zum Vergleich. Daraus folgt kein Nachweis der ursprünglichen Daten.

## Schreiben

- ZIP: `auto` und `zlib` nutzen DEFLATE; `store`, `lzma` und `bzip2` entsprechen den gleichnamigen ZIP-Methoden. Dateimodus 0644.
- TAR: PAX-Format, Kompression nach Endung, Modus 0644.
- Jeder Export wird vor Veröffentlichung zurückgelesen und mit den Quell-Hashes verglichen.

## Grenzen

ZIP/TAR werden im Arbeitsspeicher verarbeitet. Container maximal 640 MiB, dekodierte Daten 512 MiB, je Datei 256 MiB, maximal 100.000 Einträge. Der Spitzen-RAM-Verbrauch kann höher als die Containergröße sein. Nicht unterstützt: verschlüsselte ZIP, 7z, RAR. `.p16enc` und `.p16Xarc7d` zuerst entschlüsseln.
