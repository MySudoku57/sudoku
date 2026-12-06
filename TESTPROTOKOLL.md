# Sudoku 3.3 – Testprotokoll vom 6. Dezember 2026

## Lokal testen

Die App läuft auf dem Mac unter [http://127.0.0.1:8333/](http://127.0.0.1:8333/), solange der lokale Server läuft. Bei Bedarf lässt er sich im Verzeichnis dieses Repositorys neu starten.

```sh
python3 -m http.server 8333 --bind 127.0.0.1
```

Der Browser führt für die GitHub-Pages-Adresse und für localhost getrennte Speicher. Für einen Test mit vorhandenen Sudokus in der produktiven App unter **Mehr → Sudokus sichern** exportieren und die Datei in der lokalen App über **Mehr → Sicherung importieren** einlesen. Der Import ersetzt nach Bestätigung die Spiele des lokalen Testprofils. Version 3.3 liest und schreibt weiterhin den Schlüssel `sudoku-v1` im bisherigen Format.

## Ausgangsstand und Ursachen

Die Sicherung `../sudoku-3.2-sicherung.bundle` enthält alle 20 Commits des geklonten Repositorys. `git bundle verify` bestätigte die vollständige Historie. Der HTML-Inhalt der produktiven Web-App entsprach beim Abruf bytegenau dem Commit `bb337e0`. Verglichen wurden der Quellcode von 3.1 (`b1ed840`), beide 3.2-Commits (`8f4809e` und `bb337e0`) und die übrige Historie.

| Stand | Fotoimport und Feuerwerk |
| --- | --- |
| 3.1 | Die Rastersuche anhand horizontaler und vertikaler Linien fand das grosse Raster im HEIC-Test ohne manuelles Setzen der Ecken nicht. Mit dem vorgeschlagenen Ausschnitt erkannte sie sechs Ziffern. Die Version hatte bereits perspektivische Entzerrung, OCR und Schriftvorlagen, einschliesslich der Prüfung auf zwei Innenräume für die 8. |
| Erste 3.2, `8f4809e` | Der Fotoimport wurde umgebaut. Im Quellcode fehlen der Schriftvorlagenvergleich und die geometrische Prüfung der 8. Die App zeigt den gelösten Zustand an. Eine Feuerwerksanimation ist hier nicht implementiert. |
| Produktive 3.2, `bb337e0` | Schriftvorlagen, Prüfung der 8 und Feuerwerk sind vorhanden. Die Fotoerkennung las in WebKit das HEIC-Original vollständig korrekt. Beim Feuerwerk war der gelöste Zustand mit und ohne reduzierte Bewegung sichtbar. Die Abfrage der Systemeinstellung unterdrückte den Effekt vollständig, wenn reduzierte Bewegung aktiv war. Bei blockiertem OCR-Start gab es im Code keinen Weg über die Schriftvorlagen. |
| 3.3 | Die Rasterwertung prüft die Rasterlinien in beiden Richtungen mit grössenabhängiger Toleranz. Bei annähernd geraden Rastern ergänzen Linienprojektionen die Suche nach zusammenhängenden Linien. Für die Entzerrung wird die Abbildung einmal pro Bild berechnet. OCR-Start und OCR-Aufrufe haben Zeitlimits und bei Fehlern übernimmt der Schriftvorlagenvergleich. Das Feuerwerk dauert drei Sekunden. Bei reduzierter Bewegung erscheint ein statisches Feuerwerksbild für dieselbe Dauer. |

In einer Zwischenfassung der strengeren Rasterprüfung wurde das kleine Lösungsraster rechts erkannt. Der reine Zähler meldete auch dort 27 Zahlen. Die Linie-für-Linie-Auswertung zeigte, dass der feste Suchabstand für mehrere Linien des grossen, geneigten Rasters zu klein war. Der Einzelvergleich aller 81 Zellen deckte die falsche Rastauswahl auf. Nach der Korrektur wählte die Automatik das grosse Raster in allen unten genannten Ansichtsgrössen.

## Fotoerkennung

Das separat bereitgestellte `IMG_1337.HEIC` wurde direkt im macOS-WebKit und zusätzlich als lokal konvertiertes JPEG über die Dateieingabe geladen. Die Sollwerte wurden anhand des grossen Zeitungsrasters von Hand erfasst. Die vier entzerrten Begrenzungen und die Zellpositionen wurden in der Fotoansicht visuell kontrolliert.

```text
900001000
003090080
061703000
080107000
200030009
000902040
000609730
010040500
000200001
```

| Test | Ergebnis |
| --- | --- |
| HEIC mit automatischem Raster, Entzerrung und OCR | 81 von 81 Zellen korrekt. Alle 27 Vorgaben und alle 54 Leerfelder stimmten. Vier korrekte Zellen waren vorsorglich markiert. |
| Lokal konvertiertes JPEG mit simuliertem Fehler beim OCR-Start | 81 von 81 Zellen korrekt. Die App meldete den Wechsel zu Schriftvorlagen. Die 27 erkannten Ziffern blieben zur Kontrolle markiert. |
| Ziffer 8 und farbige Leerfelder | Beide Achten an Zeile 2, Spalte 8 und Zeile 4, Spalte 2 stimmten. Die drei blauen Felder in Zeile 4, Spalten 7–9 blieben leer. |
| Dünne Linien mit unterbrochenen Kreuzungspunkten | Synthetisches Raster automatisch gefunden. |
| Perspektive und manuelle Ecken | Die perspektivische Abbildung traf alle vier Kontrollpunkte. Manuelle Wahl von vier Ecken aktivierte den Scan. Nach Zurücksetzen und bei einer defekten Bilddatei blieb der Scan gesperrt. Abbruch schloss die Fotoansicht. |

## Feuerwerk und Spielfunktionen

| Test | Ergebnis |
| --- | --- |
| Letzte korrekte Zahl eingeben | Gelöstmeldung und sichtbare Canvas-Partikel. Der Effekt war bei der Erfassung nach rund 3,02 Sekunden beendet. Der Effekt verwendet keine Audioausgabe. |
| Bereits gelöstes Sudoku öffnen und neu anzeigen | Gelöstmeldung ohne Feuerwerk. Bei deaktivierter Feuerwerk-Einstellung erschien auch nach der letzten korrekten Eingabe kein Effekt. |
| Reduzierte Bewegung | Simulierte Systemeinstellung zeigte sichtbare statische Partikel für rund drei Sekunden. |
| Eingabe, Spielhilfe und Fehlersuche | Zahlentastatur und Tastatureingabe, Übernahme manueller Vorgaben, Tipp, Widerspruchsanzeige und Zuordnung der ältesten falschen Eingabe geprüft. |
| Verlauf und Einstellungen | Rücksprung zum Fehler, Rückgängig und Wiederholen des Rücksprungs, Neustart, Sichtbarkeit der Randfelder und der Zahlentastatur geprüft. |
| Generator | Alle sieben Stufen lieferten jeweils ein Sudoku der gewählten Stufe. Ein separater Lösungszähltest bestätigte für jedes genau eine Lösung. Ein laufender Suchvorgang liess sich abbrechen. |
| Lokale Spiele und Sicherungen | Beispieldaten im älteren Format mit gespeicherten Vorgaben, Einträgen, Notizen und alter Hilfe-Einstellung geladen. Spielwechsel, Löschung, JSON-Export und anschliessender JSON-Import geprüft. Persönliche Browserdaten wurden nicht bearbeitet. |

## Darstellung und verbleibende Grenzen

Die Fotoansicht wurde in macOS 27.0 WebKit mit Mac-Grösse (1440 × 900), iPhone-Grössen (390 × 844 und 844 × 390) und iPad-Grössen (820 × 1180 und 1180 × 820) ausgeführt. Bei allen fünf Grössen blieb das Spielfeld quadratisch und es gab keinen horizontalen Seitenüberlauf. Im schmalen Hochformat stehen Foto und Spielfeld untereinander. In den übrigen Ansichten stehen sie nebeneinander. Die Tests verwendeten macOS-WebKit mit entsprechendem Viewport. Physische iPhones und iPads standen für Kamera, Dateiauswahl und Fingerbedienung nicht zur Verfügung.

Die HEIC-Unterstützung hängt von der Bilddekodierung des Browsers ab. Bei fehlender HEIC-Unterstützung ist JPEG eine Alternative. Tesseract lädt Programm, Worker und Sprachdaten über das Netz. Bei einem Ausfall verwendet die App lokale Schriftvorlagen. Der Test mit dem Zeitungsfoto deckt ein gedrucktes Rätsel ab. Bei anderen Schriften, Handschrift, starken Schatten oder schief aufgenommenen Bildern sind Eckpunkte und Ziffern anhand der Vorschau zu prüfen.

Version 3.3 wurde ausschliesslich lokal erstellt und getestet.
