# NYC Urban Accessibility Analysis

A Python geospatial analysis project that explores the spatial distribution of selected public-infrastructure indicators across New York City. The notebook develops a simple **Urban Access Index** at two spatial scales: custom neighbourhood polygons and H3 hexagonal cells.

The indicators used are public schools, subway entrances, bicycle infrastructure, and park properties. The project is an applied learning exercise in geospatial data processing and exploratory spatial analysis. Its index is a comparative proxy for infrastructure presence—not a validated measure of residents' actual access to services.

> **Project status:** Portfolio / learning project. The analysis and documentation are retained as an example of geospatial Python work while more advanced projects are developed.

## Project question

How does the distribution of selected public infrastructure vary across New York City, and how does the resulting picture change when the analysis is performed using neighbourhood boundaries versus a uniform hexagonal grid?

## What the notebook does

The notebook follows this workflow:

1. Loads five spatial layers representing schools, subway entrances, bicycle routes, neighbourhood boundaries, and parks.
2. Reprojects the layers to a common coordinate reference system for spatial operations.
3. Calculates infrastructure indicators for each neighbourhood polygon.
4. Scales the indicators to a common range, applies spatial smoothing using neighbouring polygons, and combines them into a composite score.
5. Generates H3 resolution-9 hexagons over the neighbourhood areas.
6. Repeats the infrastructure analysis around each hexagon using 1,600 m buffers for schools, subway entrances and bike routes, and 800 m buffers for parks.
7. Applies Min-Max scaling and H3 k-ring smoothing, then creates a second composite score.
8. Displays interactive choropleth maps using `leafmap`.

## Analysis design

### Indicators

| Infrastructure layer | Geometry | Indicator used in the notebook | Interpretation |
|---|---|---|---|
| Public schools | Point | Number of school points intersecting the analysis area or buffer | Proxy for nearby educational infrastructure |
| Subway entrances | Point | Number of entrance points intersecting the analysis area or buffer | Proxy for nearby public-transit access points |
| Bicycle routes | Line | Sum of the lengths of route features that intersect the analysis area or buffer | Proxy for the presence of bicycle infrastructure |
| NYC Parks properties | Polygon | Sum of the areas of park-property features that intersect the analysis area or buffer | Proxy for the presence of managed green space |

### Neighbourhood-level analysis

For each custom neighbourhood polygon, the notebook counts intersecting school and subway points and aggregates the lengths and areas of intersecting bike-route and park features. The four indicators are Min-Max scaled, smoothed using values from touching neighbourhood polygons, scaled again, and added with equal weights to produce the neighbourhood index score.

### H3 hexagonal analysis

The notebook uses **H3 resolution 9** to create a more uniform spatial unit. For each hexagon, it evaluates schools, subway entrances and bike-route features within a 1,600 m buffer, and park-property features within an 800 m buffer. The resulting indicators are scaled, smoothed using an H3 k-ring of 2, and combined using equal weights.

The two approaches provide different spatial views: neighbourhood polygons are easier to interpret against familiar local boundaries, while H3 cells provide a regular grid that is less affected by differences in neighbourhood size and shape.

## Data sources and reproducibility

The source datasets are **not stored in this repository**. The notebook reads four local files from `data/nyc/` and downloads the custom neighbourhood boundaries directly from GitHub. The `.gitignore` excludes the `data/` directory, GeoJSON files and ZIP archives, so cloning the repository alone is not sufficient to run the notebook.

The table below records the filenames used by the notebook and the source references that can be identified. Where the exact historical file cannot be verified from the repository, that is stated rather than presenting a current download as an exact match.

| Layer | Local filename used by the notebook | Source / download reference | Version and provenance note |
|---|---|---|---|
| Public schools | `SchoolPoints_APS_2024_08_28.shp` | [NYC Open Data — School Point Locations](https://data.cityofnewyork.us/Education/School-Point-Locations/jfju-ynrr/about_data) | The official dataset page provides the `SchoolPoints_APS_2024_08_28.zip` shapefile download. Keep all shapefile sidecar files together when extracting it. |
| Subway entrances | `nyc_subway_entrances.shp` | [NYC Open Data — Subway Entrances (legacy dataset)](https://data.cityofnewyork.us/Transportation/Subway-Entrances/drex-xx56) | The notebook does not preserve the original download URL, export date, or file checksum for this local shapefile. The legacy dataset is a likely source reference, not a verified match to the exact file used. A newer [MTA Subway Entrances and Exits: 2024 dataset](https://data.ny.gov/en/Transportation/MTA-Subway-Entrances-and-Exits-2024/i9wp-a4ja) is available, but substituting it changes the source vintage and should be treated as a refreshed analysis. |
| Bicycle routes | `New York City Bike Routes_20241223.geojson` | [NYC Open Data — New York City Bike Routes](https://data.cityofnewyork.us/dataset/New-York-City-Bike-Routes/mzxg-pwib) | The local filename includes `20241223`, indicating a 23 December 2024 export/snapshot. The live dataset may have changed since that file was obtained; it is not guaranteed to reproduce the original snapshot exactly. |
| Parks | `Parks Properties_20241223.geojson` | [NYC Open Data — Parks Properties](https://data.cityofnewyork.us/Recreation/Parks-Properties/enfh-gkve/about_data) | The local filename includes `20241223`, indicating a 23 December 2024 export/snapshot. The live dataset is updated over time and may differ from the file used in the original analysis. |
| Neighbourhood boundaries | `custom-pedia-cities-nyc-Mar2018.geojson` | [HodgesWardElliott — custom-nyc-neighborhoods](https://github.com/HodgesWardElliott/custom-nyc-neighborhoods) · [GeoJSON file](https://raw.githubusercontent.com/HodgesWardElliott/custom-nyc-neighborhoods/refs/heads/master/custom-pedia-cities-nyc-Mar2018.geojson) | This is a community-maintained custom boundary layer based on PediaCities neighbourhoods. Its repository documents edits to Williamsburg, Harlem, East Williamsburg and Hamilton Heights. It is not the same as an official NYC administrative-boundary dataset. |

### Important data-version note

The repository identifies the filenames and local paths used in the notebook, but it does not contain copies, checksums, or archived snapshots of all source data. The links above help locate the source datasets; they do not guarantee that every current download is byte-for-byte identical to the files used in the original run. For exact replication, use the original local files if they are still available. If a current source is substituted, record its download date and rerun the analysis.

## Repository contents

```text
GIS_Project/
├── .gitattributes
├── .gitignore
├── environment.yml
├── Geospatial Data Analysis.ipynb
└── README.md
```

Create the following local data structure before running the notebook. The school folder name below follows the path currently hard-coded in the notebook; remove or change the `(1)` suffix only if you also update the corresponding notebook path.

```text
data/
└── nyc/
    ├── SchoolPoints_APS_2024_08_28 (1)/
    │   ├── SchoolPoints_APS_2024_08_28.shp
    │   ├── SchoolPoints_APS_2024_08_28.shx
    │   ├── SchoolPoints_APS_2024_08_28.dbf
    │   └── ... other shapefile sidecar files
    ├── nyc_subway_entrances/
    │   ├── nyc_subway_entrances.shp
    │   └── ... other shapefile sidecar files
    ├── New York City Bike Routes_20241223.geojson
    └── Parks Properties_20241223.geojson
```

The neighbourhood GeoJSON is read from its public GitHub URL by the notebook and does not need to be placed in `data/nyc/`.

## Technology stack

- **Python** — project language
- **GeoPandas** — loading, transforming and analysing vector data
- **Shapely** — geometric operations and spatial predicates
- **H3 / h3pandas** — hexagonal spatial indexing and neighbourhood aggregation
- **Pandas / NumPy** — tabular and numerical operations
- **scikit-learn** — Min-Max scaling
- **leafmap / Folium** — interactive choropleth maps
- **Matplotlib / mapclassify** — supporting visualisation and map classification
- **Jupyter Notebook** — analysis environment

## Running the project

### 1. Clone the repository

```bash
git clone https://github.com/mugobrian201/GIS_Project.git
cd GIS_Project
```

### 2. Prepare the data

Download or retrieve the source layers listed in [Data sources and reproducibility](#data-sources-and-reproducibility). Extract the shapefiles and place all required files in the local `data/nyc/` structure shown above. A shapefile requires its companion files (commonly `.shx`, `.dbf`, and `.prj`) to remain together with the `.shp` file.

### 3. Create the Conda environment

The repository includes an exported Conda environment named `gis_project`:

```bash
conda env create -f environment.yml
conda activate gis_project
```

The environment file is a full package export rather than a minimal cross-platform dependency list. If environment creation fails on a different operating system or machine, install the project libraries listed in the technology stack in a compatible GeoPandas/H3 environment and check the notebook's H3 API calls against the installed H3 version.

### 4. Open the notebook

```bash
jupyter lab
```

Open [`Geospatial Data Analysis.ipynb`](Geospatial%20Data%20Analysis.ipynb) and run the cells in order. The notebook's local data paths must match the folder structure above. The custom neighbourhood layer is downloaded from GitHub, so that step requires an internet connection.

You can also [open the notebook in Google Colab](https://colab.research.google.com/github/mugobrian201/GIS_Project/blob/main/Geospatial%20Data%20Analysis.ipynb), but you must still make the source datasets available in the Colab runtime and adjust the local file paths as needed.

## Outputs

The notebook generates interactive maps and writes the following GeoJSON files to its working directory:

- `neighborhood_access_index.geojson` — custom neighbourhood polygons with the calculated index attributes.
- `access_index.geojson` — H3 hexagonal cells with the calculated indicators.

These generated GeoJSON files are excluded by the repository's `.gitignore`, so they are not committed to GitHub. The interactive maps are rendered from within the notebook; static map images are not currently included in the repository.

## Limitations and interpretation

The index should be interpreted as an exploratory infrastructure-supply proxy, not as a definitive measure of access or service equity. Important limitations include:

- **Equal weighting:** the four normalised indicators receive equal weights. This is a simple design choice, not a statistically or policy-validated weighting scheme.
- **No population or demand adjustment:** the score does not account for how many residents are served, school capacity, park quality, transit frequency, facility operating hours, or demographic differences.
- **Not network-based accessibility:** buffers and geometric intersections do not calculate actual walking routes, travel times, barriers, or accessible entrances.
- **Geometry aggregation:** the notebook selects line and polygon features that intersect a neighbourhood or buffer and then sums each selected feature's full length or area. It does not clip those geometries to the analysis boundary before measuring them, which can overstate the portion located inside the boundary or buffer.
- **Coordinate reference system:** the notebook uses EPSG:3857 for distance buffers and length/area calculations. Web Mercator is convenient for web mapping but distorts distance and area; a suitable local projected CRS for New York should be assessed before using the measurements quantitatively.
- **Boundary vintage:** the custom neighbourhood layer is dated 2018, while the other source files have different vintages. This can introduce temporal and boundary inconsistencies.
- **Source traceability:** the exact original subway shapefile export is not recorded, and the original 2024 copies of the bike-route and parks files are not versioned in this repository.

A more rigorous follow-up would use a consistent, documented data vintage; a New York-appropriate projected CRS; clipped geometries; population- and capacity-adjusted indicators; explicit weighting sensitivity analysis; and network-based travel-time measures.

## Attribution and licensing

Please credit the relevant data providers when reusing the source layers: NYC Department of Education, Metropolitan Transportation Authority, NYC Department of Transportation, NYC Department of Parks and Recreation, and the maintainers of the custom neighbourhood-boundary file. Check the terms and attribution requirements on each source page before reuse.

This repository does not currently include a separate software `LICENSE` file. No open-source licence is therefore specified for the original notebook code.
