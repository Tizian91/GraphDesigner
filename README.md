<p align="center"><img src="icons/icon.svg" width="96" alt=""></p>

# GraphDesigner – Diagramm-Designer

Tabelle einfügen → Diagramm gestalten → als PNG, SVG, PDF oder für Word exportieren.

Der Diagramm-Designer ist eine einzelne HTML-Datei ohne Build-Schritt. Er läuft komplett im Browser; die Daten verlassen den Rechner nicht. Die Diagramme werden mit einem eigenen SVG-Renderer gezeichnet, deshalb stimmen Abbildungsgröße (cm) und Schriftgrößen (pt) im Dokument genau.

**➜ Online nutzen:** [tizian91.github.io/GraphDesigner](https://tizian91.github.io/GraphDesigner/)

Das Gegenstück für Tabellen ist der [TableTransformer (Tabellen-Designer)](https://github.com/Tizian91/TableTransformer).

## Funktionen

- **Eingabe:** Markdown-Tabellen, CSV/TSV (Trennzeichen wird erkannt), aus Excel kopierte Zellen, `.xlsx`/`.xls`-Dateien mit Auswahl des Tabellenblatts, per Öffnen-Dialog oder Drag & Drop
- **Mehrere Dateien kombinieren:** z. B. eine CSV pro Messung. Mehrere Dateien auf einmal öffnen oder hineinziehen, oder mit **+ Anhängen…** an die aktuellen Daten hängen. Die Tabellen werden untereinander zusammengeführt (wie `pd.concat`), gleichnamige Spalten passen zusammen, fehlende bleiben leer. Die neue Spalte `Datei` enthält den Dateinamen und wird als Farbe (`hue`) gesetzt, so erscheint jede Messung als eigene Reihe im selben Plot. Hat jede Datei eigene Messwert-Spalten (z. B. nach der Probe benannt, gemeinsam ist nur die X-Spalte), werden sie zur Spalte `Wert` zusammengelegt (wie `pd.concat` nach dem Umbenennen); umschaltbar auf „getrennt lassen“, dann ist jede Spalte eine Reihe. Beim Öffnen und Anhängen (auch beim Wechsel des Excel-Tabellenblatts) fragt ein Dialog, welche Dateien und Spalten übernommen werden und unter welcher Kennung sie in der Spalte `Datei` stehen (vorgegeben ist der Dateiname, frei änderbar, beim Anhängen auch für die bisherigen Daten; beim Öffnen einer einzelnen Datei optional) – so bleiben Dateien mit gleichen Spaltennamen getrennte Reihen; jede Spalte lässt sich dort auch umbenennen (beim Anhängen: Name einer vorhandenen Spalte, um die Werte dort einzureihen); bleibt beim Öffnen alles gewählt, bleibt der Text wie in der Datei.
- **Kopfblock und doppelte Spalten:** Steht vor der Tabelle ein Kopfblock, z. B. Metadaten eines Messprogramms („Element;Mo“, „Onset (eV);227“ …), wird die eigentliche Kopfzeile automatisch erkannt (die Zeile vor dem ersten Block aus mindestens fünf Zahlenzeilen, mit mindestens drei Zeilen davor) und der Block übersprungen; von Hand unter **Kopfzeile in Zeile**. Spalten mit gleichem Namen und in jeder Zeile gleichen Werten (z. B. dieselbe Energie-Achse je Messung nebeneinander) werden zu einer zusammengefasst. Das Eingabefeld behält dabei immer die Originalspalten
- **Mehrzeilige Kopfzeile:** Unter „Kopfzeile hat Zeilen“ lässt sich angeben, dass die Spaltennamen über mehrere Zeilen gehen, z. B. bei pandas mit MultiIndex („MODULUS GPa“ über „mean“ und „std“). Die Zeilen werden je Spalte zu einem Namen verbunden („MODULUS GPa mean“); leere Zellen oben (verbundene Zellen aus Excel) übernehmen den Eintrag links davon, eine Zeile nur mit dem Indexnamen (z. B. „('Sample', '')“) wird zum Namen der ersten Spalte („Sample“).
- **Daten:** Typerkennung (Zahl, Datum, Text) mit deutschen Zahlenformaten wie `1.234,5`, Typ je Spalte änderbar, Zeilen filtern (mehrere Filter gelten zusammen; „ist eine von“ / „ist keine von“ mit einer Liste wie „Probe A; Probe B“ für mehrere Werte einer Spalte, vorkommende Werte per Auswahl anhängbar)
- **Suchen und Ersetzen:** Text in den Datenzellen ersetzen, in allen oder einer Spalte, als ganze Zelle oder innerhalb von Zellen, mit oder ohne Groß-/Kleinschreibung, z. B. um Kategorien oder Probennamen umzubenennen (die Achsenbeschriftung folgt). Bei ganzen Zellen gehen Farben, eigene Namen, Reihenfolge und Filter der alten Kategorie mit; rückgängig über den Hinweis.
- **Spalten berechnen:** neue Spalte aus einer Formel mit + − * / ^, Klammern, Zahlen (Komma oder Punkt), Funktionen (sqrt, abs, ln = log, log10, exp, sin, cos, tan) und pi, z. B. `[x (px)] * 0,25` (Pixel in nm), `S / Mo` oder `Energy − 1,5`; Spaltennamen mit Leerzeichen oder Klammern stehen in eckigen Klammern, „Spalte…“ fügt sie ein. Spätere Formeln dürfen frühere berechnete Spalten verwenden. Die Formel bleibt gespeichert und wird bei neuen Daten mit gleichen Spaltennamen neu berechnet, die Eingabe bleibt unverändert; fehlt ein Wert oder ist das Ergebnis nicht berechenbar (z. B. ÷ 0), bleibt die Zelle leer. Im Python-Code werden die Ausgangsspalten übernommen und die Formel nachgerechnet (`df["nm"] = df["x (px)"] * 0.25`)
- **Diagramme:** Linie, Punkte, Linie + Punkte, Fläche, Balken (vertikal, horizontal, gestapelt, 100 %), Häufigkeiten, Histogramm, Boxplot, Violin, Heatmap, Map
- **Map (Wert je Pixel):** z. B. Elementverteilungen aus EDX/EELS als Tabelle mit X-Position, Y-Position und einer Spalte je Element. Die Werte werden als Bild gezeichnet (eine Zelle je Pixel, Schrittweite aus den Positionen, fehlende Pixel bleiben leer) mit Farbleiste aus der fortlaufenden Palette (z. B. viridis oder Graustufen: gray schwarz → weiß, Greys weiß → schwarz, wie die Heatmap); Y wahlweise nach unten wie ein Bild oder nach oben, quadratische Pixel (gleicher Maßstab für X und Y) abschaltbar, Tooltip mit Position und Wert je Pixel. Mehrere Werte-Spalten erscheinen als Subplots (je Reihe ein Panel, breite Maps untereinander); die Farbskala gilt je Panel oder gemeinsam für alle Panels (Min/Max über alle), feste Grenzen und eigener Titel der Farbleiste sind möglich, die Farbleiste lässt sich ausblenden (auch bei der Heatmap). Im Python-Code als `pivot_table` + `ax.imshow(..., extent=...)` mit `fig.colorbar`
- **Gruppierung wie in seaborn:** Farbe (`hue`), Stil (`style`) und Größe (`size`), kategorial oder numerisch (Farbleiste, Blasendiagramm); mehrere Y-Spalten werden wie mit `pd.melt` in die lange Form gebracht
- **Punkte an einer Kategorie:** bei Text auf der X-Achse (Linie, Punkte, Linie + Punkte) liegen Punkte derselben Kategorie sonst übereinander. Wahlweise bekommt jede Reihe einen festen Platz nebeneinander (wie `dodge` in seaborn), jeder Punkt wird zufällig seitlich gestreut (wie `jitter`; fester Zufall, bei jedem Zeichnen gleich) oder beides, mit einstellbarer Breite. Der Python-Code setzt die Kategorien dafür auf Zahlenpositionen und beschriftet sie wieder mit den Namen.
- **Subplots:** jede Reihe in einem eigenen Panel oder ein Panel je Wert einer Spalte (z. B. je Probe, wie `col=` in seaborn), im Raster mit wählbarer Spaltenzahl (1 = untereinander, z. B. gestapelte Spektren); gemeinsame X- und/oder Y-Achse (gleicher Bereich, Zahlen nur am äußeren Rand), Abstand zwischen den Panels in pt (0 = aneinanderstoßend), Titel über jedem Panel; Reihenfolge der Panels per Ziehen, je Panel ein eigener Y-Achsentitel (statt eines gemeinsamen) und ohne gemeinsame Y-Achse eigene Y-Grenzen (z. B. Härte, E-Modul und H³/E*² aus einer langen Tabelle mit Mittelwert und Std je Zeile untereinander); Farben, Stile und Legende gelten für alle Panels gemeinsam, Titel, Achsentitel und eine Legende außen gibt es einmal für die ganze Abbildung; Bezugslinien erscheinen in allen Panels; im Python-Code als `plt.subplots(Zeilen, Spalten, sharex=…, sharey=…)` mit einer Schleife über die Panels
- **Statistik:** Mittelwert, Median, Summe, Anzahl, Min, Max; Standardabweichung, Standardfehler oder 95-%-Konfidenzintervall als Band oder Fehlerbalken; Trendlinie linear, als Polynom (Grad 2–6), exponentiell, logarithmisch oder als Potenzgesetz (z. B. Untergrund vor einer EELS-Kante), wahlweise nur in einem X-Bereich angepasst und unabhängig davon im Anpassungsbereich, über die ganze Reihe, über die ganze X-Achse oder in einem eigenen X-Bereich gezeichnet, mit Gleichung und R², auf Wunsch als Eintrag in der Legende (ein Eintrag für alle Reihen oder je Reihe, mit eigener Beschriftung wie „Background“); Untergrundkorrektur: die Trendlinie von jeder Reihe abziehen, auf Wunsch nur in einem X-Bereich (außerhalb bleiben die Werte, z. B. für eine Bezugskante zum Normieren; vor der Normierung, auch im Methodentext und im Python-Code); Normierung jeder Reihe an einem X-Wert (linear interpoliert oder gemittelt über X ± Breite, gegen Rauschen) oder auf ihr Maximum auf einen Zielwert wie 1, auf ihre Fläche in einem X-Bereich (Trapezregel, z. B. die Fläche einer gemeinsamen Kante), oder Minimum → 0 und Maximum → Zielwert (für Spektren mit unterschiedlichem Untergrund); Maximum, Minimum und Fläche wahlweise nur in einem X-Bereich, ohne eigene Grenzen der der X-Achse; bei Minimum → 0, Maximum → Zielwert auf Wunsch getrennte Bereiche für Minimum und Maximum (z. B. Vorkante → 0, Nachkante → 1 bei EELS); wahlweise vorher eine Nulllinie (Mittel in einem X-Bereich, z. B. vor einer Kante) abziehen; je Reihe die Normierung einer anderen Reihe übernehmen (z. B. ein Fit wie seine Messkurve, ein Netto-Signal wie das Bezugssignal desselben Spektrums, auch ausgeblendet); nach der Normierung je Reihe eine andere Reihe mit Faktor abziehen (Referenz abziehen, linear interpoliert, z. B. ein Spektrum ohne Stickstoff, damit nur die N-K-Kante übrig bleibt); Reihen mit Bezugswert ≤ 0 werden nicht gespiegelt, sondern bleiben unverändert; aufklappbare Erklärung der Formeln und ein fertiger Methodentext (deutsch und englisch) mit den aktuellen Einstellungen zum Kopieren; die Faktoren werden angezeigt und in den Python-Code übernommen
- **Fertige Mittelwerte mit Fehlern:** Fehlerbalken direkt aus Spalten der Tabelle, als Ober-/Untergrenze (`Upper`, `Lower`) oder als Abstand (`Error +`, `Error −`, auch unsymmetrisch, oder `SD`). Auch die lange Form mit einer Kennungsspalte (z. B. `Quantity` = Mean/Upper/Lower) und Tabellen mit Kategorien als Spalten werden erkannt und automatisch als Balkendiagramm mit Fehlerbalken gezeichnet – praktisch für Daten aus einem Plot-Digitalisierer
- **Gestaltung:** Stile nach matplotlib/seaborn (Standard, whitegrid, darkgrid, ticks, ggplot, FiveThirtyEight, bmh, Graustufen, Publikation, Präsentation), seaborn-Kontexte, Paletten mit den Originalfarben, Achsen (log, Grenzen, Ticks – an der Y-Achse auch nur als Striche oder ganz ausgeblendet –, Zahlen- und Datumsformat), Gitter, Legende (Rahmenfarbe, -breite, Deckkraft; in der Vorschau frei verschiebbar, auch über den Plotbereich hinaus; ragt sie aus der Abbildung, wird das Bild auf dieser Seite größer, sofern die Ränder auf automatisch stehen), zweite Y-Achse, Versatz einzelner Reihen für vergleichende Darstellungen (je Reihe oder gleichmäßig 0, Δ, 2Δ …), Schraffuren
- **Annotationen:** Pfeil, Linie, Rechteck, Ellipse, Text (mit Kasten) sowie waagerechte und senkrechte Bezugslinien mit Beschriftung; die Beschriftung lässt sich in der Vorschau entlang der Linie ziehen (oder per Schieberegler setzen) , waagerecht oder senkrecht stellen und links oder rechts (bei waagerechten Linien oben oder unten) der Linie setzen; ein eigener Versatz in pt verschiebt sie zusätzlich waagerecht und senkrecht, auf Wunsch mit gesperrtem Verhältnis. Pfeilspitzen am Ende, am Anfang, an beiden Enden oder keine; Form gefüllt, offen, Strich (Maßlinie) oder Punkt. Nach dem Zeichnen an Griffen umformen (Shift = 45°-Schritte bzw. Quadrat/Kreis), mit der Maus oder den Pfeiltasten verschieben, Entf löscht, Strg+D dupliziert. Annotationen hängen an den Achsenwerten oder an einer festen Stelle der Abbildung und kommen mit in PNG, SVG, PDF und den Python-Code
- **Teilbild-Buchstabe:** z. B. „(a)“ in einer Ecke der Abbildung oder des Plotbereichs; Abstand vom Rand waagerecht und senkrecht getrennt in pt (auch negativ, also außerhalb des Plotbereichs), auf Wunsch mit gesperrtem Verhältnis; in der Vorschau anklicken und ziehen; auch im Python-Export
- **Auswahl rechts, Stil links:** Ein Klick in der Vorschau auf Titel, Achse, Legende, Plotbereich, Reihe oder Annotation zeigt rechts genau deren Einstellungen; ohne Auswahl stehen dort die Grundeinstellungen. Links steht der Stil für das ganze Diagramm. Eine Reihe oder Annotation kann jeden Stilwert für sich überschreiben – eigene Werte sind orange markiert und lassen sich mit ↺ zurücksetzen oder mit ⇧ als Standard übernehmen. Links lassen sich alle Bereiche auf einmal zuklappen (Alt + Klick: nur diesen offen lassen), rechts lässt sich der Auswahlbereich einklappen
- **Rückgängig:** Strg+Z / Strg+Y für Stil, Diagramm und Annotationen
- **Formeln:** LaTeX in `$…$` wie bei matplotlib (z. B. `$\sigma_y$`, `m$^2$`, `$\mathrm{…}$`, `\alpha`), HTML-`<sub>`/`<sup>` und Markdown-Escapes wie `\_` – in Titeln, Achsen, Kategorien, Legende und im Python-Export
- **Projekte:** Daten, Diagramm-Einstellungen und Stil als Projektdatei (`.diagramm`) speichern und später weiterbearbeiten (Strg+S, Strg+O, Speichern unter …); „Neu“ beginnt ein leeres Projekt und behält den Stil
- **Stile:** eigene Stile im Browser oder in einem Ordner speichern, als JSON exportieren/importieren
- **Export:** CSV der geplotteten Daten: die Zeilen der Tabelle nach allen Filtern ohne ausgeblendete Reihen (zum späteren Zusammenführen mehrerer Teilplots mit „+ Anhängen…“) oder die Werte wie gezeichnet (gemittelt, Untergrund abgezogen, normiert, mit Reihennamen); PNG mit DPI-Angabe (150/300/600 dpi), SVG, PDF über Drucken, „Für Word kopieren“ in Originalgröße, Python-Code (pandas, matplotlib, seaborn). In Chrome und Edge fragt „Speichern“ nach Ordner und Dateiname (abschaltbar unter Export → „Speicherort beim Speichern abfragen“); andere Browser legen die Datei im Download-Ordner ab
- **Vorschau:** Werte beim Überfahren, Reihen per Klick auf die Legende aus- und einblenden (abgewählte Reihen fehlen im Export in der Legende; in der Vorschau wahlweise ausgegraut oder ebenfalls weggelassen); eine Reihe, die nicht mehr gebraucht wird, mit 🗑 (links unter Reihen oder rechts bei der Reihe) ganz aus den Daten entfernen, rückgängig über den Hinweis; Titel und Texte per Doppelklick bearbeiten. Strg + Mausrad zoomt auf den Mauszeiger (nie den Browser), verschoben wird mit dem Mausrad (Shift = waagerecht), der mittleren Maustaste oder Leertaste + Ziehen

## Als App installieren (Microsoft Edge)

Der Diagramm-Designer lässt sich als eigenständige App installieren. Danach hat er ein eigenes Fenster und Icon im Startmenü und in der Taskleiste und funktioniert auch offline.

1. Die Online-Version (Link oben) in **Microsoft Edge** öffnen.
2. Rechts in der Adressleiste auf das Symbol **„App verfügbar – Installieren“** klicken
   *oder* Menü **⋯ → Apps → Diese Website als App installieren**.
3. Mit **Installieren** bestätigen. Optional: an Taskleiste/Startmenü anheften.

In Chrome funktioniert es genauso (Menü **⋮ → Streamen, speichern und teilen → Seite als App installieren**).

### Dateien aus dem Explorer öffnen

Die installierte App meldet sich bei Windows als Programm für `.md`, `.markdown`, `.csv`, `.tsv`, `.txt`, `.xlsx`, `.xls` und Projektdateien (`.diagramm`) an:
im Explorer Rechtsklick auf die Datei → **Öffnen mit** → **Diagramm-Designer**. Beim ersten Mal fragt Edge einmalig, ob die App Dateien öffnen darf. Werden mehrere Datendateien markiert und gemeinsam geöffnet, führt die App sie zu einer Tabelle zusammen.

### Deinstallieren

In der App oben rechts **⋯ → App-Einstellungen → Deinstallieren** oder unter `edge://apps`.

> **Warum nicht direkt aus der lokalen Datei?** Browser erlauben die App-Installation nur für Seiten, die über `https://` (oder `http://localhost`) geladen werden, nicht für Dateien, die per Doppelklick geöffnet werden (`file://`). Deshalb wird über GitHub Pages installiert. Nach der Installation läuft die App trotzdem vollständig lokal und offline.

## Ohne Installation nutzen

Den Ordner herunterladen und `PlotTransformer.html` per Doppelklick im Browser öffnen. Alles funktioniert offline. Nur die App-Installation und „Öffnen mit“ sind dann nicht verfügbar. Für `.xlsx`-Dateien muss `vendor/xlsx.full.min.js` neben der HTML-Datei liegen; aus Excel kopierte Zellen funktionieren auch ohne.

## Datenspeicherung

Daten, Diagramm-Einstellungen, Stil und eigene Vorlagen werden nur lokal im Browser (`localStorage`) gespeichert. Die lokale Datei, die Online-Version und die installierte App haben jeweils einen eigenen Speicher. Stile lassen sich über **Stil exportieren/importieren** übertragen.

## Statistik: Hinweise

- Das 95-%-Konfidenzintervall wird mit der t-Verteilung berechnet (Mittelwert ± t₀,₉₇₅ · SE). seaborn nutzt standardmäßig Bootstrap; die Grenzen weichen daher geringfügig ab (bei `samples/gruppen.csv` höchstens 1,7 %). Die Balkenhöhen sind identisch.
- Quartile wie numpy (lineare Interpolation), Whisker bis 1,5 × IQR.
- Histogramm-Klassen nach Freedman–Diaconis wie `numpy.histogram_bin_edges(..., 'fd')`.
- Violin: Kerndichteschätzung mit Gauß-Kern und Scott-Bandbreite wie `scipy.stats.gaussian_kde`, Schnitt 2 Bandbreiten hinter den Daten.

## Eigene Kopie auf GitHub Pages veröffentlichen

1. Repository auf GitHub anlegen und die Dateien hochladen (`git push`).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch `main`, Ordner `/ (root)` → **Save**.
3. Nach ca. einer Minute ist die App unter `https://<GITHUB-NAME>.github.io/<REPO-NAME>/` erreichbar.

Alle Pfade sind relativ, die App funktioniert daher in jedem Unterordner. Wenn Sie Dateien ändern, erhöhen Sie in `sw.js` die Konstante `VERSION`, damit installierte Apps die neue Fassung laden.

## Prüfen

```
python -m http.server 8765
```

Dann `http://localhost:8765/tests.html` öffnen: Parser, Statistik, Annotationen, Projektdatei, Rückgängig, PNG-Export und Excel-Import werden mit festen Erwartungswerten geprüft (OK/FEHLER). Die Vergleichswerte erzeugt `tools/referenzwerte.py` mit numpy, scipy und seaborn.

## Projektstruktur

| Datei | Zweck |
|---|---|
| `PlotTransformer.html` | Die komplette Anwendung |
| `index.html` | Weiterleitung, damit die Startadresse von GitHub Pages funktioniert |
| `manifest.webmanifest` | App-Name, Icons, Dateizuordnungen für die Installation |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `vendor/xlsx.full.min.js` | SheetJS für Excel-Dateien, wird erst beim Öffnen einer Excel-Datei geladen |
| `icons/` | App-Icons (SVG-Quelle und PNGs) |
| `samples/` | Beispieldaten zum Ausprobieren |
| `tests.html` | Automatische Prüfung der Parser- und Statistikfunktionen |
| `tools/` | Python-Skripte für Paletten, Beispieldaten und Referenzwerte |

## Lizenz

Copyright (C) 2026 Tizian Arold

Dieses Programm ist freie Software: Sie können es unter den Bedingungen der [GNU General Public License](LICENSE), Version 3 oder (nach Ihrer Wahl) jeder späteren Version, weitergeben und/oder verändern. Es wird ohne jede Gewährleistung bereitgestellt.

### Verwendete Software

- [SheetJS Community Edition](https://sheetjs.com/) 0.20.3 (`vendor/xlsx.full.min.js`), © SheetJS LLC, [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- Farbpaletten aus [matplotlib](https://matplotlib.org/) (PSF-basierte Lizenz) und [seaborn](https://seaborn.pydata.org/) (BSD-3-Clause)
