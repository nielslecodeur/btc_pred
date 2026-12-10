# Forecasting Next-Day Bitcoin Transaction Fees

**Niels Hallgren & Anselme Audinos** · ESILV A4 · Machine Learning project, final report

Code and data: <https://github.com/nielslecodeur/btc_pred>

## 1. Context and research question

Sending bitcoin costs a fee, and the same payment can cost several times more on one day than on another. When many users want to get into the next block, the ones in a hurry bid higher. A wallet that could say "fees will probably be lower tomorrow" would help users choose when to send.

We treat this as a regression problem. Every evening, we predict the next day's **average fee per transaction across the whole network**, in satoshis (1 BTC = 10^8 sat).

**Research question.** *Can recent fees and network activity predict tomorrow's average fee more accurately than simply using today's fee?*

The model is useful only if it has a smaller mean absolute error than "same as today" on the 2024 test year, which we keep aside until the end.

## 2. Data

**Source.** Coin Metrics Community API, daily BTC metrics from 1 January 2020 to 31 December 2024 (1,827 days). We use two columns: `FeeTotNtv` (total fees of the day, in BTC) and `TxCnt` (number of transactions of the day). The data is free to use and the download link is in the README; `01_prepare_data.ipynb` downloads it if the raw file is missing.

**Target.** `fee_t = 10^8 × FeeTotNtv_t / TxCnt_t` (sat per transaction).

**Checks.** 1,827 rows, no duplicate or missing dates, no missing values, no day with `TxCnt = 0`. Nothing had to be imputed.

**Inputs.** For each target date we keep the fee and the transaction count of the 7 previous calendar days (14 values). The lags are computed on a complete calendar index, so lag k is always exactly k days back. The first 7 target dates of 2020 have no full history and are removed. Final dataset: 1,820 rows.

**Split by target date, never shuffled.**

| Split | Target dates | Rows | Use |
| --- | --- | --- | --- |
| Train | 2020–2022 | 1,089 | fitting |
| Validation | 2023 | 365 | choosing models and settings |
| Test | 2024 | 366 | final score, used once |

**What the series looks like.** On the training period the median fee is 7,971 sat/tx and the maximum 112,514 sat/tx (21 April 2021), 14 times the median. A few days dominate the picture. Around that April 2021 peak, transaction counts *fell* (to 0.7–0.8 times their median) while fees jumped, so a spike is not simply "more transactions".

![Average fee per transaction, training period](../reports/fee_train.png)

**Limitation found later.** The number of transactions per day is not stable across years. Its median is 275k in 2020–2022, 407k in 2023 and 510k in 2024. This shift turned out to be the main obstacle for the model we had planned (section 5).

![Daily transaction count. The 2023–2024 values are far above the training range.](../reports/txcnt_shift.png)

## 3. Machine learning problem and evaluation

- **Task:** regression, one step ahead.
- **Output:** the average fee on day t+1, in sat/tx, using only data up to day t, plus the weekday of day t+1 (known in advance).
- **Main metric:** MAE in sat/tx. It is in the same unit as the target and a wallet user can read it directly. We also report the median absolute error, since the MAE is driven by a few spike days.
- **Additional checks on the test year:** MAE month by month, a weekly block bootstrap of the MAE difference, the error on spike days, and the accuracy of the predicted direction (up or down), which is what a wallet would actually use.

## 4. Baseline

**Baseline:** tomorrow's fee = today's fee. It needs no training and is hard to beat on a series that moves slowly most of the time.

On the 2023 validation set (365 days): **MAE 3,125 sat/tx**, median absolute error 1,257 sat/tx, for a mean fee of 13,289 sat/tx. The 10 worst days produce 25% of the total error. The largest error is on 8 May 2023: the fee went from 68,677 to 109,477 sat (+59%) while the number of transactions fell by 7%. The baseline is always one day late: it misses the start of a spike, then misses again when fees fall back.

## 5. Models and experiments (validation 2023)

All models are trained on 2020–2022 and scored on 2023 (`03_models.ipynb`).

### 5.1 The model planned in Week 1 fails

A linear regression on the 14 raw inputs gets **5,340 sat/tx, 71% worse than the baseline**. Without the transaction counts it gets 3,163, about the baseline level. The model learnt coefficients for `TxCnt` values between 124k and 402k, then received values up to 725k in 2023: every prediction is shifted. This is a distribution shift, not a lack of data.

### 5.2 Predicting the change instead of the level

To make the inputs comparable across years we changed the formulation:

- **Target:** `log(fee_t / fee_{t-1})`, the relative change from yesterday. The forecast is `fee_{t-1} × exp(prediction)`. Since the prediction is made on a log scale, `exp` gives a median-type forecast, which is what minimises the MAE.
- **Fee inputs:** `log(fee_{t-k} / fee_{t-1})` for k = 2..7.
- **Transaction inputs:** `log(TxCnt_{t-k} / mean of the last 7 days)`.
- **Weekday** of the target date, one binary column per day (Sunday as reference).

The weekday matters a lot. On the training period the median change is +17% on Monday, -19% on Saturday and -9% on Sunday: fees are lower at the weekend, when there is less activity, and come back on Monday.

![Median fee change by weekday, training period](../reports/weekday_effect.png)

### 5.3 Candidates and results

| Model | Validation MAE (sat/tx) | vs baseline |
| --- | --- | --- |
| **Ridge, fee ratios + weekday, alpha = 0.1** | **2,858** | **-8.5%** |
| Ridge, fee ratios + weekday, alpha = 1 | 2,859 | -8.5% |
| Ridge, fee ratios + weekday + transaction ratios, best alpha (10) | 2,877 | -7.9% |
| Gradient boosting (depth 2, lr 0.1, absolute loss), best of 8 settings | 2,896 | -7.3% |
| Weekday-adjusted baseline (today × median change of the weekday) | 2,929 | -6.3% |
| Baseline: today's fee | 3,125 | 0 |
| Linear regression, 7 fee lags only | 3,163 | +1.2% |
| Mean of the last 7 days | 4,592 | +46.9% |
| Linear regression, 14 raw inputs (Week 1 plan) | 5,340 | +70.9% |

What we take from this table:

- The **weekday** gives most of the gain: a rule with 7 numbers already wins 6.3%.
- **Transaction counts do not help**, even in relative form. This is consistent with the April 2021 and May 2023 spikes, where `TxCnt` went down while fees went up.
- **Gradient boosting is not better than Ridge.** With about 1,000 training days and a weak signal, the more flexible model has nothing more to find.
- The Ridge result barely moves between alpha = 0.1 and 10, so the choice is not a lucky setting.

**Selected model:** Ridge on fee ratios + weekday, alpha = 0.1 (lowest validation MAE). It is saved in `reports/model_selection.json` before the test notebook is run.

## 6. Final results on 2024

The selected model and the weekday-adjusted baseline are refitted on 2020–2023 with the same settings and scored once on the 366 days of 2024 (`04_final_test.ipynb`).

| Method | MAE (sat/tx) | Median abs. error | MAE vs baseline |
| --- | --- | --- | --- |
| Baseline | 3,479 | 776 | 0 |
| Weekday-adjusted baseline | 3,300 | 729 | -5.2% |
| **Ridge (selected)** | **3,185** | **712** | **-8.4%** |

The gain on the test year (-8.4%) is almost the same as on validation (-8.5%), which suggests we did not overfit the validation year.

**Is the gain stable?** The Ridge beats the baseline in **10 months out of 12** (it loses in January and May) and is closer to the truth on 58% of the days. Resampling whole weeks of 2024 (2,000 times) gives a 95% interval of **[-658, -17] sat/tx** for the MAE difference. The interval stays below zero, but its upper end is close to zero: the improvement is real but small.

![Monthly MAE on 2024](../reports/test_monthly_mae.png)

## 7. Error analysis

![Observed and predicted fees on 2024 (top, log scale) and zoom on the April 2024 spike (bottom)](../reports/test_predictions.png)

**Spike days.** We call a day a spike when the fee changes by more than 50% from the day before. There are 73 such days in 2024 (20% of the year), and they carry **70% of the baseline's total error**. The MAE on these days is 12,173 sat for the baseline and 10,855 for the Ridge. On the other days both are close (1,313 vs 1,274).

**The largest errors.**

- **20 April 2024:** the fee went from 45,123 to 191,304 sat. Both methods missed it completely (the Ridge even predicted a small drop, because the target was a Saturday). That day was the Bitcoin halving, which is also when the Runes protocol launched. Nothing in our inputs could announce it.
- **7 June 2024:** from 10,756 to 128,718 sat, with a transaction count of 250,713, less than half of the days before and after. We could not explain this day from our data and we did not remove it.
- **The day after each of these spikes**, the Ridge expects fees to fall back and does much better than the baseline (error of 93,863 vs 139,267 sat on 21 April). Most of the Ridge's gain on spike days comes from these "return to normal" days, not from anticipating the spikes.

Without 20 April, the ranking does not change (baseline 3,088, weekday baseline 2,885, Ridge 2,773).

**The wallet question.** On the 321 days where the fee moved by more than 5%, the Ridge predicts the right direction 65% of the time, against 54% for always guessing the most common direction. It predicts "up" too often (80 of the 172 down days are predicted up), mainly on weekdays where it expects the usual rise.

**What the model learnt.** With a flat previous week, the model predicts Monday +19%, Tuesday to Thursday +5 to +6%, Friday +1%, Saturday -18%, Sunday -10%. The coefficients on the fee ratios are small (between -0.05 and +0.06) and alternate in sign, so the shape of the last week adds little on top of the calendar.

## 8. Discussion and limitations

- **Small gain, mostly calendar.** The answer to our research question is "yes, but by a small margin". Most of the improvement comes from the weekly cycle, not from reading recent fees or network activity.
- **Spikes stay unpredictable with these inputs.** The large spikes come from events outside the series (halving, new protocols, token minting). A useful spike warning would need other data, for example the number of unconfirmed transactions waiting (mempool size) or announced events.
- **Non-stationarity.** Fee levels and transaction counts changed a lot between 2020 and 2024 (Ordinals and BRC-20 in 2023, Runes in 2024). Our relative features handle the level change, but a model trained today would need to be refitted regularly.
- **Daily average.** The target is a network average. A real wallet pays a fee per byte for one transaction at a given moment, which can differ from the daily average. Our result is about the general fee level, not about a specific transaction.
- **Uncertainty.** One test year and a weekly bootstrap give an interval that almost touches zero. More years of test data would be needed to be confident in the size of the gain.

## 9. Conclusion

We built a clean daily series of Bitcoin fees (2020–2024), set a "same as today" baseline, and found that the linear regression we had planned in Week 1 was 71% worse than this baseline because transaction counts shifted to a new range. Reformulating the problem as a relative change with a weekday effect gave a Ridge model that beats the baseline by **8.4% on the untouched 2024 test year**, consistently across months. The model is useful for a simple advice ("fees are usually lower at the weekend") but cannot anticipate the large spikes, which carry most of the error.

## Appendix: reproducibility and AI use

- Run `pip install -r requirements.txt`, then the notebooks `01` to `04` in order from the `notebooks/` folder. All paths are relative. The random seed of gradient boosting and of the bootstrap is fixed.
- We used an LLM assistant to draft parts of the code and text. The prompts and the mistakes we caught are documented in `ai_governance/PROMPT_LOG.md` and `ai_governance/AI_AUDIT.md`; module ownership is in `ai_governance/CONTRIBUTIONS.md`.
