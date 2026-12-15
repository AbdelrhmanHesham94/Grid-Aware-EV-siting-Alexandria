# Data licences and attribution

The code is MIT-licensed (`LICENSE`). The data in `1_Data/` are derived from third-party open data
and keep their sources' terms:

| Source | Used for | Licence | Attribution |
|---|---|---|---|
| OpenStreetMap | points of interest (demand zones), candidate hosts, substations | Open Database License (ODbL) 1.0 | © OpenStreetMap contributors — https://www.openstreetmap.org/copyright |
| Open Charge Map | existing public charging sites | Community-contributed records: CC BY 4.0; records imported from third-party data providers keep that provider's terms | Open Charge Map — https://openchargemap.org |
| WRI Global Power Plant Database | grid layer cross-check | CC BY 4.0 | World Resources Institute |
| GridFinder | grid layer cross-check | CC BY 4.0 | Arderne et al., GridFinder |
| GSHHG (Global Self-consistent, Hierarchical, High-resolution Geography) | land mask `1_Data/boundary/alexandria_land_gshhg.geojson` | LGPL 3.0 | Wessel, P. and Smith, W. H. F. (1996), J. Geophys. Res. 101(B4), 8741–8743 |

Because the zone, site and substation tables are derived databases of OpenStreetMap data, **the tables in
`1_Data/` (and the OpenStreetMap-derived polygons in `1_Data/boundary/`) are released under the ODbL 1.0**: you may share and adapt them if you attribute OpenStreetMap
contributors and share derived databases under the same licence.

Parameters marked `placeholder` or `assumed_*` in `1_Data/*/model_parameters_*.csv` are the authors' assumptions, not data.

Every existing-site record taken from Open Charge Map comes from the data provider "Open Charge Map Contributors"
(CC BY 4.0) in both raw downloads (2026-09-20 and 2026-12-06).
