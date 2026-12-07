# Smarter Food Safety Inspections in Boston

Predicting which Boston food establishments are likely to have a serious (FDA "Priority") violation at their next routine inspection, and using those predictions to schedule inspections under limited capacity, a minimum inspection frequency and minimum neighborhood coverage.

MIT 15.774 AI for Operations — final project, Group 22 (Jiayi Chen, Miranda Qu, Yi Yuan, Yimar Yu).

## Project status
| Task | Status | Notebook | Main outputs |
|---|---|---|---|
| Data cleaning and feature engineering | **Done** | `data_cleaning_and_modeling.ipynb` (Section 1) | `data/processed/model_table.csv` |
| Predictive modeling | **Done** | `predictive_modeling.ipynb` (the same models are in Section 2 of the notebook above) | `outputs/test_predictions.csv`, `outputs/test_metrics*.csv` (including `test_metrics_chain_ablation.csv`), `outputs/shap_top_features.csv`, `outputs/figures/evaluation.png`, `outputs/figures/shap.png` |
| Inspection scheduling optimization | **Done** | `inspection_scheduling.ipynb` | `outputs/scheduling_*.csv`, `outputs/figures/scheduling_*.png` |
| Report and presentation | **To do** | — | — |

## Data
- **City of Boston, Food Establishment Inspections** (Analyze Boston): https://data.boston.gov/dataset/food-establishment-inspections — one row per violation; the first notebook downloads it to `data/raw/` (not committed).
- **OCEL 2.0 research archive** built from the same city feed (https://zenodo.org/records/23879897) — used only to cross-check cleaning counts, not merged.

## Files
| Path | What it is |
|---|---|
| `data_cleaning_and_modeling.ipynb` | Cleaning, inspection events, leakage-safe features (including the record of the same brand's other branches, Section 1.6); then the baseline, logistic regression and LightGBM |
| `predictive_modeling.ipynb` | Stand-alone modeling notebook that starts from `model_table.csv`: the three models, 95% intervals, results by test year, a refit check, the comparison with and without the chain features, and the SHAP ranking. Notes in Chinese: `predictive_modeling_README.md` |
| `inspection_scheduling.ipynb` | The optimization model (capacity, inspection-frequency rule, neighborhood coverage), three policies compared under it on realized outcomes, and sensitivity to capacity, coverage and the frequency limit |
| `data/processed/model_table.csv` | One row per estimated routine inspection, 2020–2026 (43,895 rows); 28 features + `serious` target + `split` (train 2020–23 / valid 2024 / test 2025–26) |
| `outputs/test_predictions.csv` | Test-period predictions (13,102 rows): `p_baseline`, `p_logistic`, `p_lightgbm` and the inputs the scheduling policies need |
| `outputs/scheduling_*.csv` | Scheduling results: policy comparison, LightGBM vs. logistic regression as the score, cost of each rule, frontier, capacity sensitivity, frequency-limit sensitivity (`scheduling_annual_rule.csv`), results by year, and the month-by-month schedule under each policy |
| `docs/project_proposal.pdf` | Project proposal |

## Changes after the proposal feedback
The version before these changes is commit `fa3ae3b`.

| Feedback | What we changed | Effect |
|---|---|---|
| Data: consider the record of other branches of the same establishment | Five `chain_` features: for each inspection, the earlier FDA-code inspection record of the same brand's branches at other addresses (brand = cleaned business name) | LightGBM ROC-AUC 0.707 → 0.710 (+0.003, 95% CI 0.001 to 0.005); +0.011 for the 26% of test inspections that have another branch; Precision@100 43.3% → 43.5%, not distinguishable from zero |
| Decision: score policies on actual test outcomes | Already the case (`actual_serious`); now stated explicitly, and the model's own expected count is labeled as a calibration check only | None on the numbers |
| Other: make the coverage and frequency rules a firm part of the model | Both rules are constraints of the base model and all three policies are solved under them; the plain risk ranking is only a reference | Headline yield at 100 inspections a month: 32.4 serious violations per 100 under the rules (was 43.3 for the plain ranking); 51% of the picks differ from the ranking |

## Results: predictive modeling (test, 2025–26)
| Model | ROC-AUC | PR-AUC | Precision@100/month |
|---|---|---|---|
| Historical-risk baseline | 0.685 | 0.367 | 0.406 |
| Logistic regression | 0.708 | 0.390 | 0.436 |
| LightGBM | 0.710 | 0.393 | 0.435 |
| Random | 0.500 | 0.216 | 0.216 |

- Both fitted models beat the historical-risk baseline (ROC-AUC +0.02 to +0.03, intervals exclude zero). LightGBM and logistic regression are statistically tied (ROC-AUC difference 0.002, 95% CI −0.002 to 0.006).
- Every score is weaker in 2026 than in 2025 (LightGBM ROC-AUC 0.739 → 0.679), and refitting with 2025 data does not change that.
- After neighborhoods were rebuilt from ZIP codes, the neighborhood's 12-month serious rate became the second most important feature (SHAP rank 10 → 2).
- The chain features add little overall (ROC-AUC +0.003) because 96% of the test inspections of chain establishments are of licenses that already have their own inspection history. The gain is concentrated where another branch exists (ROC-AUC 0.686 → 0.697).

## Results: inspection scheduling (100 priority inspections per month, test 2025–26)
Every schedule is scored on the outcomes actually recorded at the inspections it selects.

| Schedule | Serious violations found per 100 inspections | Overdue establishments inspected | Least-covered neighborhood (share of its proportional allocation) |
|---|---|---|---|
| **Under the rules** (capacity + 365-day frequency rule + full proportional coverage) | | | |
| Random selection | 20.3 | 96% | 0.69 |
| Overdue-first | 20.4 | 96% | 0.61 |
| Historical-risk-first | 31.0 | 96% | 0.64 |
| Prediction-informed (LightGBM), recommended | 32.4 | 96% | 0.70 |
| **Reference: capacity only** (not a usable schedule) | | | |
| Random selection | 21.5 | 18% | 1.00 |
| Plain ranking by predicted risk | 43.5 | 11% | 0.19 |

- Under the same rules, risk-based schedules find about half again as many serious violations as overdue-first or random selection (+12.0 per 100, 95% CI 8.6 to 15.6).
- The rules cost 11.0 per 100 relative to a plain risk ranking, and nearly all of it is the frequency rule (−10.9 alone); full neighborhood coverage alone costs 2.0, and almost nothing once the frequency rule is in.
- The frequency rule takes 48% of the slots at this capacity, and overdue establishments are not riskier than the rest (19.1 vs. 21.8 serious per 100). From 200 inspections a month the rule costs 3 per 100 or less; an 18-month limit instead of 12 would cost 1.4 instead of 9.0.
- The two rules cannot both be met in 5 of 23 months (4% of coverage-floor slots missed); the frequency rule has priority.
- The LightGBM gain over the historical rate is +1.4 per 100 under the rules (95% CI 0.1 to 2.8) and comes from 2025; in 2026 the two are tied. The robust result is risk-based versus time-based scheduling, not the choice of risk model.
- Scheduling with the logistic-regression score instead of LightGBM gives the same result: 32.3 vs. 32.4 per 100 under the rules (95% CI of the difference −0.8 to 1.1), with 88% of the scheduled inspections in common (`outputs/scheduling_model_choice.csv`).
- Results are retrospective re-orderings of inspections Boston actually made, not causal estimates.

## Key data decisions
- **Inspection events:** violation rows are grouped by license + result timestamp (the source has no inspection ID).
- **Neighborhood from ZIP code**, not the free-text `city` field ("BOSTON" covers ~45% of rows; East Boston and South End establishments are often mislabeled). 21 Boston neighborhoods.
- **Routine inspection (estimated):** first visit, or ≥ 30 days after the previous visit and not a late follow-up (30–90 days after a failed visit).
- **2019 FDA Food Code switch (July 2019):** sample starts in 2020; serious-violation history is also computed over FDA-code inspections only (`_fda` features).
- **Brand and other branches:** the brand is the cleaned business name (`DUNKIN DONUTS`, `DUNKIN'` → `DUNKIN`); another branch is a license of the same brand at a different address. Only its inspections strictly before the inspection being predicted are used.

## Reproduce
```bash
pip install -r requirements.txt
jupyter notebook data_cleaning_and_modeling.ipynb    # run first: builds model_table.csv and test_predictions.csv from the raw data
jupyter notebook predictive_modeling.ipynb   # optional: modeling only, starts from model_table.csv
jupyter notebook inspection_scheduling.ipynb      # scheduling; needs test_predictions.csv (about 5 minutes)
```
