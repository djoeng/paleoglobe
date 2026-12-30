# Paleo Globe — Interactive 3D Paleontology WebGIS

**Paleo Globe** is a lightweight, browser-based 3D WebGIS for exploring the global distribution of fossils across deep geological time. It connects directly to the **Paleobiology Database (PBDB)** and **GPlates Web Service** so researchers, students, and enthusiasts can inspect fossil localities on both the modern Earth and reconstructed paleogeographies (0–540 Ma).

## Key Features
- **Dual Coordinate Modes (Modern & Paleo):** Toggle between present-day discovery coordinates and plate-tectonic reconstructions with ancient coastlines using the **PALEOMAP** model (C.R. Scotese) via GPlates.
- **Dynamic Point Clustering:** Powered by `Supercluster`, dense fossil localities automatically group at global scales and split smoothly as you zoom in—with adjustable clustering sensitivity and a one-click *Split Cluster* action.
- **Flexible PBDB Querying:** Filter up to 5,000 occurrences per query by scientific taxon name, geological period (Cambrian–Quaternary), and cascading **Continent → Country** regions, or jump right in with **Quick Explore** presets.
- **Interactive Locality Inspector:** Click any point or cluster to inspect occurrence counts, unique taxa, age spans (Ma), taxonomic group filters, stratigraphic formations, depositional environments, lithology tags, PhyloPic silhouettes, and direct links to PBDB collections and references.
- **WebGIS Map Tools & Export:** Switch between NASA Blue Marble, Earth at Night, and Minimal Dark basemaps, toggle coordinate graticules and auto-rotation, and export filtered datasets as **GeoJSON** or **CSV**.

## Data Sources & Attribution
- **Fossil Occurrences:** [Paleobiology Database (PBDB)](https://paleobiodb.org/) API v1.2 (CC BY 4.0)
- **Paleogeographic Reconstruction:** [GPlates Web Service](https://gws.gplates.org/) — PALEOMAP model (C.R. Scotese)
- **Taxon Silhouettes:** [PhyloPic](https://www.phylopic.org/) (via PBDB)
- **Globe Imagery:** NASA Visible Earth (Blue Marble & Black Marble) via [Globe.gl](https://globe.gl/)

## Tech Stack
- Pure client-side **HTML / CSS / JavaScript** (no backend required)
- [Globe.gl](https://globe.gl/) & Three.js for 3D WebGL globe rendering
- [Supercluster](https://github.com/mapbox/supercluster) for spatial point clustering