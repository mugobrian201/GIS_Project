# 🗺️ Geospatial Data Analysis: NYC Accessibility Index

A geospatial analysis project that builds an **Urban Access Index** for New York City — a single score, calculated for every neighbourhood (and every city block, using a hexagonal grid), that measures how well-served an area is by schools, subway stations, bike infrastructure, and parks.

## 📖 Overview

Geospatial data analysis is data analysis where *"where"* is a key variable — it uses location-aware data to find patterns, measure relationships, and answer spatial questions.

This project answers a simple question: **which parts of NYC have the best access to public infrastructure, and which are underserved?**

It does this twice, at two different levels of detail:

1. **Neighbourhood-level analysis** — scores each of NYC's official neighbourhoods.
2. **Hexagonal grid analysis** — scores uniform hexagonal cells (using Uber's H3 system) across the city, giving a fairer, more granular comparison than irregularly-shaped neighbourhoods allow.

Both approaches produce an interactive choropleth (colour-coded) map as the final output.

## 🗂️ Datasets Used

| Dataset | Format | Geometry | Purpose |
|---|---|---|---|
| `SchoolPoints_APS_2024_08_28.shp` | Shapefile | Point | Every public school in NYC — proxy for *educational access* |
| `nyc_subway_entrances.shp` | Shapefile | Point | Every subway entrance/exit across the five boroughs — proxy for *public transit access* |
| `New York City Bike Routes_20241223.geojson` | GeoJSON | LineString | Every official bike lane, protected path, and shared route — proxy for *active transport quality* |
| `Custom NYC Neighborhoods` (fetched from GitHub) | GeoJSON | Polygon | Neighbourhood boundaries — the primary analysis unit for neighbourhood-level scoring |
| `Parks Properties_20241223.geojson` | GeoJSON | Polygon | Every NYC Parks property, from pocket parks to Central Park — proxy for *green-space access* |

## ⚙️ Methodology

```
├── Load & reproject all datasets to EPSG:3857 (metres)
│
├── Neighbourhood Analysis
│      ├── Spatial intersection — count/measure features inside each polygon
│      ├── Min-Max Normalisation — scale every metric to 0–1
│      ├── Spatial Smoothing — average each neighbourhood's score with its touching neighbours
│      └── Composite Index Score → choropleth map
│
└── H3 Hexagonal Grid Analysis
       ├── Polyfill neighbourhoods with resolution-9 hexagons (~0.1 km² each)
       ├── Buffer-based access analysis (1,600 m for schools/subway/bike paths, 800 m for parks)
       ├── Min-Max Normalisation
       ├── H3 k-ring Spatial Smoothing (k = 2 ring) — average each hexagon with its neighbours
       └── Composite Index Score → choropleth map
```

### Step-by-step

1. **Load the data** — `geopandas.read_file()` reads shapefiles and GeoJSON files (including one pulled directly from a GitHub URL) into GeoDataFrames.
2. **Reproject to a metric CRS (EPSG:3857)** — the source datasets use latitude/longitude (degrees), which can't be used to accurately measure distance or area. Reprojecting to EPSG:3857 (metres) makes all layers align and lets us calculate real-world distances and areas.
3. **Explore each layer** — quick interactive maps of schools, subways, bike paths, neighbourhoods, and parks to sanity-check the data.
4. **Neighbourhood-level scoring**:
   - For each neighbourhood polygon, count the schools and subway entrances inside it, and measure the total bike-lane length and park area within it.
   - Normalise each of the four metrics to a common 0–1 scale (since raw counts, metres, and square metres aren't directly comparable).
   - Smooth the scores by averaging each neighbourhood with the neighbourhoods that share a border with it (similar to a moving average).
   - Re-normalise, then sum the four smoothed scores into a single **Urban Access Index**.
   - Visualise as an interactive choropleth map and save the result to `neighborhood_access_index.geojson`.
5. **Hexagonal grid analysis (H3)** — because neighbourhoods vary wildly in size and shape, this repeats the analysis on uniform hexagonal cells for a fairer comparison:
   - Fill each neighbourhood with resolution-9 H3 hexagons (~0.1 km² each, roughly a city block).
   - For each hexagon, measure infrastructure within a realistic travel-distance buffer (1,600 m / 1 mile for schools, subway, and bike paths; 800 m / ½ mile walking distance for parks) rather than just what falls strictly inside the hexagon.
   - Normalise and smooth scores using each hexagon's H3 "k-ring" neighbours (cells up to 2 steps away).
   - Sum into a final composite **Urban Access Index** per hexagon.
6. **Final visualisation** — an interactive choropleth map (`leafmap`) coloured by index score:
   - 🟦 **Dark blue** = high access (well-served by schools, subway, bike lanes, and parks)
   - ⬜ **Light/white** = low access

## 📦 Libraries Used

| Library | Purpose |
|---|---|
| `geopandas` | Core library for reading, writing, and analysing geographic data (extends pandas with a `geometry` column) |
| `shapely` | Geometry engine used under the hood by GeoPandas (points, polygons, buffers, intersections) |
| `h3` | Uber's hierarchical hexagonal grid system |
| `h3pandas` | Bridges H3 with GeoPandas DataFrames |
| `scikit-learn` (`MinMaxScaler`) | Normalises metrics with different scales (counts vs. metres vs. m²) onto a comparable 0–1 scale |
| `numpy` | Numerical operations |
| `pandas` | Tabular data manipulation |
| `leafmap` | Interactive web maps inside Jupyter |
| `folium`, `matplotlib`, `mapclassify` | Supporting visualisation libraries used by `leafmap` |

## 🧠 Key Concepts

- **GIS (Geographic Information System)** — the umbrella technology for working with map data on a computer; this project uses GeoPandas as its GIS tool.
- **Shapefile** — the oldest, most widely used format for storing geographic vector data.
- **GeoJSON** — a modern, web-friendly format for geographic data.
- **CRS (Coordinate Reference System)** — defines how geographic coordinates map to real-world locations. `EPSG:4326` (lat/lon, degrees) is best for storing and sharing data; `EPSG:3857` (metres) is best for measuring distances and areas.
- **H3 hexagonal grid** — divides the world into uniform hexagons. Unlike irregular polygons, hexagons have 6 equal-distance neighbours, approximate circular walking distance well, and are visually intuitive for density/access maps.

## 🚀 Getting Started

### Prerequisites

```bash
pip install scikit-learn geopandas h3pandas h3~=3.0 folium matplotlib mapclassify leafmap
```

### Data

Place the source data files in a `data/nyc/` folder relative to the notebook:
- `SchoolPoints_APS_2024_08_28.shp` (and its accompanying shapefile components)
- `nyc_subway_entrances.shp` (and its accompanying shapefile components)
- `New York City Bike Routes_20241223.geojson`
- `Parks Properties_20241223.geojson`

The neighbourhood boundaries are fetched automatically from a public GitHub URL, so no local file is needed for that layer.

### Running

Open `Geospatial_Data_Analysis.ipynb` in Jupyter and run the cells in order. The notebook will:
1. Load and explore each dataset
2. Compute and visualise the neighbourhood-level Urban Access Index
3. Compute and visualise the hexagon-level Urban Access Index

## 📤 Output

- `neighborhood_access_index.geojson` — neighbourhood boundaries with their computed access scores
- Interactive choropleth maps (rendered inline in the notebook) at both the neighbourhood and hexagon level

## 📄 License

Feel free to reuse and adapt this notebook — please credit the original data sources (NYC Open Data and the [custom NYC neighbourhoods dataset](https://github.com/HodgesWardElliott/custom-nyc-neighborhoods)) where applicable.
