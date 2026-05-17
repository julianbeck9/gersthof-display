# Gersthof Öffis Live-Display

Retro-Subway-Display für Tram 40 und Tram 41 an der Haltestelle **Gersthof** (18. Bezirk Wien). Gedacht als permanente Wand-Anzeige auf einem alten iPhone.

## Stationen

| Linie | Haltestelle | Richtung | RBL |
|---|---|---|---|
| 40 | Gersthof | Schottentor | 143 |
| 40 | Gersthof | Herbeckstraße | 193 |
| 41 | Gersthof | Schottentor | 143 |
| 41 | Gersthof | Pötzleinsdorf | 193 |

## Installation auf dem iPhone

1. URL in **Safari** öffnen (siehe GitHub Pages)
2. Teilen → **„Zum Home-Bildschirm"**
3. iPhone in Landscape an die Wand → Icon antippen → läuft im Fullscreen

## Tech

Single-file HTML, Doto Variable Font für die LED-Optik, Datenquelle [Wiener Linien OGD Echtzeit-Monitor](https://www.wienerlinien.at/ogd_realtime/monitor). Auto-Refresh alle 15s, Wake-Lock-API gegen Display-Sleep.

Auto-Deploy via GitHub Pages auf `main`.
