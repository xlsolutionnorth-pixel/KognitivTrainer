# KognitivTrainer

Android-App mit **3000 Aufgaben** zum Trainieren von Kopf und Reaktion – komplett offline, alle Ergebnisse bleiben auf dem Handy.

## Download

Die fertige APK wird bei jeder Änderung automatisch von GitHub gebaut:

**https://github.com/xlsolutionnorth-pixel/KognitivTrainer/releases/latest/download/KognitivTrainer.apk**

Auf dem Handy öffnen, herunterladen und installieren (beim ersten Mal „Installation aus unbekannten Quellen“ erlauben).

## Inhalt

| Bereich | Anzahl | Aufgaben |
|---|---|---|
| 🧮 Rechnen & Logik | 500 | Kopfrechnen, Prozent, Brüche, Gleichungen, Zahlenreihen, Logik, Textaufgaben, Potenzen & Wurzeln, Einheiten, Durchschnitt, Römische Zahlen, Teilbarkeit |
| 📐 Geometrie & Raum | 500 | Fläche & Umfang, Winkel, Pythagoras, Körper, mentale Rotation, Spiegelbilder, Koordinaten, Maßstab, Symmetrie |
| 🧠 Gedächtnis & Aufmerksamkeit | 500 | Zahlen merken (vor-/rückwärts), Farbfolgen, Wörter, Positionen, Stroop, „Finde das Andere“, Symbole zählen, N-Back |
| ⚡ Reaktion & Tempo | 500 | Reaktionstest, Go/No-Go, Pfeil-Richtung (Flanker), schneller Vergleich, Schulte-Tabelle, Ziele treffen, Rechen-Sprint |
| 🌍 Allgemeinwissen | 1000 | Mathematik, Physik, Chemie, Geografie, Hauptstädte, Flaggen, Landkarten, Astronomie, Biologie & Mensch, Technik, Erde & Klima, Geschichte, Kultur, Sport, Sprache, Alltag |

Jede Aufgabe hat eine Stufe (leicht / mittel / schwer) und eine Erklärung, die nach dem Lösen angezeigt wird.

## Funktionen

- **Tägliches Training**: jeden Tag 10 Aufgaben aus allen Bereichen, mit Serie (🔥)
- **Pro Bereich zwei Zufallsknöpfe**: „Zufall endlos“ (alle Aufgaben, gemischte Arten und Stufen, nie dieselbe direkt hintereinander) und „Offene zufällig“ (noch nie gemachte und zuletzt falsch gelöste Aufgaben, bis alle zuletzt richtig sind)
- **Zufallsmix** und **Schwächen üben** (zuletzt falsch gelöste Aufgaben)
- **Zeitlimit** bei Wissensaufgaben (abschaltbar)
- **Statistik**: gelöste Aufgaben, Trefferquote, beste Reaktionszeit, letzte 14 Tage, Stärken und Schwächen

## Technik

- `www/index.html` – die ganze App (HTML/CSS/JavaScript)
- `www/tasks.js` – alle Aufgaben, erzeugt von `tools/generate_tasks.py`
- `tools/wissen/*.txt` – die Allgemeinwissensfragen (`v2_*.txt` = Erweiterung 2, `laender2.txt` = weitere Länder) (eine Zeile pro Frage: Stufe|Thema|Frage|richtig|falsch|falsch|falsch|Erklärung)
- `www/flags/`, `www/worldmap.js` – Flaggen (flag-icons, MIT) und Weltkarte (@svg-maps/world, CC BY 4.0)
- Capacitor macht daraus eine Android-App; `.github/workflows/build-apk.yml` baut die APK und veröffentlicht sie als Release.

Aufgaben ändern oder erweitern: `tools/generate_tasks.py` anpassen und hochladen – der Build erzeugt die Aufgaben neu.

## Aufgabennummern

Intern sind die Aufgaben 1–1000 der Grundstock, ab 1001 folgt Erweiterung 2, ab 2501 Erweiterung 3. Diese internen Nummern ändern sich nie, damit der gespeicherte Fortschritt erhalten bleibt. In der App wird pro Bereich fortlaufend von 1 bis 500 (bzw. 1000) gezählt.
