# Grid-aware siting and sizing notebook

[`X1_Grid_Aware_EV_Siting_Compact.ipynb`](X1_Grid_Aware_EV_Siting_Compact.ipynb) builds the study from start to finish and
keeps all outputs of the last full run.

[Open in Colab](https://colab.research.google.com/github/AbdelrhmanHesham94/Grid-Aware-EV-siting-Alexandria/blob/main/2_Grid_aware_siting/X1_Grid_Aware_EV_Siting_Compact.ipynb)

| Section | Content |
|---|---|
| Setup | Package installation (automatic on Colab), imports, output folders |
| II.1–II.3 | Data loaded from `1_Data/` on GitHub, pre-processing (road distances, headroom), second-stage evaluation |
| II.4 | Two-stage stochastic model and its exact MILP benchmark, grid-blind and grid-aware |
| II.5–II.9 | Moves, adaptive simulated annealing, reactive tabu search, K-means and the adaptive grid-aware SOM, adaptive memetic GA |
| II.10–II.13, II.15 | Exactness checks (bound, primal-dual, CBC), benchmark over 30 seeds, gap sources, parameter study with Wilcoxon tests, joint vs sequential, headroom robustness, threshold sweep, sensitivity, plan comparison |
| II.14, Part I | Feeder-ring framework and the MV Oberrhein feeder study (independent of the rest; can be skipped) |

Run time: about 4 h 40 min on two CPU cores; `FAST_MODE = True` in the setup cell gives a quick check with one seed.
Tables and figures are written to `outputs/` (not tracked).
