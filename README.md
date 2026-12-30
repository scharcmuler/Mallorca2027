# Mallorca 2027

Interaktive Reisekarte mit Tagesrouten, Höhenprofil und Fotos. Läuft über GitHub Pages.

## Plan ändern

Alles Inhaltliche steht in `plan.json`: Tage, Uhrzeiten, Texte, Stopps und Hinweise. Nach dem Speichern zeichnet die Seite Strecke und Höhenprofil selbst neu.

Wichtige Felder eines Stopps:

- `zeit`, `titel`, `text`: Inhalt in der Liste
- `kurz`: kurzer Name auf der Karte
- `pos`: `[Breite, Länge]`, zum Beispiel per Rechtsklick aus Google Maps
- `weg`: Punkt auf der Straße, falls die Route sonst einen Umweg macht. `false` lässt den Stopp bei der Route aus
- `bild`: Dateiname wie `"bilder/neu.jpg"` oder ein Block mit Fotonachweis

Ein Tag mit `"modus": "rad"` zeigt die Anfahrt zum ersten Stopp gestrichelt und danach die Radstrecke.

## Dateien

- `index.html`: die Seite
- `plan.json`: der Reiseplan
- `routen.json`: vorberechnete Strecken, damit die Karte sofort etwas zeigt
- `bilder/`: Fotos von Wikimedia Commons, zugeschnitten, Nachweise in `plan.json` und auf der Seite
- `karte/`: Reservebilder, falls der Kartenserver nicht erreichbar ist

Kartendaten © OpenStreetMap, Karte: OpenFreeMap und OpenMapTiles, Gelände: Mapzen/AWS Terrain Tiles, Routen: OSRM.
