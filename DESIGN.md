# DESIGN.md – Caerulon-Website

Richtung: **dunkles Nachtblau wie die erste Version, aber ohne KI-Effekte.**
Behalten aus der ersten Version: Nachtblau, Akzent #2B7BFF, Logo mit leichtem Leuchten, CAERULON in Sperrschrift, Karten mit blauem Rahmen, Badge-Pille.
Bewusst weggelassen: Verlaufstext, Eck-Klammern an Karten, starker Glow beim Darüberfahren, Riesen-Logo als Wasserzeichen, Emojis als Icons.

## Farben (CSS-Variablen in `index.html`)

| Name | Wert | Rolle |
|---|---|---|
| `--papier` | `#050d1a` | Seitenhintergrund, ein leichter blauer Lichtschein oben rechts |
| `--flaeche` | `#0a1a2e` | Formularfelder, Handy-Menü |
| `--akzent` | `#2B7BFF` | Knöpfe, Links, Nummern |
| `--hell` | Akzent + Hellblau | Überschriften h2/h3 |
| `--linie` | Akzent 30 % | Rahmen, Trennlinien |
| `--tinte` | `#e8f2fc` | Text |
| `--grau` | `#a3bad2` | Nebentext |
| `--gruen` | `#4fd6c0` | Status „geht schon“, „aktuell“ |

## Schrift

- **IBM Plex Sans** (400, 600) für alles. Liegt in `fonts/`, keine fremden Server (wichtig für den Datenschutztext).
- **IBM Plex Mono** (400, 500) nur für kleine Beschriftungen: Version, Stufe, Dateityp, Nummern 01/02/03.
- Größen: h1 2,1–3,5rem (600, eng), h2 1,4–1,85rem, h3 1,05rem, Text 17px / 1,6, Beschriftung 0,78rem Mono in Großbuchstaben.
- Zeilen höchstens ca. 68 Zeichen.

## Abstände und Form

- Inhalt max. 1120px, Rand 24px (Handy 18px).
- Abschnitte: h2 mit 2,6em Abstand oben.
- Radius 12px für Karten, 10px für Knöpfe und Felder. Nur der Haupt-Knopf und das Video haben einen leichten blauen Schein.

## Bausteine

- **Knopf**: blau gefüllt = Hauptaktion (pro Bereich nur einer). Zweitaktion = blauer Rahmen, transparent.
- **Karte** (`.hud`): leicht blau getönt, blauer Rahmen. **Liste** (`.liste`, `.dl`): Zeilen mit Trennlinie, für „Was heute geht“ und Downloads.
- **Schritte**: Nummer in Mono (01, 02, 03) über der Überschrift.
- **Navigation**: aktive Seite mit Strich darunter; am Handy Knopf „Menü“.
- **Video**: dunkler Rahmen mit Vorschaubild (`poster.jpg`) und Beschriftung in Mono.

## Bilder

Keine Stock-Bilder, keine Emojis. Echte Bilder aus dem Projekt (Logo, Demo-Video, später Screenshots der App).
