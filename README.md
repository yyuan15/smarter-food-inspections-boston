# Smarter Food Safety Inspections in Boston

Predicting which Boston food establishments are likely to have a serious (FDA "Priority") violation at their next routine inspection, and using those predictions to schedule inspections under limited capacity and neighborhood-coverage constraints.

MIT 15.774 AI for Operations — final project, Group 22 (Jiayi Chen, Miranda Qu, Yi Yuan, Yimar Yu).

## Project status
| Task | Status | Notebook | Main outputs |
|---|---|---|---|
| Data cleaning and feature engineering | **Done** | `data_cleaning_and_modeling.ipynb` (Section 1) | `data/processed/model_table.csv` |
| Predictive modeling | **Done** | `predictive_modeling.ipynb` (the same models are in Section 2 of the notebook above) | `outputs/test_predictions.csv`, `outputs/test_metrics*.csv`, `outputs/shap_top_features.csv`, `outputs/figures/evaluation.png`, `outputs/figures/shap.png` |
| Inspection scheduling optimization | **Done** | `inspection_scheduling.ipynb` | `outputs/scheduling_*.csv`, `outputs/figures/scheduling_*.png` |
| Report and presentation | **To do** | — | — |

## Data
- **City of Boston, Food Establishment Inspections** (Analyze Boston): https://data.boston.gov/dataset/food-establishment-inspections — one row per violation; the first notebook downloads it to `data/raw/` (not committed).
- **OCEL 2.0 research archive** built from the same city feed (https://zenodo.org/records/23879897) — used only to cross-check cleaning counts, not merged.

## Files
| Path | What it is |
|---|---|
| `data_cleaning_and_modeling.ipynb` | Cleaning, inspection events, leakage-safe features; then the baseline, logistic regression and LightGBM |
| `predictive_modeling.ipynb` | Stand-alone modeling notebook that starts from `model_table.csv`: the three models, 95% intervals, results by test year, a refit check and the SHAP ranking. Notes in Chinese: `predictive_modeling_README.md` |
| `inspection_scheduling.ipynb` | Scheduling policies, the optimization model (capacity, neighborhood coverage, annual rule), capacity sensitivity and the efficiency–coverage frontier |
| `data/processed/model_table.csv` | One row per estimated routine inspection, 2020–2026 (43,895 rows); features + `serious` target + `split` (train 2020–23 / valid 2024 / test 2025–26) |
| `outputs/test_predictions.csv` | Test-period predictions (13,102 rows): `p_baseline`, `p_logistic`, `p_lightgbm` and the inputs the scheduling policies need |
| `outputs/scheduling_*.csv` | Scheduling results: policy comparison, frontier, capacity sensitivity, annual rule, results by year, and the month-by-month schedule under each policy |
| `docs/project_proposal.pdf` | Project proposal |

## Results: predictive modeling (test, 2025–26)
| Model | ROC-AUC | PR-AUC | Precision@100/month |
|---|---|---|---|
| Historical-risk baseline | 0.685 | 0.367 | 0.406 |
| Logistic regression | 0.705 | 0.388 | 0.430 |
| LightGBM | 0.707 | 0.391 | 0.433 |
| Random | 0.500 | 0.216 | 0.216 |

- Both fitted models beat the historical-risk baseline (ROC-AUC +0.02, intervals exclude zero). LightGBM and logistic regression are statistically tied (ROC-AUC difference 0.002, 95% CI −0.001 to 0.005).
- Every score is weaker in 2026 than in 2025 (LightGBM ROC-AUC 0.735 → 0.677), and refitting with 2025 data does not change that.
- After neighborhoods were rebuilt from ZIP codes, the neighborhood's 12-month serious rate became the third most important feature (SHAP rank 10 → 3).

## Results: inspection scheduling (100 priority inspections per month, test 2025–26)
| Policy | Serious violations found per 100 inspections | Least-covered neighborhood (share of its proportional allocation) |
|---|---|---|
| Random selection | 21.5 | 1.00 |
| Overdue-first | 19.8 | 0.41 |
| Historical-risk-first | 40.6 | 0.27 |
| Prediction-informed (LightGBM) | 43.3 | 0.15 |
| Prediction-informed + full neighborhood coverage | 41.6 | 0.71 |
| Prediction-informed + annual-inspection rule | 33.0 | 0.31 |

- Risk-based scheduling finds about twice as many serious violations per inspection as overdue-first or random selection.
- Guaranteeing every neighborhood its proportional share costs about 4% of the yield.
- The LightGBM gain over the historical rate (+2.7 per 100) comes from 2025; in 2026 the two are tied, and refitting with newer data does not restore it. The robust result is risk-based versus time-based scheduling, not the choice of risk model.
- Results are retrospective re-orderings of inspections Boston actually made, not causal estimates.

## Key data decisions
- **Inspection events:** violation rows are grouped by license + result timestamp (the source has no inspection ID).
- **Neighborhood from ZIP code**, not the free-text `city` field ("BOSTON" covers ~45% of rows; East Boston and South End establishments are often mislabeled). 21 Boston neighborhoods.
- **Routine inspection (estimated):** first visit, or ≥ 30 days after the previous visit and not a late follow-up (30–90 days after a failed visit).
- **2019 FDA Food Code switch (July 2019):** sample starts in 2020; serious-violation history is also computed over FDA-code inspections only (`_fda` features).

## Reproduce
```bash
pip install -r requirements.txt
jupyter notebook data_cleaning_and_modeling.ipynb    # run first: builds model_table.csv and test_predictions.csv from the raw data
jupyter notebook predictive_modeling.ipynb   # optional: modeling only, starts from model_table.csv
jupyter notebook inspection_scheduling.ipynb      # scheduling; needs test_predictions.csv
```
