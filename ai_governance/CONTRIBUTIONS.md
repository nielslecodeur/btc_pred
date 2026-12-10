# Contributions

The pipeline is split into 4 modules. Each module has one owner who is responsible for its code, its checks and for explaining it at the oral. The other teammate reviews it.

| # | Module | Files | Owner | Reviewer |
| --- | --- | --- | --- | --- |
| 1 | Data collection and preparation: download, date checks, fee per transaction, 7-day lags, chronological split | `notebooks/01_prepare_data.ipynb`, `data/processed/bitcoin_daily.csv`, `reports/week2_niels.md` | Niels Hallgren | Anselme Audinos |
| 2 | Baseline and evaluation protocol: "same as yesterday" baseline, hand check, MAE on 2023, worst-day analysis | `notebooks/02_baseline.ipynb` | Anselme Audinos | Niels Hallgren |
| 3 | Models and tuning: Week 1 linear regression, relative features, weekday effect, Ridge and gradient boosting, selection on 2023 | `notebooks/03_models.ipynb`, `reports/model_selection.json` | Anselme Audinos | Niels Hallgren |
| 4 | Final test and error analysis: refit on 2020–2023, single 2024 test, monthly stability, bootstrap, spike days, direction accuracy, report | `notebooks/04_final_test.ipynb`, `reports/test_results.csv`, `report/` | Niels Hallgren | Anselme Audinos |

## Shared work

- Project definition and dataset choice (Week 1): both.
- Final check: run the four notebooks in order from a clean clone and compare the numbers with the report.
- Oral presentation: each owner presents his modules.
