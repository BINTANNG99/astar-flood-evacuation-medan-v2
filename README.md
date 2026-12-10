# Medan Flood Evacuation Route Optimization
### A* Algorithm + Sentinel-1 SAR Integration

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OSMnx](https://img.shields.io/badge/OSMnx-2.1.0-green)
![NetworkX](https://img.shields.io/badge/NetworkX-3.6.1-orange)
![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-Sentinel--1-red)
![Folium](https://img.shields.io/badge/Folium-Map-lightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Overview

This project implements a **graph-based evacuation routing system** for flood disasters in **Medan, North Sumatra, Indonesia** — one of the most flood-prone cities in the country with 112 recorded flood events in 2023 alone.

The system calculates optimal evacuation routes from flood-affected areas to the nearest emergency shelters, dynamically avoiding submerged roads. It integrates two flood data sources:

- **Tahap 1**: Historical flood simulation based on news data (2020–2025)
- **Tahap 2**: Real satellite imagery from **Sentinel-1 SAR** (November 2025 flood event)

The November 2025 Medan flood displaced **85,591 residents** from **514 flood points** — this project directly addresses that crisis with a computational solution.

---

## The Problem

Every major flood in Medan reveals the same critical failures:

- Road networks collapse with no clear alternative routes
- Emergency teams cannot reach victims due to blocked access
- Communication signals cut off in areas like Medan Marelan and Labuhan
- No automated system exists to calculate safe evacuation paths in real time

This project proposes a data-driven solution using the **A* pathfinding algorithm** combined with real SAR satellite data to identify and route around flooded roads.

---

## Key Features

- **Real Road Network**: 42,678 nodes and 99,720 edges from OpenStreetMap via OSMnx
- **Three Flood Scenarios**: Light (3 points), Moderate (5 points), Severe (8 points)
- **SAR Integration**: Real flood detection from Sentinel-1 GRD imagery (Nov 25-30, 2025)
- **BFS Zone-Exit Logic**: Victims trapped inside flood zones are routed to the nearest safe node before A* is applied
- **Multi-Shelter Routing**: Each origin is matched to the nearest reachable shelter out of 5 options
- **Interactive Map**: Folium-based HTML maps with flood zones, shelters, and computed routes
- **Haversine Heuristic**: Geographically accurate distance estimation for A*

---

## Algorithm

The core pathfinding uses the **A* Search Algorithm**:

```
f(n) = g(n) + h(n)

g(n) = actual distance traveled from origin (meters)
h(n) = Haversine distance estimate to goal (meters)
```

Flood constraints are applied by removing edges where both connecting nodes fall within a flood zone radius. This preserves escape routes leading out of flooded areas.

For victims whose starting node is fully surrounded by blocked edges, a **BFS (Breadth-First Search)** finds the nearest safe exit node before A* is executed.

---

## Project Structure

```
astar-flood-evacuation-medan-v2/
|
├── notebooks/
│   └── astar_evacuation_medan.ipynb     <- main notebook (Tahap 1 + Tahap 2)
|
├── outputs/
│   ├── maps/
│   │   ├── peta_evakuasi_medan.html     <- interactive map (manual simulation)
│   │   └── peta_evakuasi_sar_medan.html <- interactive map (SAR-based)
│   ├── data/
│   │   ├── hasil_simulasi.json          <- results Tahap 1 (all scenarios)
│   │   ├── hasil_simulasi.txt           <- summary Tahap 1
│   │   ├── hasil_sar.json               <- results Tahap 2 (SAR-based)
│   │   └── perbandingan_manual_vs_sar.txt <- comparison report
|
├── docs/
│   └── metodologi_astar_evakuasi_medan.md  <- full technical methodology
|
└── README.md
```

---

## Data Sources

| Data | Source | Description |
|---|---|---|
| Road network | OpenStreetMap via OSMnx | 42,678 nodes, 99,720 edges |
| Flood simulation | News data 2020-2025 | 8 historical flood epicenters |
| SAR imagery | Sentinel-1 GRD, Copernicus | Band VV, Nov 25-30 2025 |
| Flood detection | Google Earth Engine | Threshold VV < -15 dB |
| Shelter locations | Manual (BPBD Medan) | 5 emergency posts |

---

## Flood Points (Historical, 2020-2025)

| No | Location | Coordinates |
|---|---|---|
| 1 | Kampung Lalang - Medan Sunggal | (3.5789, 98.6432) |
| 2 | Brigjend Katamso - Medan Maimun | (3.5953, 98.6789) |
| 3 | Gaperta Ujung - Medan Helvetia | (3.5612, 98.6521) |
| 4 | Jalan Pancing - Medan Tembung | (3.5701, 98.7234) |
| 5 | Medan Marelan - Kawasan Utara | (3.5234, 98.6678) |
| 6 | Terminal Amplas - Medan Amplas | (3.6312, 98.7012) |
| 7 | Sei Mati - Medan Maimun | (3.5987, 98.6812) |
| 8 | Tanjung Mulia - Medan Deli | (3.5478, 98.7123) |

---

## Emergency Shelters

| No | Name | Coordinates |
|---|---|---|
| 1 | Kantor Camat Medan Helvetia | (3.5598, 98.6489) |
| 2 | RSU Adam Malik | (3.5667, 98.6789) |
| 3 | Kantor Camat Medan Sunggal | (3.5812, 98.6401) |
| 4 | Masjid Raya Al-Mashun | (3.5756, 98.6803) |
| 5 | Kantor Camat Medan Maimun | (3.5934, 98.6756) |

---

## Results

### Tahap 1 — Manual Flood Simulation

| Scenario | Active Points | Success Rate | Avg Distance | Blocked Edges |
|---|---|---|---|---|
| A - Light | 3 | 7/8 (87.5%) | 4.79 km | 302 |
| B - Moderate | 5 | 7/8 (87.5%) | 4.80 km | 529 |
| C - Severe | 8 | 7/8 (87.5%) | 5.04 km | 775 |

### Tahap 2 — Sentinel-1 SAR (Real Data, November 2025)

| Data Source | Flood Points | Success Rate | Avg Distance | Blocked Edges |
|---|---|---|---|---|
| SAR Sentinel-1 | 126 SAR samples | 8/8 (100%) | 4.06 km | 1,204 |

### Key Finding

The **Brigjend Katamso** area (Medan Maimun) was isolated in all manual scenarios but successfully routed using SAR data — confirming that real satellite data produces more accurate flood boundaries than manual simulation. SAR-based routing achieved **100% success rate** with a **19% shorter average distance**.

---

## How to Run

### 1. Open in Google Colab

Click the badge or open `notebooks/astar_evacuation_medan.ipynb` directly in Google Colab.

### 2. Install Dependencies

```python
!pip install osmnx folium networkx earthengine-api geemap -q
```

### 3. Authenticate Google Earth Engine

```python
import ee
ee.Authenticate()
ee.Initialize(project='your-gee-project-id')
```

### 4. Run All Cells Sequentially

The notebook is divided into two parts:
- **Tahap 1** (cells 1-10): Manual flood simulation with A*
- **Tahap 2** (cells 11-17): Sentinel-1 SAR integration

### 5. View Output Maps

Open the generated HTML files in any browser:
- `outputs/maps/peta_evakuasi_medan.html` — manual simulation
- `outputs/maps/peta_evakuasi_sar_medan.html` — SAR-based routing

---

## Tech Stack

| Library | Version | Purpose |
|---|---|---|
| Python | 3.x | Core language |
| OSMnx | 2.1.0 | Road network download and processing |
| NetworkX | 3.6.1 | A* pathfinding implementation |
| Folium | latest | Interactive map visualization |
| Google Earth Engine | latest | Sentinel-1 SAR access |
| geemap | latest | GEE-Python bridge |
| NumPy | latest | Numerical computation |

---

## Roadmap

- [x] Tahap 1: A* routing with manual flood simulation
- [x] Tahap 2: Sentinel-1 SAR real flood data integration
- [ ] Tahap 3: Streamlit web application dashboard
- [ ] Tahap 4: ML-based flood prediction (BMKG rainfall data)
- [ ] Tahap 5: Optimal shelter placement using K-Means clustering
- [ ] Tahap 6: Academic publication

---

## References

- Hart, P.E., Nilsson, N.J., Raphael, B. (1968). *A Formal Basis for the Heuristic Determination of Minimum Cost Paths*. IEEE Transactions on Systems Science and Cybernetics.
- Boeing, G. (2017). *OSMnx: New Methods for Acquiring, Constructing, Analyzing Urban Street Networks*. Computers, Environment and Urban Systems.
- BNPB Indonesia. Data kejadian banjir nasional 2023.
- Portal resmi Pemko Medan. Data banjir & posko evakuasi November 2025.
- Copernicus/ESA. Sentinel-1 SAR GRD imagery.

---

## Author

**Bintang Hutagalung**
Founder, MINDBYTE — End-to-End AI Development
- GitHub: [BINTANNG99](https://github.com/BINTANNG99)
- LinkedIn: [bintang-hutagalung](https://linkedin.com/in/bintang-hutagalung)
- Email: bintanghutagalung232@gmail.com

---

## License

This project is licensed under the MIT License.

## Merged experiments

Related experiments from earlier repositories were consolidated here. Each is preserved with its full commit history on its own branch:

- [`merged/astar-flood-evacuation-medan`](https://github.com/BINTANNG99/astar-flood-evacuation-medan-v2/tree/merged/astar-flood-evacuation-medan), formerly `BINTANNG99/astar-flood-evacuation-medan`
