# Python-API

[English](Python-API) · **Deutsch** · [Startseite](DE-Home)

Die gemeinsame Programmlogik von CLI und Desktop-App ist über Python verfügbar. Die hier aufgeführten Module importieren weder Tkinter noch py16.

```python
import p16archiv
print(p16archiv.__version__)   # "3.4.1"
```

## Packen, Prüfen und Extrahieren (Streaming)

Diese Funktionen arbeiten mit Dateien und begrenztem Speicher. Für größere Archive bevorzugen.

```python
from p16archiv import pack_file, verify_file, extract_file
from p16archiv.sources import collect

entries = collect(["mygame"], exclude_cache=True)        # [(disk path, archive path), ...]
info = pack_file(entries, "mygame.p16archiv", author="Ada", note="Release",
                 links=["https://example.com"], compression="auto")
print(info.file_count, info.total_bytes, info.packed_bytes, info.format_version)

info = verify_file("mygame.p16archiv")                     # raises ValueError if anything is wrong
result = extract_file("mygame.p16archiv", "out", members=["main.py"])
print(result.extracted, result.reused)
```

| Funktion | Rückgabe | Hinweise |
| --- | --- | --- |
| `pack_file(entries, output, author='', note='', links=None, *, compression='auto', overwrite=False, deduplicate=False, ...)` | `ArchiveInfo` | `entries` sind Paare `(Quellpfad, Archivpfad)`. `FileExistsError`, außer `overwrite=True`; `deduplicate=True` benennt kollidierende Namen um (`name_2.ext`). |
| `verify_file(path, ...)` | `ArchiveInfo` | Nur native Archive (ZIP/TAR: `ArchiveDocument.open`) |
| `extract_file(path, dest, *, members=None, ...)` | `ExtractResult` | `members`: exakte Archivpfade |
| `recover_file(path, output=None, *, compression='auto', ...)` | `dict`-Bericht | Mit `output` wird auch ein repariertes Archiv geschrieben |

`ArchiveInfo`: `file_count`, `total_bytes`, `data_hash`, `packed_bytes`, `format_version`. `ExtractResult`: `extracted` und `reused` (Anzahl unverändert belassener identischer Dateien).

### Fortschritt und Abbruch

Lange Streaming-Vorgänge akzeptieren diese Callback-Argumente:

```python
from p16archiv import Cancelled

def progress(percent):  # float 0..100
    ...

def status(text):
    ...

stop = False
try:
    pack_file(entries, "big.p16archiv", progress_cb=progress, status_cb=status, cancel=lambda: stop)
except Cancelled:
    print("cancelled; nothing was published")
```

`pack_file` bietet auch `metrics_cb` mit Dictionaries `bytes`, `total_bytes`, `bytes_per_second`, `read_eta_seconds`. Callbacks laufen im aufrufenden Thread. GUI-Werte selbst an den Hauptthread übergeben, z. B. mit `p16archiv.uiqueue.UiQueue`.

## Archive im Arbeitsspeicher

Für kleine Archive und Tests:

```python
from p16archiv import build_archive, parse_archive, verify_archive, extract_archive

content = build_archive([("mygame/main.py", "main.py")], author="Ada", compression="zlib")  # str
info = verify_archive(content)
for record in parse_archive(content):          # yields only after the whole archive verified
    print(record.path, len(record.contents), record.compression, record.stored_hash)
extract_archive(content, "out")
```

## Bearbeiten: `ArchiveDocument`

```python
from p16archiv import ArchiveDocument

doc = ArchiveDocument.open("mygame.p16archiv")        # also .zip and .tar*; fully verified
print(doc.metadata.author, [r.path for r in doc.records])
doc.add([("new_level.dat", "assets/level2.dat")])
doc.rename("assets/level1.dat", "assets/intro.dat")
doc.remove(["game/old.py"])
doc.edit_metadata("Ada", "v1.1", ["https://example.com"])
saved = doc.save("mygame-1.1.p16archiv", "auto")       # suffix selects the format; returns a new document
doc.extract(["main.py"], "out")
```

Änderungen bleiben bis `save` im RAM. Speichern über der Quelle benötigt `overwrite=True` und wird abgelehnt, wenn sich die Quelle auf dem Datenträger geändert hat.

## SFX-Carts

```python
from p16archiv import build_archive, build_sfx_script
from p16archiv.canvas import load_p16canvas
from p16archiv.design import PRESETS

content = build_archive(entries, compression="store")
design = dict(PRESETS["DOOM"], title="MY GAME", canvas=load_p16canvas("title.p16canvas"))
script = build_sfx_script(content, "main.py", design=design, compression="auto")
open("mygame_cart.py", "w", encoding="utf-8").write(script)
```

`build_sfx_script(archive_content, autorun_file='', manual_text='', *, exclude_cache=True, design=None, compression='auto')` liefert Python-Quelltext des Carts. Die `design`-Schlüssel entsprechen `p16archiv.design.DEFAULT_DESIGN`. Das Beispiel schreibt den Quelltext direkt mit Python `open`; dabei gelten nicht automatisch die No-Clobber-Regeln der CLI.

## Verschlüsselung

```python
from p16archiv import security

security.encrypt_file("mygame.p16archiv", "mygame.p16enc", "passphrase", algorithm="aes-256-gcm", kdf="auto")
print(security.inspect_file("mygame.p16enc"))          # unauthenticated header
security.decrypt_file("mygame.p16enc", "plain.p16archiv", "passphrase")
```

`security.*` verwendet P16A. Die Funktionen `p16archiv.encrypt_file` und `decrypt_file` auf oberster Ebene sind die **älteren Hypercube7D-Funktionen**; Backend erforderlich, bestehende Ausgaben werden ersetzt, außer `overwrite=False`. Beispielpasswörter sind Platzhalter; echte Geheimnisse nicht im Quellcode speichern.

## Signaturen und Vertrauen

```python
from p16archiv import signatures, trust

signatures.generate_keys("publisher.key", "publisher.pub", b"key password")
signatures.sign("mygame.p16archiv", "publisher.key", "mygame.p16sig", b"key password")
print(signatures.verify("mygame.p16archiv", "publisher.pub", "mygame.p16sig"))   # includes 'fingerprint'

fingerprint, _ = trust.identify("publisher.pub")
store = trust.TrustStore("trusted_keys.json")
store.add("publisher.pub", "Ada (publisher)", fingerprint)
store.verify("mygame.p16archiv", "mygame.p16sig", fingerprint)
```

Schlüsselpasswörter sind `bytes`. Vor dem Hinzufügen zum Trust Store den Fingerabdruck unabhängig bestätigen; bloßes Berechnen ersetzt diese Bestätigung nicht.

## Stapelverarbeitung

```python
from p16archiv import Job, run_jobs, save_plan, load_plan
from p16archiv.batch import make_jobs

jobs = make_jobs("convert", ["/abs/a.p16archiv", "/abs/b.p16archiv"], "/abs/zips", target_format="zip")
jobs.append(Job("verify", "/abs/c.p16archiv"))
save_plan("/abs/convert.p16batch", jobs)
result = run_jobs(load_plan("/abs/convert.p16batch"), stop_on_error=True)
print(result["ok"], [(row["status"], row["output"]) for row in result["results"]])
```

## Archive vergleichen

```python
from p16archiv import studio

diff = studio.compare("old.p16archiv", "new.p16archiv", content_only=False)
print(diff["added"], diff["removed"], diff["changed"], diff["identical"])
```

## Fehler

- `ValueError`: ungültige oder unsichere Eingabe (Format, Hash, Pfad, Limit, Parameter).
- `FileExistsError`: Ausgabe existiert oder abweichende Datei blockiert.
- `RuntimeError`: optionales Backend fehlt.
- `OSError`: Dateisystemproblem.
- `p16archiv.Cancelled`: `cancel`-Callback lieferte `True`.

Einzelne Ausgaben werden aus temporären Dateien veröffentlicht. Extraktion veröffentlicht Datei für Datei; bereits veröffentlichte Dateien bleiben bei späteren Fehlern erhalten. Zu Abstürzen und Dateisystemen siehe [Sicherheit und Grenzen](DE-Safety-and-Limits).
