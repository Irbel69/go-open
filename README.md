# Go Open

A route planner that computes its routes from scratch. Go Open downloads the street network around your trip from OpenStreetMap, builds the graph in the browser and runs **Dijkstra** or **A\*** on it, animating every node the algorithm explores.

I built it in 2022 as my final project for *2º de Bachillerato* (the last year of high school in Spain). The goal was to show how a navigation app actually finds a path, without any routing engine behind it.

**[Live demo →](https://irbel69.github.io/go-open/src/)**

> [!NOTE]
> **A word about the code.** I wrote this in 2022, when I was still in high school, and it reads like it: global variables everywhere, a lot of duplication, leftover debug logs and a couple of real bugs (see [Known limitations](#known-limitations)). I know there are better ways to do almost all of it now. I'm keeping the code as it was on purpose, as a snapshot of what I was able to build back then, rather than rewriting it.

![Dijkstra exploring the streets around Trafalgar Square](docs/screenshots/dijkstra-result.jpg)

---

## Features

- **Two pathfinding algorithms, implemented by hand:** Dijkstra and A\* with a configurable heuristic weight.
- **Animated search:** explored edges are drawn in orange as the algorithm visits them, and the final route in blue.
- **Real map data:** the road network is fetched on demand from the [Overpass API](https://overpass-api.de/), so it works anywhere OpenStreetMap has coverage.
- **Car, walking and bike profiles:** walking and cycling skip motorways and trunk roads; car and bike follow one-way streets.
- **Location search** with autocomplete (Nominatim, through `leaflet-geosearch`).
- **Geolocation:** your current position becomes the starting point automatically.
- **8 map styles:** OpenStreetMap, Google Streets / Hybrid / Satellite / Terrain / Traffic, Esri imagery and a dark theme.
- Runs as an **Electron desktop app** or as a plain web page.

## Screenshots

| Home | Location search |
| :---: | :---: |
| ![Home screen](docs/screenshots/home.jpg) | ![Search results](docs/screenshots/search.jpg) |

| Route planner | Map styles |
| :---: | :---: |
| ![Route planning panel](docs/screenshots/route-form.jpg) | ![Map style picker](docs/screenshots/map-styles.jpg) |

### Dijkstra vs A\*

The same walk, from Trafalgar Square to the Strand, with both algorithms. The blue rectangle is the area downloaded from Overpass.

| Dijkstra (in progress) | Dijkstra (finished) | A\* (heuristic ×2) |
| :---: | :---: | :---: |
| ![Dijkstra exploring](docs/screenshots/dijkstra-exploring.jpg) | ![Dijkstra result](docs/screenshots/dijkstra-result.jpg) | ![A* result](docs/screenshots/astar-result.jpg) |

Dijkstra spreads out evenly in every direction until it reaches the destination. A\* is pulled towards the goal by its heuristic and visits only a handful of nodes.

## How it works

```
 start + destination
        │
        ▼
 1. Bounding box      ── a box around both points with a margin (2 km minimum,
        │                aspect ratio capped at 3:1, margin capped at 0.5°)
        ▼
 2. Overpass query    ── every `way[highway]` inside the box, filtered by vehicle
        │
        ▼
 3. Graph building    ── nodes → {lat, lon, neighbours}; consecutive nodes of a
        │                way are connected; one-way tags respected for car/bike
        ▼
 4. Snapping          ── start and destination snap to the closest graph node
        │                (Haversine distance)
        ▼
 5. Search            ── Dijkstra or A*, edge weight = Haversine distance in km
        │
        ▼
 6. Drawing           ── explored edges in orange, final path in blue
```

### The algorithms

- **Dijkstra** (`src/scripts/algorithms/dijkstra.js`) always expands the unvisited node with the lowest accumulated cost.
- **A\*** (`src/scripts/algorithms/aStar.js`) ranks nodes by `g(n) + w · h(n)`, where `g` is the distance travelled so far, `h` is the straight-line distance to the goal and `w` is the *heuristic* field in the form (default `2`). With `w = 1` it is classic A\*, which explores far fewer nodes than Dijkstra. With `w > 1` it becomes *weighted A\**: much faster, but the route may be longer than the optimum.

If the search runs out of nodes (the destination is not reachable inside the downloaded box), A\* enlarges the box and downloads the area again.

## Tech stack

| | |
| --- | --- |
| App shell | [Electron](https://www.electronjs.org/) 19 + Electron Forge |
| Map | [Leaflet](https://leafletjs.com/) 1.8 |
| Search | [leaflet-geosearch](https://github.com/smeijer/leaflet-geosearch) (Nominatim) |
| Road data | [Overpass API](https://overpass-api.de/) |
| Reverse geocoding | [Nominatim](https://nominatim.org/) |
| UI | Vanilla HTML / CSS / JavaScript, Font Awesome icons |

## Getting started

### Web

The app is static, so any web server works:

```bash
git clone https://github.com/Irbel69/go-open.git
cd go-open/src
python -m http.server 8000
# open http://localhost:8000
```

### Desktop (Electron)

```bash
npm install
npm start          # run in development
npm run make       # build installers (Squirrel on Windows, zip on macOS, deb/rpm on Linux)
```

## Usage

1. Click the **route button** (bottom right).
2. Choose a vehicle: car, walking or bike.
3. Set the start and destination: click the pin icon on a field, then click on the map. If you allow geolocation, the start is filled in for you.
4. Pick an algorithm and, for A\*, a heuristic weight (empty means `2`).
5. Leave **Display animated process** on to watch the search, and press **Calculate**.

## Project structure

```
src/
├── index.html                  # UI layout
├── index.css                   # styles
├── index.js                    # Electron main process
├── preload.js                  # Electron preload
├── img/                        # map style thumbnails, location icon
└── scripts/
    ├── map.js                  # Leaflet map + tile providers
    ├── searchEngine.js         # search bar & autocomplete
    ├── geolocationController.js
    ├── formController.js       # route form, validation, reverse geocoding
    ├── routePlanning.js        # panel & vehicle buttons
    ├── buildRequest.js         # bounding box + Overpass query
    ├── route.js                # download → graph → snapping → algorithm
    ├── algorithms/
    │   ├── dijkstra.js
    │   └── aStar.js
    ├── auxiliarMethods.js      # Haversine distance, sleep
    ├── notificationController.js
    ├── configPanel.js          # map style panel
    ├── zoomControl.js
    └── path.js                 # (unused) street-name directions
```

## Known limitations

This was a high school project and it shows in places:

- In both algorithms the edge relaxation check is inverted (a node's cost is overwritten when the new cost is *higher*), so routes are not guaranteed to be the shortest.
- The priority queue is a linear scan over every open node, so each step costs O(n). Long routes (several km) get slow.
- Snapping to the nearest node is also a linear scan.
- The **train** profile and the **DFS / BFS** options exist in the UI but are not implemented.
- Directions by street name (`path.js`) were started and then switched off.
- The app depends on public services (Overpass, Nominatim, tile servers) that rate-limit requests. If one is busy, a route can fail or take a while to load.
- Electron opens DevTools on startup.

## License

MIT, as declared in `package.json`.

## Credits

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
