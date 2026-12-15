# Grid-Aware Siting and Sizing of Public EV Charging Stations in Alexandria

Data and Jupyter Notebook for a two-stage stochastic siting and sizing study of public EV charging in Alexandria, Egypt.

## Project Description

The project chooses where to add public electric vehicle (EV) charging sites in urban Alexandria, Egypt, how many DC and AC
charge points each site gets, and which substation feeds it. Feeder and substation loading data are not public, so the
spare capacity of each substation is described by headroom scenarios, and EV growth by three demand scenarios.
The model decides the number of new sites, where they go, their DC and AC charge points and their substations.
The problem is solved exactly as a two-stage stochastic mixed-integer linear program (MILP, the benchmark) and by adaptive
bio-inspired heuristics: adaptive simulated annealing, reactive tabu search, a memetic genetic algorithm with adaptive
rates, and a grid-aware self-organizing map, each compared with its fixed-parameter version.

## Repository Contents

1. [1_Data](1_Data) — the model input package built from OpenStreetMap and Open Charge Map: demand zones, candidate and
   existing sites, zone–site pairs, substations, headroom scenarios, EV scenarios, demand and parameters, in two snapshots
   (`sep2026`, `dec2026`); road distances (`road`); and the study-area geometry (`boundary`). See [1_Data/README.md](1_Data/README.md).
2. [2_Grid_aware_siting](2_Grid_aware_siting) — the notebook that implements the model and the heuristics and reproduces
   all experiments: MILP benchmark with its best bound, primal-dual and complementary-slackness checks and a second
   solver (CBC), 30 seeds per heuristic from the same start at equal evaluation budget, parameter study with Wilcoxon
   tests, headroom threshold sweep and sensitivity cases (service radius, cable limit, penalty, build costs, site cap,
   simultaneity).

## Getting Started

Open the notebook in Google Colab (no account key, upload or download needed; the data are read from this repository):

[Open in Colab](https://colab.research.google.com/github/AbdelrhmanHesham94/Grid-Aware-EV-siting-Alexandria/blob/main/2_Grid_aware_siting/X1_Grid_Aware_EV_Siting_Compact.ipynb)

Or run it locally:

```bash
git clone https://github.com/AbdelrhmanHesham94/Grid-Aware-EV-siting-Alexandria.git
cd Grid-Aware-EV-siting-Alexandria
pip install -r requirements.txt
jupyter notebook 2_Grid_aware_siting/X1_Grid_Aware_EV_Siting_Compact.ipynb
```

A full run takes about 4 h 40 min on two CPU cores (each exact solve is given up to 15 min); set `FAST_MODE = True` in the
setup cell for a quick check.
Tables and figures are written to `outputs/`.

## Data Sources and Licence

Points of interest, candidate hosts, substations, the road network and the boundary come from OpenStreetMap
(© OpenStreetMap contributors, ODbL 1.0); existing charging sites from Open Charge Map (CC BY 4.0). The derived data in
`1_Data/` are released under the ODbL 1.0 and the code under the MIT licence; see [DATA_LICENSE.md](DATA_LICENSE.md) and
[LICENSE](LICENSE). Costs marked `placeholder` or `assumed_*` in the parameter tables are assumptions, not data.

## Authors

Abdelrahman Ahmed and Ahmed Atta, King Fahd University of Petroleum and Minerals. To cite the data and code, see [CITATION.cff](CITATION.cff).
