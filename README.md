# btc_pred

Forecasting the next-day average Bitcoin transaction fee (sat/transaction) from daily Coin Metrics data, 2020–2024.

**Niels Hallgren & Anselme Audinos** · ESILV A4 · Machine Learning project

## Result

| Method | MAE 2023 (validation) | MAE 2024 (test) |
| --- | --- | --- |
| Baseline: tomorrow = today | 3,125 | 3,479 |
| Weekday-adjusted baseline | 2,929 | 3,300 |
| **Ridge on fee ratios + weekday** | **2,858** | **3,185 (-8.4%)** |

The linear regression planned in Week 1 (14 raw lags) was 71% worse than the baseline on 2023, because daily transaction counts in 2023–2024 are far above the training range. Predicting the relative change from yesterday, with the weekday of the target date, fixes that. Most of the gain comes from the weekly cycle (lower fees at the weekend). Large spikes such as the April 2024 halving are not predicted. Full discussion in the report.

## Repository

| Path | Content |
| --- | --- |
| `week1.md`, `week2.md` | project proposal and Week 2 plan |
| `data/raw/coinmetrics_btc_daily.csv` | raw download ([Coin Metrics Community API](https://community-api.coinmetrics.io/v4/timeseries/asset-metrics?assets=btc&metrics=FeeTotNtv,TxCnt&start_time=2020-01-01&end_time=2024-12-31&frequency=1d&page_size=2000&format=csv)) |
| `data/processed/bitcoin_daily.csv` | clean dataset, one row per target date, 14 lagged inputs, split |
| `notebooks/01_prepare_data.ipynb` | data checks, fee per transaction, lags, split |
| `notebooks/02_baseline.ipynb` | baseline and 2023 validation score |
| `notebooks/03_models.ipynb` | models compared on 2023, model selection |
| `notebooks/04_final_test.ipynb` | single test on 2024 and error analysis |
| `reports/` | figures and saved results |
| `report/Report_Group_XX.pdf` | final report (`report.md` is its source) |
| `ai_governance/` | `CONTRIBUTIONS.md`, `PROMPT_LOG.md`, `AI_AUDIT.md` |

## Run

```
pip install -r requirements.txt
cd notebooks
python -m nbconvert --to notebook --execute --inplace 01_prepare_data.ipynb 02_baseline.ipynb 03_models.ipynb 04_final_test.ipynb
```

Or open them in Jupyter and run them in order. Split by target date: train 2020–2022, validation 2023, test 2024 (used once, in notebook 04).
