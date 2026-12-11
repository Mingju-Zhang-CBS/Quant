# Research Directory

Mingju Zhang · Columbia Business School MSFE, Class of 2027

I study how financial signals, pricing models and strategies hold up under explicit timing, cost and risk assumptions. The directory links nine runnable studies to their results, methods and code.

[GitHub profile](https://github.com/Mingju-Zhang-CBS/Mingju-Zhang-CBS) · [Portfolio preview](portfolio/README.md) · [Canonical catalog](project-catalog.json) · [Evidence standards](docs/EVIDENCE_STANDARD.md)

## Complete study collection

### Signals and model validation

| Study | Main finding | Evidence |
| --- | --- | --- |
| [Governed Alpha Factory](projects/governed-alpha-factory.md) | One factor passed every screen. The governed portfolio led in validation and ranked third in the frozen holdout. | [Corrected licensed aggregates](https://github.com/Mingju-Zhang-CBS/governed-alpha-factory/blob/main/reports/REPORT.md) |
| [Financial ML Validation](projects/financial-ml-validation.md) | Frozen CatBoost had higher log loss than the training-frequency baseline on historical confirmation dates. | [Public Treasury report](https://github.com/Mingju-Zhang-CBS/financial-ml-validation/blob/main/reports/real/REPORT.md) |
| [Financial Text Validation](projects/financial-text-validation.md) | The paired interval for text's incremental EUR/USD forecasting gain spans zero. | [Public FOMC/FX report](https://github.com/Mingju-Zhang-CBS/financial-text-validation/blob/main/reports/demo/REPORT.md) |

### Pricing, trading and rates

| Study | Main finding | Evidence |
| --- | --- | --- |
| [Derivatives Pricing Lab](projects/derivatives-pricing-lab.md) | Analytical prices agree with QuantLib on 1,296 fixed cases. Simulated hedges show a trade-off between P&L dispersion and trading costs. | [Numerical benchmark](https://github.com/Mingju-Zhang-CBS/derivatives-pricing-lab/blob/main/reports/quantlib/REPORT.md) |
| [Market Making Lab](projects/market-making-lab.md) | A wider quote policy trades less often and earns less in the primary price-sensitive scenario. | [Synthetic demand experiment](https://github.com/Mingju-Zhang-CBS/market-making-lab/blob/main/reports/demand/REPORT.md) |
| [Macro Rates Research](projects/macro-rates-research.md) | DV01 matching and prior-PCA hedges leave different residual curve risks. | [Model P&L on public curves](https://github.com/Mingju-Zhang-CBS/macro-rates-research/blob/main/reports/curve/REPORT.md) |

### Portfolio implementation and research tools

| Study | Main finding | Evidence |
| --- | --- | --- |
| [Systematic Strategy Lab](projects/systematic-strategy-lab.md) | The momentum edge over a shared-risk-budget control is inconclusive on the 2020–2025 TSP NAV window. | [Modeled allocation on public NAVs](https://github.com/Mingju-Zhang-CBS/systematic-strategy-lab/blob/main/reports/real/REPORT.md) |
| [Defined-Outcome Research](projects/defined-outcome-research.md) | An investor's remaining cap and downside depend on the entry date and the purchase cost. | [Issuer terms and model scenarios](https://github.com/Mingju-Zhang-CBS/defined-outcome-research/blob/main/reports/demo/REPORT.md) |
| [Agentic Quant Research](projects/agentic-quant-research.md) | The workflow records why proposals are rejected and retains a failed confirmation after selection is frozen. | [Offline synthetic run](https://github.com/Mingju-Zhang-CBS/agentic-quant-research/blob/main/reports/demo/REPORT.md) |

## Research map

These notes recover methods from earlier learning and experience; they are not additional empirical projects or redistributed course submissions.

- [Course-to-market connections, FX carry and crisis-research roadmap](cases/class-to-market.md)
- [Equity signals: risk adjustment, events and regularization](cases/equity-signal-research.md)
- [Financial data: identity, units and availability](cases/financial-data-engineering.md)
- [Financial text: raw-to-derived checks and event clocks](cases/financial-text.md)
- [Statistical learning foundations](cases/statistical-learning-foundations.md)
- [Trading and inventory risk](cases/trading-market-making.md)
- [Products and portfolio decisions](cases/products-portfolio.md)
- [Housing and credit](cases/housing-credit.md) · [Research systems](cases/research-systems.md)

### Execution and funding studies

The [Systematic Strategy Lab research tracks](https://github.com/Mingju-Zhang-CBS/systematic-strategy-lab#research-tracks) connect portfolio allocation with funded commodity rolls, quote-after-signal execution, and source timing. [Intraday source audit](https://github.com/Mingju-Zhang-CBS/systematic-strategy-lab/blob/main/docs/INTRADAY_EVIDENCE.md) · [Commodity joint stress](https://github.com/Mingju-Zhang-CBS/systematic-strategy-lab/blob/main/docs/COMMODITY_JOINT_STRESS.md) · [Cash-buffer admission](https://github.com/Mingju-Zhang-CBS/systematic-strategy-lab/blob/main/docs/COMMODITY_RESILIENT_ADMISSION.md)

## Reproduction & attribution

Start with a study README, then its methods, results and test directory. Default examples use lawful bundled inputs or simulation. CRSP and OptionMetrics workflows require the reader's own institutional access; original records and restricted derived outputs are excluded. Access does not imply redistribution rights. Historical splits do not create prospective unseen evidence from previously studied periods.

Mingju Zhang selected the portfolio questions and direction. Implementation, experiment design, tests and writing were AI-assisted; source coursework, collaborators, established methods and library authors retain their separate attribution. A recorded automated run does not establish unaided human mastery. Original employer, competition and group materials stay private.

[Canonical content catalog](project-catalog.json) · [Evidence standards](docs/EVIDENCE_STANDARD.md)
