# Erste Schritte

[English](Getting-Started) · **Deutsch** · [Startseite](DE-Home)

Dieses Tutorial verpackt ein kleines py-16-Spiel, prüft und extrahiert das Archiv und erstellt einen selbstextrahierenden Cart. Die Ausgaben sind Beispiele für 3.4.1; Hashes, Datum und Größen hängen von den tatsächlichen Dateien ab.

## Kurzer Funktionstest (ohne Konsole)

Diese Befehle in einem neuen Arbeitsordner ausführen, um die installierte CLI ohne Spiel oder py-16-Engine zu prüfen. Bei Wiederholung neue Ausgabenamen verwenden. Der Test betrifft Archivfunktionen, nicht die SFX-Runtime.

```sh
python -c "from pathlib import Path; Path('demo.txt').write_text('Hello py-16!\n', encoding='utf-8')"
p16archiv pack demo.txt -o demo.p16archiv -m store
p16archiv verify demo.p16archiv
p16archiv extract demo.p16archiv -o demo-out
```

## Beispielspiel

```text
mygame/
├── main.py            # starter: calls py16.run(update, draw, init)
├── game/
│   ├── __init__.py
│   └── logic.py       # defines init(), update(), draw()
└── assets/
    └── level1.dat
```

`main.py`:

```python
import py16
from game.logic import update, draw, init

py16.run(update, draw, init)
```

## 1. Packen

```console
$ p16archiv pack mygame -o mygame.p16archiv --author "Ada" --note "Demo build"
Created "mygame.p16archiv": 4 files
```

Der Inhalt von `mygame/` wird zu Archivpfaden (`main.py`, `game/logic.py`, …). `auto` wählt normalerweise die kleinste Kodierung je Datei; bei großen, offenbar nicht komprimierbaren Dateien kann eine Vorprüfung Kompressionsversuche überspringen (siehe [AUTO](DE-Archive-Format#auto)). Das fertige Archiv wird vor der Veröffentlichung geprüft.

Ein erneuter Aufruf überschreibt die vorhandene Ausgabe nicht:

```console
$ p16archiv pack mygame -o mygame.p16archiv
Error: Output already exists: mygame.p16archiv (use --force to replace it)
```

## 2. Untersuchen und prüfen

```console
$ p16archiv verify mygame.p16archiv
Verified: 4 files, 3153 original bytes

$ p16archiv list mygame.p16archiv
SIZE	PACKED	CODEC	PATH
84	70	zlib	"main.py"
3000	26	zlib	"assets/level1.dat"
0	0	store	"game/__init__.py"
69	49	zlib	"game/logic.py"

$ p16archiv info mygame.p16archiv
file_count: 4
total_bytes: 3153
data_hash: "4055fd986b9f43e86297d6e3a96cfc7fb2832dd3edfb447bad43f57c9c736c08"
packed_bytes: 145
format_version: 2
metadata: {"author": "Ada", "note": "Demo build", "links": [], "creation_date": "2026-12-11"}
source_format: "p16archiv"
```

Datenausgaben lassen sich mit `--json` maschinenlesbar abrufen.

## 3. Extrahieren

```console
$ p16archiv extract mygame.p16archiv -o out
Extracted 4 files; reused 0 identical files

$ p16archiv extract mygame.p16archiv -o out
Extracted 0 files; reused 4 identical files
```

Identische vorhandene Dateien werden wiederverwendet. Eine abweichende Datei verhindert bei der Vorprüfung die Extraktion:

```text
Error: Different file already exists: …/out/main.py
```

Mit `--member PATH` (mehrfach möglich) werden nur ausgewählte exakte Archivpfade extrahiert.

## 4. Startdatei finden

```console
$ p16archiv detect mygame
python	"main.py"
```

`detect` findet native Carts (`.p16`, `.pdf`) sowie Python-Dateien mit genau einem konventionellen `py16.run(...)`-Aufruf, ohne sie auszuführen. Siehe [Starter-Regeln](DE-SFX-Carts#startdateien).

## 5. Selbstextrahierenden Cart erstellen

```console
$ p16archiv sfx mygame -o mygame_cart.py --detect --preset DOOM --title "MY GAME"
Created SFX Python cart: "mygame_cart.py"
Start file: "main.py"
```

`mygame_cart.py` auf die Konsole kopieren oder im Webplayer öffnen:

1. Z / (A) drücken: Der Cart prüft und extrahiert die Dateien in `extracted_p16_main_<id>/` neben dem Cart und zeigt den Fortschritt.
2. Erneut Z / (A) drücken: Das Spiel startet in der Engine-Schleife des Carts.

Aus einem bestehenden Archiv statt aus einem Ordner:

```sh
p16archiv sfx mygame.p16archiv --from-archive -o mygame_cart.py --autorun main.py
```

## 6. Andere Formate bereitstellen

```sh
p16archiv convert mygame.p16archiv -o mygame.zip
p16archiv convert mygame.p16archiv -o mygame.tar.xz
```

ZIP und TAR erhalten Dateipfade und Bytes, nicht P16-Metadaten (siehe [ZIP und TAR](DE-ZIP-and-TAR)).

## Weiterführend

- Releases signieren: [Signaturen und Vertrauen](DE-Signatures-and-Trust)
- Viele Archive verarbeiten: [Stapelverarbeitung](DE-Batch-Jobs-Profiles-and-Settings)
- Alle Befehle und Optionen: [Kommandozeilenreferenz](DE-Command-Line-Reference)
