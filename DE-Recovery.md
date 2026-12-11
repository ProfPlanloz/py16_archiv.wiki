# Wiederherstellung

[English](Recovery) · **Deutsch** · [Startseite](DE-Home)

Bei beschädigten Archiven (abgebrochener Download, defekter Sektor, fehlerhafte USB-Kopie) lehnt der strenge Parser das ganze Archiv ab. Recovery ist ein separater, bewusst gestarteter Vorgang, der noch intern konsistente Dateien rettet.

```console
$ p16archiv recover damaged.p16archiv
$ p16archiv repair damaged.p16archiv -o rescued.p16archiv
```

In der Desktop-App: **Recovery & Streaming**, **Scan**, **Repair**, Bericht exportieren.

## Was als wiederhergestellt gilt

Der Scanner sucht im gesamten Archiv nach Blockmarkierungen (`###### i/N ######`). Ein Eintrag wird nur gerettet, wenn:

- der Block vollständig ist (alle Felder, Nutzdaten, schließendes Anführungszeichen, Endmarkierung),
- der Pfad die [Pfadregeln](DE-Archive-Format#pfadregeln) erfüllt,
- die Nutzdaten dekodieren und bei Kompression exakt die deklarierte Größe ergeben,
- der SHA-256 mit dem im Block gespeicherten Hash übereinstimmt,
- kein Konflikt mit bereits geretteten Einträgen besteht; bei Duplikaten, Schreibweisen und Datei-/Ordnerkollisionen gewinnt der erste gültige Eintrag.

Nach kaputten Metadaten oder fehlendem Trennzeichen setzt der Scanner in der nächsten Zeile fort, sodass ein beschädigter Block die folgenden nicht verdecken muss.

## Bericht

`recover` listet Kandidaten als `recovered` (Größe, Hash) oder `rejected` (Grund). `--json` liefert Quelle, Anzahlen, gerettete Bytes, gefundene deklarierte Eintragszahlen und `global_integrity_verified: false`. Exitcode 0, wenn mindestens ein Eintrag gerettet wurde, sonst 2.

## Reparatur

`repair` schreibt die geretteten Dateien in ein **neues** Archiv mit frischen Metadaten und Hashes. Die Notiz lautet `Recovered from damaged archive; original global integrity not established.`

Die Quelle bleibt unverändert, bestehende Ausgaben werden nicht ersetzt. Das neue Archiv besteht die strenge Verifikation.

## Grenzen

- Fehlende Bytes sind nicht rekonstruierbar; eine auch nur teilweise beschädigte Datei geht verloren.
- Blöcke ohne erkennbare Markierung erscheinen eventuell nicht im Bericht.
- Alte Metadaten (Autor, Notiz, Links, Datum) werden nicht übernommen, da sie nicht verlässlich sind.
- Vollständigkeit und globaler Hash des ursprünglichen Archivs sind nicht nachweisbar. Gerettete Dateien sind intern konsistent, nicht authentifiziert; für den Authentizitätsnachweis wäre eine gültige [Signatur](DE-Signatures-and-Trust) über die exakten Originalbytes nötig.
- Nur native, unverschlüsselte Archive. Zuerst entschlüsseln (beschädigte verschlüsselte Dateien scheitern an der Authentifizierung und werden nicht entschlüsselt).
- Höchstens 100.000 Kandidaten, 256 MiB je Datei, 512 MiB insgesamt.
- Gerettete Inhalte werden nicht ausgeführt.
