# Smarter Food Safety Inspections in Boston

Predicting which Boston food establishments are likely to have a serious (FDA "Priority") violation at their next routine inspection, and using those predictions to schedule inspections under limited capacity and neighborhood-coverage constraints.

MIT 15.774 AI for Operations — final project, Group 22 (Jiayi Chen, Miranda Qu, Yi Yuan, Yimar Yu).

## Data
- **City of Boston, Food Establishment Inspections** (Analyze Boston): https://data.boston.gov/dataset/food-establishment-inspections — one row per violation; the notebook downloads it to `data/raw/` (not committed).
- **OCEL 2.0 research archive** built from the same city feed (https://zenodo.org/records/23879897) — used only to cross-check cleaning counts, not merged.

## Repo layout
| Path | What it is |
|---|---|
| `food_inspections_part1_2.ipynb` | Part 1 (cleaning, inspection events, leakage-safe features) and Part 2 (baseline, logistic regression, LightGBM) |
| `data/processed/model_table.csv` | One row per estimated routine inspection, 2020–2026; features + `serious` target + `split` (train 2020–23 / valid 2024 / test 2025–26) |
| `outputs/test_predictions.csv` | Test-period predictions (`p_baseline`, `p_lightgbm`) and policy inputs for Part 3 scheduling |
| `docs/project_proposal.pdf` | Project proposal |

## Results (test, 2025–26)
| Model | ROC-AUC | PR-AUC | Precision@100/month |
|---|---|---|---|
| Historical-risk baseline | 0.680 | 0.354 | 0.394 |
| Logistic regression | 0.696 | 0.366 | 0.418 |
| LightGBM | 0.706 | 0.385 | 0.428 |
| Random | 0.500 | 0.212 | 0.212 |

## Reproduce
```bash
pip install -r requirements.txt
jupyter notebook food_inspections_part1_2.ipynb
```
