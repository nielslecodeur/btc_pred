# Contributions

The pipeline is split into 4 modules. Each module has one owner who is responsible for its code, its checks and for explaining it at the oral. The other teammate reviews it. The last column is taken from the commit history of the GitHub repository.

| # | Module | Files | Owner | Reviewer | Commits on GitHub |
| --- | --- | --- | --- | --- | --- |
| 1 | Data collection and preparation: download, date checks, fee per transaction, 7-day lags, chronological split | `notebooks/01_prepare_data.ipynb`, `data/processed/bitcoin_daily.csv`, `reports/week2_niels.md` | Niels Hallgren | Anselme Audinos | Niels Hallgren (23 Nov) |
| 2 | Baseline and evaluation protocol: "same as yesterday" baseline, hand check, MAE on 2023, worst-day analysis | `notebooks/02_baseline.ipynb` | Anselme Audinos | Niels Hallgren | Anselme Audinos (23 Nov, PR #1) |
| 3 | Models and tuning: Week 1 linear regression, relative features, weekday effect, Ridge and gradient boosting, selection on 2023 | `notebooks/03_models.ipynb`, `reports/model_selection.json` | Anselme Audinos | Niels Hallgren | Niels Hallgren (10 Dec) |
| 4 | Final test and error analysis: refit on 2020–2023, single 2024 test, monthly stability, bootstrap, spike days, direction accuracy | `notebooks/04_final_test.ipynb`, `reports/test_results.csv` | Niels Hallgren | Anselme Audinos | Niels Hallgren (10 Dec) |

## Report, PDF and slides

| Deliverable | Files | Owner | Status |
| --- | --- | --- | --- |
| Final report: first draft, then final version | `report/report.md` | Anselme Audinos (final version), draft by Niels Hallgren | first draft committed by Niels on 10 Dec; Anselme finalises it |
| Report as PDF | `report/Report_Group_01.pdf` | Anselme Audinos | regenerated from `report.md` |
| Oral presentation slides (PowerPoint) | not in the repository | Anselme Audinos | to do |

## Other work

- Project definition, dataset choice and Week 1 proposal: both (`week1.md` and `week2.md` were committed by Niels).
- Pull requests #1 and #2 were reviewed and merged by Anselme.
- `ai_governance/` files: drafted by Niels, with an audit entry and a prompt-log entry added by Anselme.
- Final check: run the four notebooks in order from a clean clone and compare the numbers with the report. Done once for this version: the 2024 results are identical (baseline 3,479, Ridge 3,185).
- Oral presentation: each owner presents his modules.
