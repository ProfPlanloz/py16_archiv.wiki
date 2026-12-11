# Desktop-App

[English](Desktop-App) · **Deutsch** · [Startseite](DE-Home)

Start mit `p16archiv` (ohne Argumente), `p16archiv gui` oder `python -m p16archiv`. Tkinter ist erforderlich (siehe [Installation](DE-Installation#tkinter)). Mit dem Extra `dnd` können Dateien und Ordner per Drag & Drop hinzugefügt werden.

Lange Vorgänge laufen in Hintergrundthreads, damit das Fenster reagiert. Worker rufen Tk nie direkt auf; Fortschritt, Status und Resultate laufen über eine Queue, die der Hauptthread alle 40 ms liest. Während eines Jobs lässt sich das Fenster nicht schließen.

## Tabs

### Archive & Unpack

Der Hauptworkflow:

- **Files:** Dateien/Projektordner hinzufügen; Liste zeigt Archivpfade.
- **Metadata:** Autor, Notiz, Links (kommagetrennt).
- **Compression:** AUTO, STORE, ZLIB, LZMA, BZIP2 für Archive; AUTO, STORE, ZLIB für Carts.
- **Save archive:** `.p16archiv` schreiben und vor Veröffentlichung prüfen.
- **Verify / Unpack:** Archiv prüfen oder extrahieren, ohne abweichende Dateien zu ersetzen.
- **Start file:** aus Liste auswählen oder mit **Detect** den einzigen konventionellen Starter finden.
- **Save SFX cart:** selbstextrahierenden Cart mit Manual und Design der nächsten Tabs erstellen.
- **Encryption (Hypercube7D):** altes Format; ohne Backend „Crypto modules missing!“ und Fehler beim Aufruf. Für neue Dateien Security Manager verwenden.

### PDF Manual (SFX-Cart)

Der py-16-Manualblock (`@manual … @end`) wird als Kommentar am Anfang des Carts eingefügt. Beim Export in py-16 als PDF (F7) steht er auf der Titelseite. Der Tab enthält ein Standardmanual.

### SFX Design Editor

Cart-Bildschirm mit Live-Vorschau:

- Presets Classic, DOOM, Terminal, Ocean, Light
- Titel: 1–60 druckbare ASCII-Zeichen
- Palettenindizes 0–255 für Hintergrund, Titelbalken, Texte, Pfad, Schaltfläche
- `.p16canvas`-Hintergrund (256×224, V1/V2), Farbe 0 optional transparent, Titelbalken ausblendbar

Designänderungen beeinflussen nicht den Installationsordner (siehe [SFX-Carts](DE-SFX-Carts#installationsordner-und-identität)).

### Archive Explorer

Native Archive, ZIP und TAR öffnen; vorherige Prüfung.

- Baumansicht, Suche ohne Beachtung der Groß-/Kleinschreibung, Größen, Codec, Einsparung, SHA-256 je Datei
- Schreibgeschützte Text- und Hexvorschau (keine Ausführung oder Darstellung aktiver Inhalte)
- Ausgewählte Dateien/Ordner extrahieren, hinzufügen, umbenennen, verschieben, entfernen, Metadaten ändern
- **Save**, **Save As** (Endung wählt Format), **Recompress**

Änderungen bleiben bis zum Speichern im RAM. Überschreiben der Quelle erfordert Bestätigung und wird bei zwischenzeitlich geänderter Quelle verweigert.

### Studio Tools

- **Batch verification** mehrerer Archive mit Einzelergebnissen und Abbruch
- **Compare** nach Pfad, Inhalts-Hash und Metadaten
- **Build profiles** (`.p16profile`): Autor, Notiz, Links, Starter, Kompression, Cache-Regeln speichern/anwenden
- Ergebnisse als JSON exportieren

### Security Manager

- AES-256-GCM / ChaCha20-Poly1305 bis 128 MiB je Datei; automatische Formaterkennung beim Entschlüsseln
- Header-Inspektion
- Ed25519-Schlüsselpaare (verschlüsselter privater Schlüssel), separate Signaturen, Prüfung gegen expliziten öffentlichen Schlüssel
- Herausgeberschlüssel hinzufügen (unabhängig bestätigter Fingerabdruck), auflisten, entfernen

Siehe [Verschlüsselung](DE-Encryption), [Signaturen und Vertrauen](DE-Signatures-and-Trust).

### Recovery & Streaming

- **Scan** eines beschädigten nativen Archivs auf intakte Einträge
- **Repair** in ein neues Archiv
- Abbrechbares Streaming-Pack der aktuellen Dateiliste mit Durchsatz und Restzeit
- JSON-Bericht exportieren

Siehe [Wiederherstellung](DE-Recovery).

### Batch & Settings

- **Task queue:** Jobs hinzufügen, umsortieren, entfernen, bestätigt ausführen, abbrechen, Einzelergebnisse und JSON-Bericht
- **Plans:** `.p16batch` laden/speichern (Laden führt nichts aus)
- **Settings & history:** Kompressionsstandards, zuletzt geöffnete Archive, Batch-Historie, leeren/zurücksetzen

Signatur-Jobs verwenden einen zur Laufzeit gewählten privaten Schlüssel und ein Passwort; beides wird nicht gespeichert. Das View-Menü ermöglicht auf schmalen Bildschirmen den Zugang zu allen Tabs.
