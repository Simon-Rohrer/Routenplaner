# Routenplaner – PaketPilot Kostenplaner

**Live-Demo:** https://simon-rohrer.github.io/Routenplaner/

Ein Kostenplaner für Lieferfahrten, der direkt im Browser läuft: Route planen, Pakete erfassen, passendes Fahrzeug wählen und sehen, was die Fahrt wirklich kostet.
Entstanden als Schulprojekt im 2. Ausbildungsjahr zum Thema *KI in der Logistik*.

*English:* A browser-based delivery cost planner. Enter up to 8 stops, let a nearest-neighbor heuristic order them, get real road routes on a map, filter vehicles by package size and weight, and compare trip costs. Built as a vocational-school project on AI in logistics.

## Funktionen

- **Route planen:** Startort und bis zu 8 Lieferorte mit Adressvorschlägen eingeben. Eine Nearest-Neighbor-Heuristik sortiert die Stopps und zeigt die gesparten Kilometer an.
- **Karte:** Straßenroute auf einer Leaflet/OpenStreetMap-Karte (Routing über OSRM).
- **Paket erfassen:** Maße, Gewicht und Anzahl bestimmen, welche Fahrzeuge die Ladung überhaupt transportieren können.
- **Fahrzeug wählen:** automatische Empfehlung oder eigene Auswahl, jeweils mit Kostenvergleich.
- **BWL-Auswertung:** Kosten und Nutzen pro Fahrt, dazu ein Fahrtenverlauf mit CSV-Export.

## Starten

**Ohne Installation:** die [Live-Demo](https://simon-rohrer.github.io/Routenplaner/) öffnen. Im Demo-Modus werden Fahrten im Browser gespeichert.

**Lokal mit CSV-Speicherung** (Python 3.9 oder neuer):

```bash
python3 server.py
```

Danach http://127.0.0.1:5500/index.html öffnen. Im Live-Modus werden Fahrten zusätzlich in `CSV/Fahrtenverlauf.csv` geschrieben.

## Projektstruktur

| Pfad | Inhalt |
|------|--------|
| `index.html` | Oberfläche |
| `css/` | Design |
| `js/routenplaner.js` | Routenberechnung, Heuristik, Kosten |
| `server.py` | kleiner Python-Server mit CSV-API |
| `CSV/` | Fahrer, Fahrzeuge, Pakete, Fahrtenverlauf |
| `dokumentation/` | Aufgabenstellung und Projektprotokoll |

## Mitmachen

Issues und Pull Requests sind willkommen. Für größere Änderungen bitte zuerst ein Issue eröffnen.

## Lizenz

[MIT](LICENSE)
