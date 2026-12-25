# Hyrox Timer

Intervall Timer für Hyrox Training in einer einzigen HTML Datei, ohne Build und ohne Abhängigkeiten.

## Funktionen

- Generator: Geräte und Übungen für heute auswählen, Fokus (Stabi, Hyrox Kraft, Mix) und Dauer (30, 45, 60 Minuten) wählen, das Workout wird automatisch zusammengestellt
- Sechs fertige 60 Minuten Einheiten, mit und ohne Laufen
- Eigene Timer aus Intervall und EMOM Blöcken, Übungen wechseln automatisch pro Runde
- Farbe je Phase (Lauf, Station, Pause, Locker), Countdown Töne, Sprachansage
- Distanzangabe für Laufabschnitte passend zur Ziel Pace
- Eigene Timer und Einstellungen liegen im localStorage des Browsers

## Nutzung

`index.html` im Browser öffnen oder über GitHub Pages ausliefern (Settings, Pages, Branch `main`, Ordner `/`).

Das Display muss an bleiben, bei gesperrtem Handy stoppen Ton und Ansage.

## Version

Die App zeigt unten ihre Version und prüft über `version.json`, ob eine neuere online ist. Bei jeder Änderung `APP_VERSION` und `APP_DATE` in `index.html` sowie `version.json` gemeinsam erhöhen.
