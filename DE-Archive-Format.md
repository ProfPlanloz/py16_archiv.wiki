# Archivformat

[English](Archive-Format) · **Deutsch** · [Startseite](DE-Home)

`.p16archiv` ist ein UTF-8-Textformat, gut lesbar, vergleichbar und transportierbar, mit strengem Parser.

- **Version 1:** nur STORE, seit den frühesten Releases unverändert
- **Version 2:** Kompression je Archivdatei (seit 2.2.0)

Leser ab 2.2.0 unterstützen beide Versionen; ältere Leser können V2 nicht lesen.

## Version 1 (STORE)

```text
###### head ######
author = "Ada"
creation date = "2026-12-11"
links = ["https://example.com"]
directory numbers = 2
data hash = "feb8229addb3a1fce8f245f52250b4503b34dc90bb97eb70b8b1aa7ae1b7d6a1"
note = "Demo"
###### 1/2 ######
id = 1
hash = "98ea6e4f216f2fb4b69fff9b3a44842c38686ca685f3f55dc48c5d3fb1107be4"
directory = ""
name = "readme.txt"
contents = "aGkK"
>>>>>>END FILE<<<<<<
###### 2/2 ######
id = 2
hash = "36d6c653feb96ec9a161c92cea473be989d8c4126561618a544306faff263a7b"
directory = "game/"
name = "main.py"
contents = "aW1wb3J0IHB5MTYK"
>>>>>>END FILE<<<<<<
>>>>>>END DATA<<<<<<
```

## Version 2 (komprimiert)

Die erste Zeile lautet `# P16ARCHIV v2`. Drei Felder ersetzen `contents`:

```text
# P16ARCHIV v2
###### head ######
…
###### 1/2 ######
id = 1
hash = "98ea6e4f216f2fb4b69fff9b3a44842c38686ca685f3f55dc48c5d3fb1107be4"
directory = ""
name = "readme.txt"
compression = "zlib"
size = 3
payload = "eJzLyOQCAAIXANw="
>>>>>>END FILE<<<<<<
…
```

Der neue Feldname `payload` verhindert, dass alte Leser komprimierte Bytes als Originaldaten interpretieren.

## Felder

### Header

| Feld | Format | Bedeutung |
| --- | --- | --- |
| `author` | JSON-String | Freitext |
| `creation date` | JSON-String | ISO-Erstellungsdatum (bleibt bei Bearbeitung erhalten) |
| `links` | JSON-Array aus Strings | URLs oder Referenzen |
| `directory numbers` | Ganzzahl ≥ 1 | Anzahl N der Einträge |
| `data hash` | 64 Hexadezimalstellen | SHA-256 der in Eintragsreihenfolge verketteten Originalbytes |
| `note` | JSON-String | Freitext |

### Dateiblock `###### i/N ######`

| Feld | Bedeutung |
| --- | --- |
| `id` | Muss `i` entsprechen; Nummerierung 1…N in Reihenfolge |
| `hash` | SHA-256 (hex) der **Originalbytes** |
| `directory` | Ordneranteil mit abschließendem `/` oder `""` |
| `name` | Dateiname ohne `/` |
| `contents` (V1) | Base64 der Originalbytes |
| `compression` (V2) | `store`, `zlib`, `lzma` (XZ-Container), `bzip2` |
| `size` (V2) | Originalgröße in Bytes |
| `payload` (V2) | Base64 der komprimierten Bytes |

Das Ende lautet `>>>>>>END DATA<<<<<<`, optional gefolgt von Zeilenumbrüchen. Weitere Daten sind ein Fehler. CRLF wird beim Lesen akzeptiert.

<a name="path-rules"></a>
## Pfadregeln

Prüfung beim Packen, Lesen und Extrahieren:

- Relative POSIX-Pfade: keine leeren Teile, `.` oder `..`, kein führendes `/`, keine Laufwerksbuchstaben.
- Keine Zeichen `\ : < > " | ? *` oder Steuerzeichen.
- Kein Pfadteil endet mit Leerzeichen oder Punkt.
- Keine Windows-Gerätenamen mit oder ohne Endung: `CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9` (auch ¹ ² ³).
- Keine Pfade, die sich nur in Groß-/Kleinschreibung unterscheiden. Ordnernamen müssen einheitlich geschrieben sein (`Data/a` und `data/b` kollidieren).
- Ein Pfad darf nicht gleichzeitig Datei und Ordner sein (`a` und `a/b`).

Die Dateiliste der Desktop-App und `build_archive` können Namenskollisionen per Suffix (`name_2.ext`, `name_3.ext` …) auflösen. CLI und Archivbearbeitung melden Kollisionen als Fehler.

## Verifikation

- Header, Blöcke und Endmarkierungen müssen korrekt sein, Einträge in Reihenfolge.
- Alle Pfade erfüllen die Regeln.
- Base64 ist gültig; komprimierte Streams sind vollständig, ohne Restdaten und dekodieren exakt `size` Bytes.
- Datei-Hashes und `data hash` stimmen überein.

Die native Dekompression ist auf die deklarierte Größe plus ein Byte zur Überlauferkennung begrenzt. Native Archive werden mit begrenztem Speicher geprüft und extrahiert; Dateien werden erst nach Prüfung des gesamten Archivs am Ziel veröffentlicht.

## AUTO

`auto` wählt je Datei die kleinste Variante aus STORE, zlib (Stufe 6), bzip2 (Stufe 9), LZMA (Preset 6); bei Gleichstand gewinnt STORE.

Für Dateien ab **1 MiB** überspringt die Vorprüfung die Codecs, wenn:

1. Vier verteilte 64-KiB-Stichproben mit zlib Stufe 1 jeweils um weniger als 0,5 % schrumpfen.
2. Keiner von 16 verteilten Ankern (je 64 Bytes) erneut in der Datei vorkommt.

Der zweite Test erkennt weit auseinanderliegende Wiederholungen, etwa doppelt enthaltene komprimierte Assets in einer ZIP-Datei, die LZMA mit seinem 8-MiB-Wörterbuch halbieren könnte. Nicht erkannte Wiederholungen können etwas Kompression kosten. Unter 1 MiB werden immer alle Codecs ausprobiert. Streaming-Pack und In-Memory-Speicherung (Explorer, `build_archive`) nutzen dieselbe Entscheidung. AUTO erzeugt V2, auch wenn alles STORE ist.

## Grenzen

| Grenze | Wert |
| --- | --- |
| Dekodierte V2-Einzeldatei | 256 MiB |
| Dekodiertes V2-Archiv | 512 MiB |
| Native Einträge (Streaming-Parser) | 100.000 |
| Metadatenzeile (Streaming-Parser) | 1 MiB |

STORE-Archive (V1) haben beim Streaming kein Limit für die dekodierte Datenmenge.

## Hashes sind keine Signaturen

SHA-256 erkennt Beschädigungen der Dateidaten. Der globale Datenhash erfasst verkettete Originalbytes, keine kanonische Darstellung von Pfaden, Metadaten oder Dateigrenzen. Wer das Archiv ändert, kann die Hashes neu berechnen. Zur Authentifizierung der exakten Archivbytes gegen einen vertrauenswürdigen Herausgeberschlüssel dienen [Signaturen](DE-Signatures-and-Trust).
