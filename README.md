# 🌊 FloodSafe Kerala

**Emergency route safety planning for flood-prone areas of Kerala.**

**Link** 
https://shyleshm-tech.github.io/floodsafe-keralam/


FloodSafe Kerala is a single-page web app that finds up to three distinct real-road routes between two points, scores each one for safety using an **Analytic Hierarchy Process (AHP)** model, and shows the results on an interactive map. A live ambulance animation drives the selected route, and areas affected by the **2018 Kerala floods** are overlaid so you can see which routes pass through them.

> **Status:** academic / research prototype. Flood zones are approximations, not an official hazard map (see [Flood data](#flood-data-assumptions)).

---

## Features

- **Tap-to-plan on the map:** the first tap sets the start, the second sets the destination. Drag the pins to adjust. A third tap starts over.
- **Place search:** search for a start or destination by name, with suggestions.
- **Three distinct routes:** real road alternatives from OSRM. If the router returns fewer than three, the app searches for extra corridors and keeps only routes that are geometrically different.
- **AHP safety ranking:** each route is scored from seven weighted criteria, and the safest route is highlighted.
- **2018 flood overlay:** pulsing flood zones on the map, flooded stretches highlighted along the selected route, and flooded kilometres shown for each route.
- **Live ambulance animation:** a 🚑 with a siren glow follows the selected route with a trail. A live panel shows distance left and ETA, with pause and 1×/2×/4× speed controls. It slows down inside flood zones.
- **Dataset upload:** load your own Excel/CSV road attribute data.
- **iOS-inspired glass UI:** translucent frosted panels, smooth spring-style transitions, responsive layout and reduced-motion support.

---

## Getting started

No build step, no dependencies to install.

1. Download or clone the repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari).
3. Make sure you are online, because the map tiles, routing and search are loaded from the web.

```bash
git clone https://github.com/<your-username>/floodsafe-kerala.git
cd floodsafe-kerala
# open index.html in your browser, or serve it locally:
python3 -m http.server 8000   # then visit http://localhost:8000
```

---

## How to use

1. **Tap the map** to place the start, then tap again to place the destination. You can also type a place name in the search boxes and pick a suggestion.
2. Routes are calculated automatically. You can also press **Find safest route**.
3. **Tap a route card or a route on the map** to send the ambulance along it.
4. Use the chips at the top of the map to hide or show individual routes and the flood zones.
5. Optionally upload a dataset (below) and recalculate.

---

## How scoring works

Each route gets a score from 0 to 1 using the AHP weights, calculated from a 20-response expert survey (geometric-mean aggregation of reciprocal pairwise matrices, consistency ratio **CR = 0.028**).

| Criterion | AHP weight |
|---|---|
| Hospital Accessibility | 24.36% |
| Flooding | 18.51% |
| Road Condition | 14.72% |
| Road Blockages | 13.50% |
| Traffic Congestion | 12.91% |
| Road Width | 8.88% |
| Distance | 7.12% |

**Criterion scoring**

| Criterion | Scoring |
|---|---|
| Distance | Shorter road distance gives a higher score (min–max normalised across routes) |
| Flooding | Low = 1, Medium = 0.5, High = 0 |
| Traffic Congestion | Low = 1, Medium = 0.5, High = 0 |
| Road Condition | Good = 1, Fair = 0.5, Poor = 0 |
| Road Width | Wide = 1, Medium = 0.5, Narrow = 0 |
| Road Blockages | None = 1, Minor = 0.5, Major = 0 |
| Hospital Accessibility | Direct = 1, Moderate = 0.5, Indirect = 0 |

**Safety score** = Σ (weight × criterion score).

---

## Flood data (assumptions)

Real-time flood data isn't available, so flooding is **assumed from the August 2018 Kerala floods**.

- About 21 approximate flood-affected areas (for example Kuttanad, Chengannur, Aluva, Perumbavoor, Chalakudy) are defined in the `FLOOD_2018` array at the top of the script. Each has a centre point, radius and severity (High, Moderate or Low).
- For every route, the app measures how much of it passes through a flood zone:
  - **High:** 15% or more of the route is flooded
  - **Medium:** 3% to under 15%
  - **Low:** under 3%
- This computed level **replaces** the Flooding value from the demo data or an uploaded dataset, so flood exposure directly affects the ranking.

> ⚠️ The zones, radii and severity levels are **approximations based on public reports**, not an official GIS layer. For serious use, replace `FLOOD_2018` with data from the Kerala State Disaster Management Authority (KSDMA) or your own survey data.

---

## Uploading your own dataset

Upload an `.xlsx`, `.xls` or `.csv` file with these columns:

| Route | Flooding | Traffic Congestion | Road Condition | Road Width | Road Blockages | Hospital Accessibility |
|---|---|---|---|---|---|---|

- Values should use the categories listed in the scoring table above.
- Row *n* supplies the qualitative profile for the *n*-th route found. Map geometry and distance always come from the real road network.
- The Flooding column is overridden by the computed 2018 flood exposure.

---

## Tech stack

- **[Leaflet](https://leafletjs.com/) 1.9.4:** interactive map
- **[OpenStreetMap](https://www.openstreetmap.org/):** map tiles (darkened with a CSS filter)
- **[OSRM](https://project-osrm.org/) public demo server:** real road routing and alternatives
- **[Nominatim](https://nominatim.org/):** place search and geocoding (restricted to India)
- **[SheetJS](https://sheetjs.com/):** Excel/CSV parsing
- Plain HTML, CSS and JavaScript in a single file

---

## Project structure

```
floodsafe-kerala/
├── index.html   # the entire app: UI, AHP logic, flood data, routing, animation
└── README.md
```

---

## Limitations

- The OSRM and Nominatim public servers are for light or demo use and are rate-limited. For production, host your own instances or use a commercial provider.
- Flood zones are approximate circles around affected areas, not true inundation boundaries.
- Only the flooding criterion is computed from data. The other qualitative criteria come from the demo profiles or your uploaded dataset.
- The ambulance animation is illustrative. It does not use live traffic or real vehicle positions.
- The app needs an internet connection.

---

## Roadmap ideas


- Load flood layers from KSDMA or GeoJSON instead of circles
- Add live rainfall and river-level data
- Route to the nearest hospital automatically
- Export results as PDF or CSV
- Compute traffic, road width and condition from OSM tags

- Screenshots sample
- 

---

## Developer

**Shylesh M**
B.Tech student

Designed and developed as an academic project on flood-aware emergency route planning for Kerala.

---

## Acknowledgements

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- Routing by the OSRM project
- AHP method after Thomas L. Saaty

---

## License

Add a license of your choice (for example MIT) before publishing. Note that OpenStreetMap, OSRM and Nominatim each have their own usage policies.
