# Prompt log

The most important interactions with the LLM assistant. For each one: what we asked, which constraints we imposed (schema, assumptions, leakage guardrails), and what we kept.

The course asks for 4 to 6 entries, at least one per student. Entries marked TODO must be filled with the real prompts we used.

## 1. Week 2 data preparation spec (Niels)

**Prompt (summary).** The Week 2 task list (`week2.md`) was given as the instruction for the data preparation notebook. *(Niels: check this against what you actually sent and paste the real prompt.)*

**Constraints imposed.**
- Schema: one row per `target_date`, columns `actual_fee_sat`, `fee_lag_1_sat` … `fee_lag_7_sat`, `txcnt_lag_1` … `txcnt_lag_7`, `split`.
- Unit: satoshis per transaction everywhere, `100_000_000 * FeeTotNtv / TxCnt`.
- Leakage: lags computed on a complete calendar index so that lag k is exactly k days back; split assigned by target date; 1 January 2023 used as a worked example (inputs 25–31 December 2022).
- Checks: 1,827 raw rows, no missing or duplicate dates, days with `TxCnt = 0` flagged.

**What we kept.** The notebook and the asserts on the 1 January 2023 example. We checked the median (7,971) and the maximum (112,514 on 21 April 2021) against the Week 1 figures.

## 2. Finishing Weeks 3 and 4 (Niels)

**Prompt (translated from French).** "We are doing the project on the GitHub repo [link] [course PDF]. Finish the project, don't make it look too AI-written, and give me a summary of what you did at the end."

**Constraints imposed.** Few in the prompt itself; the constraints came from the repository: the chronological split of `week1.md` (train 2020–2022, validation 2023, test 2024 used once), the MAE metric, and the baseline of `02_baseline.ipynb` as the score to beat.

**What we kept.** Notebooks 03 and 04 and the report draft, after the corrections listed in `AI_AUDIT.md` (entries 2 to 4). Lesson: this prompt was too loose. The leakage problem in audit entry 3 would probably have been avoided by stating "never compute any metric on 2024 before the model is frozen" in the prompt.

## 3. Baseline notebook (Anselme)

**Prompt (reconstructed from memory, the original wording was not kept).** I asked the assistant to write `02_baseline.ipynb` from the Week 2 task list in `week2.md`: a "same as yesterday" baseline scored on the 2023 validation set, with a hand check and an analysis of the largest error.

**Constraints imposed (as visible in the final notebook).**
- `prediction_sat = fee_lag_1_sat`, nothing is trained.
- Only the 2023 validation dates are scored, and 2024 stays untouched.
- Hand check: prediction 8,000, actual 7,500, absolute error 500.
- Leakage check: `fee_lag_1_sat` must equal the fee of the previous calendar day.
- Report the MAE, the median absolute error and the share of the error due to the ten worst days.

**What we kept.** The notebook, with a MAE of 3,125 sat/tx on 2023 as the score to beat.

## 4. Final review of the project (Anselme)

**Prompt (summary).** I asked the assistant to review the final branch, check that the notebooks reproduce the report numbers, and fix what it found: a wrong figure in the report, the AI audit entry, and the contributions file.

**Constraints imposed.** Do not invent prompts or results; every figure must match a notebook output; the 2024 test set must stay untouched.

**What we kept.** The corrected figure (68,676 instead of 68,677), the audit entry 5 and the updated contributions table.

## 5. TODO (optional)
