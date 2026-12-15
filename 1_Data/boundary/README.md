# Study-area geometry, Alexandria

These are the polygons behind the model tables. The model itself reads only the tables in `../dec2026/`, `../sep2026/` and `../road/`;
the files here define where those tables come from and are needed to draw maps or to rebuild the data layers.
All files are GeoJSON in EPSG:4326 (lon/lat). Convert to EPSG:32635 (UTM 35N, metres) for distances and areas.

| File | What it is | Source | Used by |
|---|---|---|---|
| `study_area_boundary.geojson` | Alexandria Governorate, Egypt: administrative polygon, 1 feature (4,195 km², includes sea area) | OpenStreetMap, geocoded with OSMnx (retrieved 2026-12-06) | Layers 1–3: every POI, charging site and grid asset is fetched inside it |
| `alexandria_urban_land_only.geojson` | **Optimisation study area**: the urban box 29.70–30.10 E, 31.03–31.36 N clipped to the coastline-derived land mask, 1 polygon (746 km²) | OpenStreetMap coastline | Maps of urban Alexandria; the urban-box filter is applied once, when the model package is built |
| `alexandria_land_gshhg.geojson` | Land mask of the governorate area, lakes removed, 1 polygon | GSHHG full resolution (via Basemap) | Layer 3 (`L3_Power_Grid_Mapping.ipynb`): clips substation service areas to land |
| `areal_units.geojson` | 107 areal units (3 km grid cells clipped to land, because OSM has no usable district level for Alexandria) with POI, dwell, station and capacity counts | Derived from the files above and Layers 1–2 | Phase 1 maps and district statistics |
| `layer3_service_areas_alexandria_2026-12-06.geojson` | 25 substation service areas (Voronoi cells clipped to land) with role and voltage | Derived from OSM substations (Layer 3) | Assigns each site to its nearest source station in the grid layer |

Check (2026-12-10, `dec2026` package): all 326 sites (307 candidates + 19 existing) and 199 of the 200 zone points lie inside
`alexandria_urban_land_only.geojson`; the remaining zone point is 28 m from the coastline (its 1 km cell is partly sea).

Licences: OpenStreetMap-derived files are ODbL 1.0 (© OpenStreetMap contributors); the GSHHG mask is LGPL 3.0 (Wessel and Smith). See `../../DATA_LICENSE.md`.
