# SFX-Carts

[English](SFX-Carts) · **Deutsch** · [Startseite](DE-Home)

Ein SFX-Cart ist eine einzelne Python-Quelldatei für py-16 und den Webplayer. Er enthält Spieldateien, prüft sie, installiert sie neben sich und startet das Spiel. Erstellen mit `p16archiv sfx` oder **Save as SFX-Cart** in der [Desktop-App](DE-Desktop-App).

## Anzeige für Spieler

| Bildschirm | Zustand |
| --- | --- |
| `PRESS Z OR (A) TO EXTRACT...` | Warten |
| `EXTRACTING... 37%` | Prüfen und Extrahieren über mehrere Frames |
| `DONE! PRESS Z TO START` | Installiert; erneut drücken zum Start |
| `DONE! 12 FILES EXTRACTED.` | Installiert (nur Extraktion) |
| `STARTING GAME...` | Spiel gestartet |
| `EXTRACT ERROR: …` / `START ERROR: …` | Fehler; siehe [Fehlerbehebung](DE-Troubleshooting#carts) |

Nach erfolgreicher Installation erscheint auch der Zielordner.

<a name="installation-folder-and-identity"></a>
## Installationsordner und Identität

Dateien landen in `extracted_p16_<name>_<id>/` neben dem Cart:

- `<name>`: Startdateiname ohne Endung (Buchstaben, Ziffern, `_`, `-`, maximal 40 Zeichen), oder `archive` bei reiner Extraktion.
- `<id>`: 16 Hexadezimalstellen, abgeleitet aus Archivinhalt und Startdatei.

Identische Inhalte und Startdatei ergeben denselben Ordner. Neues Design (Titel, Farben, Hintergrund, Manual) oder das Payload-Format ab 3.4.0 ändern ihn nicht; Identität seit 2.0.1 stabil. Geänderte Inhalte führen zu einem neuen Ordner; alte Ordner werden nicht automatisch gelöscht. Sichere Spielstände vor dem Entfernen alter Ordner.

Erneuter Start nutzt identische Dateien wieder. Cart und Installationsordner können **gemeinsam** verschoben werden; seit 3.3.2 wird der generierte Launcher am neuen Ort neu geschrieben.

<a name="start-files"></a>
## Startdateien

Mit `--autorun PATH` wählen oder `--detect` den einzigen Kandidaten ermitteln lassen.

| Startdatei | Verhalten |
| --- | --- |
| keine | Nur extrahieren |
| `.p16`, `.pdf` | Nativer Cart über `py16.run_cart` |
| `.py` | Konventioneller Python-Starter in der Cart-Runtime |

<a name="python-starter-rules"></a>
### Regeln für Python-Starter

Genau **ein** konventioneller `py16.run`-Aufruf:

- Über `import py16` (oder `import py16 as x` → `x.run(...)`) oder `from py16 import run` (optional `as name`).
- Als Anweisung auf oberster Ebene oder direkt in einem `if __name__ == "__main__":` auf oberster Ebene.
- `update` und `draw` erforderlich, `init` optional; maximal drei Positionsargumente oder Schlüsselwortargumente `update=`, `draw=`, `init=`.
- Keine `*args`/`**kwargs`, keine anderen Schlüsselwortargumente.

Erlaubt:

```python
import py16
from game import update, draw
py16.run(update, draw)
```

```python
# pkg/main.py inside a package (pkg/__init__.py exists)
from py16 import run as start
from .game import step, render, setup

if __name__ == "__main__":
    start(draw=render, update=step, init=setup)
```

Nicht erlaubt:

```python
import py16
def boot():
    py16.run(update, draw)   # not top-level
boot()
```

```python
import py16
py16.run(update, draw, speed=2)   # unknown keyword
```

Weitere Regeln:

- `_p16archiv_capture` und `_p16archiv_callbacks` sind reserviert und dürfen im Starter nicht vorkommen.
- Starter in einem Paket dürfen relative Imports nutzen, aber nicht selbst `__init__.py` sein.
- Oberste Projektnamen dürfen Standardbibliothek und Engine nicht verdecken (`py16`, `pygame`, `sys`, `os`, `builtins`, `importlib`, `types`, `contextlib`). Beispiel: `random.py` wird abgelehnt.
- `_p16archiv_launcher.py` und `_p16archiv_launcher.p16` sind auf oberster Ebene unabhängig von Groß-/Kleinschreibung reserviert.
- Python-Caches werden standardmäßig weggelassen; `--include-cache` behält sie.

### Ausführung eines Python-Spiels

py-16 hat eine Engine-Schleife; ein zweiter `py16.run`-Aufruf würde nicht funktionieren:

1. Der Cart schreibt `_p16archiv_launcher.py` und `_p16archiv_launcher.p16` in den Installationsordner und startet den Launcher über `py16.run_cart`.
2. Der Launcher führt den Starter in einem eigenen Modul aus. Nur das Aufrufziel von `py16.run` wird durch eine Capture-Funktion ersetzt, die Guard-Bedingung ggf. durch `True`. Kommentare und Zeilennummern bleiben erhalten; Tracebacks zeigen seit 3.3.2 Originalzeilen.
3. Während `init`/`update`/`draw` ist der Spielordner Arbeitsverzeichnis und steht am Anfang von `sys.path`; Projektmodule werden in `sys.modules` isoliert. Nach jedem Callback wird der Zustand wiederhergestellt, damit gleichnamige Module verschiedener Spiele einander nicht stören.

## Nutzdaten und Prüfung

Seit 3.4.0 enthält ein Cart:

| Konstante | Inhalt |
| --- | --- |
| `MANIFEST` | `[path, size, sha256]` je Datei |
| `B64_DATA` | Originalbytes in Manifestreihenfolge, einmal komprimiert (`PAYLOAD_CODEC`: `zlib`/`store`), einmal Base64-kodiert |
| `PAYLOAD_SIZE`, `PAYLOAD_DIGEST` | Dekodierte Größe und SHA-256 über Manifest und Payload |
| `FRAME_BUDGET` | Extraktionszeit pro Frame, Standard 0,010 s |

Reihenfolge:

1. Gesamten Payload dekodieren, dekomprimieren und Größe/Digest prüfen; noch keine Schreibvorgänge.
2. Datei-Hashes und Pfade prüfen.
3. Dateien atomar schreiben (temporärer Name, Flush, `fsync` nach Möglichkeit, Rename).
4. Installierte Dateien gegen Manifest prüfen.

Unterbrochene Installationen:

- Von älteren Carts (3.3.0 und früher) abgeschnittene Dateien werden vervollständigt, wenn sie ein exaktes Präfix der Soll-Daten sind.
- Andere Abweichungen werden **nicht überschrieben**; Fehler `Different file exists`.
- Vor Spielstart Abgleich installierter Dateien mit Manifest; Änderungen blockieren Start (`Installed file changed`). Dafür muss der Payload nicht dekodiert werden.

Arbeit verteilt sich über Frames. Laut dokumentiertem Test benötigte ein 16-MB-Payload 13 Frames mit maximal 11 ms je Frame; 3.3.x blockierte einen Frame für 172 ms. Dies sind Testwerte, keine garantierten Laufzeiten.

Ältere Carts behalten ihre eingebettete Runtime und ihr bisheriges Verhalten.

## Größe

Im Vergleich mit 3.3.x ist der 3.4-Payload etwa 24 % kleiner bei STORE und 31 % kleiner bei zlib, da Base64 nur einmal angewendet wird. Die Runtime ist ca. 2,5 KB größer, weshalb sehr kleine Carts etwas wachsen können. `-m auto` nutzt zlib Stufe 9, wenn kleiner als STORE. Payload-Grenze: 512 MiB.

## Design

| Einstellung | Werte |
| --- | --- |
| Preset | Classic, DOOM, Terminal, Ocean, Light |
| Titel | 1–60 druckbare ASCII-Zeichen (Standard `P16ARCHIV SFX CART <version>`) |
| Farben | Palettenindizes 0–255 für Hintergrund, Titelbalken, Titeltext, Status, Erfolg, Fehler, Pfad, Schaltfläche und Text |
| Hintergrund | `.p16canvas` (256×224, V1/V2, max. 512 KiB); Farbe 0 transparent außer bei `--opaque-canvas` |
| Titelbalken | sichtbar außer bei `--hide-header` |
| Manual | `--manual FILE` oder Desktop-Tab; als Kommentarblock `@manual … @end` |

Der Hintergrund wird einmal in das Sprite-Sheet geladen und als 16 Sprite-Blöcke pro Frame gezeichnet.
