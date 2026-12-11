# Governed Alpha Factory

**Runnable study on licensed real data (aggregates public).** [Source](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory) · [Methods](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/docs/METHODS.md) · [Pre-registration](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/docs/PREREGISTRATION.md) · [Holdout protocol](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/docs/HOLDOUT.md) · [Complete report](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/reports/REPORT.md)

**Question:** When many equity signals can be tested cheaply, which deserve belief, and does enforcing that belief improve an out-of-sample portfolio?

I evaluate 13 published cross-sectional factors on a point-in-time CRSP / Compustat / I/B/E/S panel (U.S. top 3,000, 2000–2024). Every trial is recorded, and significance is judged against the trial count (Harvey-Liu-Zhu, Benjamini-Yekutieli, Romano-Wolf, Deflated Sharpe). Three admission rules are compared under pre-registered rules, and the holdout is opened once behind a git-tagged freeze.

## Read the evidence

Research (2000–2015): 13 trials, 4 single-test passes, 1 survivor of every correction (gross profitability, t = 3.73, FF5+UMD alpha t = 4.45). Validation (2016–2020): the governed set leads (IR 1.04 vs 0.68 and 0.45), and the rejected asset-growth factor turns negative. Holdout (2021–2024, 48 months): governed 0.48, naive 0.75, kitchen sink 0.80. **The primary comparison remains inconclusive.** The paired differences have absolute *t*-statistics below 0.8. These IRs use the corrected flat-cost convention and the original frozen portfolios.

## Contribution and skills

Point-in-time data engineering · multiple-testing inference · factor spanning regressions · correlation-capped portfolio construction · research protocol. This implementation was independently written for the public portfolio with AI assistance. Original employer/contest sources are excluded.

![Combined portfolios by admission rule](../assets/governed-alpha-factory-result.png)

## Extensions

**Option-implied signals.** Four published OptionMetrics signals were [pre-registered](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/docs/PREREGISTRATION_OPTIONS.md) and judged jointly with the equity factors (N = 17). The call-put IV spread (net t = 6.60) and IV skew (t = 4.23) pass every correction. Both fail the pre-specified one-month-lag timing check and are unstable out of sample. [Options report](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/reports/options/REPORT_OPTIONS.md)

**Measured transaction costs.** Stock-level effective spreads from WRDS Intraday Indicators replace the flat 10 bp. Slow factors barely move, short-term reversal loses most of its net return, and gross profitability's admission becomes cost-sensitive at the margin. This work exposed a double-count of flat costs in the first release. The [erratum](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/reports/costs/REPORT_COSTS.md) documents the revised costs and the frozen portfolio definitions.

**Machine-learning combination.** Walk-forward ridge and LightGBM models combine all 17 signals at the stock level, net of measured costs. LightGBM is the most accurate model and is selected on validation, yet every combination loses money in 2016–2020 while the single-factor governed portfolio earns IR 0.99. The reused 2021–2024 window favours GBM (IR 1.05 vs 0.43). The two windows disagree, and the report says so. [ML report](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/reports/ml/REPORT_ML.md)

**One-shot 2025 test.** Every selection, weight and model was frozen and git-tagged before any 2025 data was downloaded. 2025 CRSP comes from the new CIZ format, validated row by row against the 2024 overlap. Every frozen portfolio lost money as the profitability premium reversed (RMW −13%). The equity portfolios fell 16–19% net and the ML combinations 4–6%. The governed portfolio lost less than naive and kitchen sink; GBM lost less than governed and beat the equal-weight composite for the third window in a row. With 12 months nothing is significant, as was stated in advance. [2025 report](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/reports/fresh2025/REPORT_FRESH2025.md)

## What to inspect

Start with the report, then the pre-registration and the tagged commit history. The look-ahead corruption test is in tests/. Licensed WRDS rows are not published; the reported statistics are portfolio-level aggregates. Fama-French benchmarks come from the public Ken French library.

[Research directory](../README.md)
