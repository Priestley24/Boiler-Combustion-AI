# Uncertainty-Aware Model Predictive Control of Boiler Combustion: Code and Data

Code and generated data for the article:

> Elamiene, P.E.; Nwaoha, T.C.; Agbakwuru, J.A.; Idubor, F.I. Uncertainty-Aware Model Predictive Control of Boiler Combustion Under Fuel Variability and Sensor Limitations: Quantifying the Safety–Tracking Trade-Off. Manuscript submitted to *Electronics* (MDPI).

The work builds on the first author's master's dissertation, *Uncertainty-Aware AI Framework for Adaptive Boiler Combustion Control Under Fuel Variability and Sensor Limitations* (Department of Marine Engineering, Federal University of Petroleum Resources, Effurun, Nigeria). Equation, section and table numbers in the notebooks refer to that dissertation.

## Contents

All files are in the top level of the repository.

| Files | What they contain |
|---|---|
| `NB1_...ipynb` to `NB7_...ipynb` | Seven Jupyter notebooks that reproduce every result in the article |
| `nb1_*.csv` to `nb7_*.csv`, `*.json` | The data files written by the notebooks in the run reported in the article |
| `*.png` | Figures written by the notebooks |
| `requirements.txt` | Python packages used |
| `LICENSE` | Licence for the code (MIT) |

## Notebooks

Run the notebooks in order. Each one reads the outputs of the earlier ones from a shared folder.

| Notebook | Purpose | Main outputs |
|---|---|---|
| NB1 | Lumped-parameter boiler model; steady state, step responses and Cantera validation | `nb1_model_parameters.json`, `nb1_cantera_validation.csv` |
| NB2 | Closed-loop data generation for nine scenarios (45,000 samples); optional comparison with the plant reference dataset | `nb2_all_scenarios.csv`, `nb2_metadata.json` |
| NB3 | Bayesian neural network, Monte Carlo dropout and deep ensemble with calibration; uncertainty margins for the MPC | `nb3_metrics.csv`, `nb3_sigma_base.json`, `nb3_uncertainty_by_scenario.csv` |
| NB4 | Sensor-quality gating: EWMA health indices, soft sensors and fusion | `nb4_sqg_results.csv`, `nb4_config.json` |
| NB5 | CasADi/IPOPT model predictive controller and PI baseline (grid-search tuning) | `nb5_mpc_vs_pid.csv`, `nb5_pid_gains.json`, `nb5_pid_grid.csv` |
| NB6 | Factorial experiment: 27 conditions × 5 controllers × 3 replicates (405 runs) | `nb6_all_runs.csv`, `nb6_summary_by_controller.csv`, `nb6_wilcoxon_holm.csv` |
| NB7 | Ablation study (5 configurations) with Wilcoxon–Holm tests and factorial ANOVA | `nb7_*.csv` |

## How to run

**Google Colab (as used for the article).** Upload the notebooks to Colab and run them in order, NB1 to NB7. Each notebook mounts Google Drive and writes to `MyDrive/Boiler_UA_Framework`. Missing packages (Cantera, CasADi, statsmodels) are installed automatically.

**Local Jupyter.** Install the packages in `requirements.txt`, set the environment variable `BOILER_BASE` to an output folder, and run the notebooks in order.

Setting `BOILER_QUICK=1` runs a short test version of each notebook. Results in quick mode are for testing only.

All random quantities are drawn from fixed seeds, so a full run reproduces the reported results up to small differences between library versions and hardware.

## Plant reference dataset

NB2 can compare the simulated operating point with a public dataset from a coal-fired power plant. That dataset is not included here. Download it from Kaggle and place `industrial_dataset.csv` in the output folder:

Perdana, A. Coal Fired Power Plant Thermal Performance Dataset. Kaggle, 2023. https://www.kaggle.com/datasets/ainalirham/coal-fired-power-plant-thermal-performance-dataset

## Licence

The code is released under the MIT licence (see `LICENSE`). The data files (`.csv`, `.json`) and figures are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0).

## Contact

Priestley Ebibulouami Elamiene, priestley.elamiene@nmu.edu.ng
