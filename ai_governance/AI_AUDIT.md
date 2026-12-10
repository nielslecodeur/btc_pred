# AI audit: flaws caught in AI outputs

We used an LLM coding assistant (Claude) to draft code and text. Every number in the report comes from the notebooks, and every AI suggestion below was checked by running it. These are the concrete mistakes we found and how we fixed them.

## 1. The model proposed in Week 1 used raw transaction counts (methodology)

**What the AI produced.** The Week 1 plan, written with the assistant, proposed a linear regression on the 14 raw inputs (7 fee lags + 7 `TxCnt` lags).

**How we caught it.** On the 2023 validation set this model has an MAE of 5,340 sat/tx, 71% *worse* than the baseline (3,125). The same regression without `TxCnt` is back at 3,163. Plotting `TxCnt` showed why: the median daily count is 275k in 2020–2022 and 407k in 2023 (max 725k vs 402k). The coefficients were learnt on a range the 2023 data never stays in.

**Fix.** We predict the relative change `log(fee_t / fee_{t-1})` and express every input relative to recent values (`03_models.ipynb`, section 3). The 14-input model is kept in the comparison table as evidence.

## 2. Weekday encoded as a single number in a linear model

**What the AI produced.** The first draft of the feature function added the weekday as one column with values 0 to 6 and fed it to Ridge.

**How we caught it.** A linear model then forces Sunday's effect to be 6 times Monday's step, which makes no sense for a calendar effect. The median change per weekday (Monday +17%, Saturday -19%, Sunday -9%) is clearly not linear in the day number.

**Fix.** One binary column per weekday, Sunday as reference (`make_features` in notebooks 03 and 04).

## 3. Test scores computed during exploration (leakage risk)

**What the AI produced.** The quick exploration script that compared candidate models printed the MAE on 2024 (test) next to the MAE on 2023 for several of them.

**How we caught it.** Our protocol says the 2024 test set is used once, for the chosen model only. Looking at test scores while choosing models is a form of leakage, even if nothing is refitted on them.

**Fix.** Model choice was done only on the validation MAE, with a rule fixed in advance (smallest validation MAE). `03_models.ipynb` never scores the test set, writes the choice to `reports/model_selection.json`, and `04_final_test.ipynb` reads that file. We disclose here that a few test MAE values were seen during exploration; they did not change the selection rule, and the chosen model is the one with the best validation score.

## 4. Conclusion text did not match the numbers

**What the AI produced.** The first version of the conclusion in `03_models.ipynb` said the selected Ridge used `alpha = 1` "because it has the smallest validation MAE", with `alpha = 1` hard-coded in the saved selection.

**How we caught it.** After running the notebook, `alpha = 0.1` had the smallest MAE (2,858 vs 2,859). The difference is tiny but the sentence was false, and the final test would have used a setting that the text claimed was chosen by a rule it did not follow.

**Fix.** The selected model is now read from the sorted results table, the notebook asserts it is a Ridge, and the saved `alpha` comes from that row. The conclusion was rewritten after running.

## 5. A rounded figure in the report did not match the notebook (Anselme)

**What the AI produced.** The report draft said that on 8 May 2023 the baseline's prediction was 68,677 sat (the fee of 7 May).

**How we caught it.** Cross-checking the report against `02_baseline.ipynb` and the dataset: the fee on 7 May 2023 is 68,676.47 sat, which rounds to 68,676, and the notebook text already said 68,676. A one-unit rounding slip, but it was the only report figure that disagreed with a notebook, and the report is supposed to take every number from them.

**Fix.** The figure is corrected to 68,676 in `report/report.md` and the PDF is regenerated. Lesson: a figure typed by hand in a text cell or in the report can drift from the code, so every number was compared again with the notebook outputs.
