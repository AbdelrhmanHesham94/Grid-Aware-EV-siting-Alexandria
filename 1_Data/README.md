# Model input package — grid-aware EV charging siting, urban Alexandria

Built by the project's data pipeline (Layers 1–6, from OpenStreetMap and Open Charge Map; the pipeline itself is not part of this repository).
Read by the notebook in `../2_Grid_aware_siting/`, so the MILP benchmark and every heuristic solve the same instance.

Study-area geometry (governorate boundary, urban land mask, areal units, substation service areas) is in `boundary/`; see `boundary/README.md`.

## Two snapshots, one structure

| Folder | Data date | Role | Existing sites / points / kW | Zone–site pairs |
|---|---|---|---|---|
| `sep2026/` | 2026-09-20 | **Baseline** — reproduces every count of the A2 report | 15 / 46 / 1,681 | 3,283 |
| `dec2026/` | 2026-12-06 | Refresh — same code, newer Open Charge Map download | 19 / 51 / 2,321 | 3,318 |

Layer 1 (POIs) and Layer 3 (grid) are the same in both, so zones, candidates, stations, headroom and EV scenarios are identical; only the existing chargers differ.
`model_comparison_snapshots_alexandria_<date>.csv` puts the two side by side.

## Files (each folder)

| File | One row per | Model symbols | Key columns |
|---|---|---|---|
| `model_zones_*` | demand zone (1 km cell) | $I$, $d_i$, $\hat c_i$, $\rho_i$ | `zone_id`, `d_i`, `c_i`, `rho_i_usd`, `x_utm`, `y_utm` (dwell-weighted zone point) |
| `model_sites_*` | site | $K=J\cup E$, $P_j$, $F_j$, $C_j$, $\bar n_e$, $K_s$ | `site_id` (`J_<osm>` / `E_<ocm>`), `kind`, `charger_type`, `p_kw`, `F_usd`, `C_usd`, `n_existing`, `substation_id` |
| `model_pairs_*` | zone–site pair within R = 2 km | $A_i$ | `zone_id`, `site_id`, `kind`, `dist_m` |
| `model_substations_*` | physical source station feeding ≥ 1 urban site | $S$ | `substation_id`, `members`, `substation_role`, `low_confidence`, `s_bar_mva`, `n_candidates` |
| `model_headroom_*` | station × headroom scenario | $H_s$ | `scenario` (high / medium / low headroom, stressed, random), `u_s`, `h_s_kw`, `dc_points_hostable` |
| `model_scenarios_*` | EV growth scenario | $\Xi$, $\pi_\xi$, $N^\xi$ | `scenario`, `probability`, `N_points` and every input with its source |
| `model_demand_*` | zone × EV scenario | $D^\xi_i$ | `zone_id`, `scenario`, `D_i` |
| `model_parameters_*` | scalar | $p$, $\kappa$, $n_{min}$, $n_{max}$, $\rho$, $R$, costs, ratings | `symbol`, `value`, `unit`, `applies_to`, `source_type`, `source` |
| `model_manifest_*.json` | — | — | input files with SHA-256, table row counts, checks, warnings |

## Conventions
* Coordinates: `lon`/`lat` in EPSG:4326; `x_utm`/`y_utm` and every distance in EPSG:32635 (metres).
* Every derived or assumed value has a `*_source` column: `osm_tag`, `literature`, `derived_*`, `assumed_*`, `scenario`, `placeholder`.
* Site ids are stable across downloads (built from OSM / OCM keys). Never join snapshots on `poi_id` or `station_id` — they are renumbered at every download.
* Grid-aware model: use `model_headroom` with one scenario. Grid-blind model: drop the headroom constraint; nothing else changes.

## Known limitations (stated, not hidden)
* **Grid capacity** is scenario-based: one MV-side rating per role (JICA Abu Zaabal: 2 × 25 MVA at 220/66/11 kV stations; EETC 40 MVA 66/11 kV units: 2 × 40 MVA at primaries) and five loading scenarios. Real AEDC/EETC data replace them when they arrive.
* **Five stations have no voltage in OSM** (`low_confidence = True`); test the plan with and without them.
* **Costs** `F_base`, `conn_fixed`, `conn_per_km` and **p** are placeholders; charge-point costs come from ICCT (2019, US dollars).
* **EV scenarios**: the high stock (≈500,000 EVs in 2030) is the EBRD strategy figure; low and medium are assumptions. With p = 10 and n_max = 10, new + existing capacity (146 points) is below N in every scenario, so site sizes will tend to n_max until p, n_max or the scenarios are calibrated (the manifest warns about this).
* **31 zones** have no site within 2 km; their demand is always unmet and adds a constant to the objective.
* The tables' `dist_m` and `dist_route_m` columns are straight-line (× 1.3) distances; the notebook replaces them with the road distances in `road/`.

## Changing an assumption
Every scalar assumption is in `model_parameters_*.csv` (with its source); the notebook reads it from there. The manifest records the checksum of the parameter file each package was built with.

## Road distances (`road/`)

Built with OSMnx from the OpenStreetMap drive network (OSMnx; here from the OSMnx cache of the
2026-12-06 download, OSM data timestamp 2026-12-06T17:32Z; 53,209 nodes, 142,720 edges after simplification):
* `road_zone_site_m.csv`: driving distance (m, one-way streets respected) from each zone centre to each site, pairs up to 3.5 km;
* `road_site_substation_m.csv`: shortest road path (m, undirected) between each site and each substation up to 12 km, used as
  the cable route length of the connection cost;
* `road_manifest.json`: source, bounding box, CRS, graph size.
Each distance includes the straight snap of both points to their nearest road node. The notebook uses these files when
they are present (`USE_ROAD = True`) and falls back to straight-line distances otherwise.
