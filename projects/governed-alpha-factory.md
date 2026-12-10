# Governed Alpha Factory

**Runnable study on licensed real data (aggregates public).** [Source](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory) · [Methods](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/docs/METHODS.md) · [Pre-registration](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/docs/PREREGISTRATION.md) · [Holdout protocol](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/docs/HOLDOUT.md) · [Complete report](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/reports/REPORT.md)

**Question:** When many equity signals can be tested cheaply, which deserve belief, and does enforcing that belief improve an out-of-sample portfolio?

I evaluate 13 published cross-sectional factors on a point-in-time CRSP / Compustat / I/B/E/S panel (U.S. top 3,000, 2000–2024). Every trial is recorded, and significance is judged against the trial count (Harvey-Liu-Zhu, Benjamini-Yekutieli, Romano-Wolf, Deflated Sharpe). Three admission rules are compared under pre-registered rules, and the holdout is opened once behind a git-tagged freeze.

## Contribution and skills

Point-in-time data engineering · multiple-testing inference · factor spanning regressions · correlation-capped portfolio construction · research protocol. This implementation was independently written for the public portfolio with AI assistance. Original employer/contest sources are excluded.

![Combined portfolios by admission rule](../assets/governed-alpha-factory-result.png)

## Read the evidence

Research (2000–2015): 13 trials, 2 single-test passes, 1 survivor of every correction (gross profitability, t = 3.58, FF5+UMD alpha t = 4.15). Validation (2016–2020): the governed set leads (IR 1.01 vs 0.62 and 0.29), and the rejected asset-growth factor reverses sign. Holdout (2021–2024, 48 months): governed 0.44, naive 0.69, kitchen sink 0.66. **The pre-registered primary hypothesis is not supported**; the paired differences have |t| < 0.7, and the holdout lacks the power to rank the rules.

## What to inspect

Start with the report, then the pre-registration and the tagged commit history. The look-ahead corruption test is in tests/. Licensed WRDS rows are not published; the reported statistics are portfolio-level aggregates. Fama-French benchmarks come from the public Ken French library.
