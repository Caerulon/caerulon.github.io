# DESIGN.md – Caerulon-Website

Richtung: **Werkstatt statt Raumschiff.** Heller Papier-Hintergrund, schwarze Linien, eine blaue Akzentfarbe.
Wirkt wie ein ehrliches Technik-Projekt (HTL), nicht wie eine generierte KI-Landingpage.
Bewusst weggelassen: dunkler Verlauf mit Leuchten, Glow-Schatten, Verlaufstext, Pillen-Badges, gleiche Karten in Dreierreihen, Emojis als Icons.

## Farben (CSS-Variablen in `index.html`)

| Name | Wert | Rolle |
|---|---|---|
| `--papier` | `#f4f2ec` | Seitenhintergrund |
| `--flaeche` | `#fbfaf7` | Formularfelder |
| `--linie` | `#d8d3c7` | leise Trennlinien |
| `--linie-stark` | `#16181d` | Linie über Listen, Rahmen von Zweit-Knöpfen |
| `--tinte` | `#16181d` | Text und Überschriften |
| `--grau` | `#565b63` | Nebentext (6,3:1 auf Papier) |
| `--akzent` | `#1c5bd6` | nur Haupt-Knöpfe und Links (5,6:1 mit Weiß) |
| `--gruen` | `#0b7a6e` | Status: „geht schon“, „aktuell“ |
| `--nacht` | `#11151c` | Rahmen ums Video |

Eine Akzentfarbe, nicht mehr. Kein Dunkelmodus.

## Schrift

- **IBM Plex Sans** (400, 600) für alles. Liegt in `fonts/`, keine fremden Server (wichtig für den Datenschutztext).
- **IBM Plex Mono** (400, 500) nur für kleine Beschriftungen: Version, Stufe, Dateityp, Nummern 01/02/03.
- Größen: h1 2,1–3,5rem (600, eng), h2 1,4–1,85rem, h3 1,05rem, Text 17px / 1,6, Beschriftung 0,78rem Mono in Großbuchstaben.
- Zeilen höchstens ca. 68 Zeichen.

## Abstände und Form

- Inhalt max. 1120px, Rand 24px (Handy 18px).
- Abschnitte: h2 mit 2,6em Abstand oben.
- Radius überall 4px. Keine Schatten.

## Bausteine

- **Knopf**: blau gefüllt = Hauptaktion (pro Bereich nur einer). Zweitaktion = schwarzer Rahmen, beim Darüberfahren schwarz gefüllt.
- **Liste statt Karte**: Punkte bekommen eine Linie oben, keinen Kasten (`.hud`, `.liste`, `.dl`).
- **Schritte**: Nummer in Mono (01, 02, 03) über der Überschrift.
- **Navigation**: aktive Seite mit Strich darunter; am Handy Knopf „Menü“.
- **Video**: dunkler Rahmen mit Vorschaubild (`poster.jpg`) und Beschriftung in Mono.

## Bilder

Keine Stock-Bilder, keine Emojis. Echte Bilder aus dem Projekt (Logo, Demo-Video, später Screenshots der App).
