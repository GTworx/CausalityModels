<!-- Markmap / XMind / Obsidian-compatible outlines for HaqueTopal_2015_RelationshipGoldandAU.pdf -->

# Gold price and AUD/USD
## Question
- Long-run gold-AUD link? — Cointegration between USD gold and AUD/USD.
- Direction of causality — Does gold drive AUD, AUD drive gold, or both?
- Correlation for valuation — Input for multi-uncertainty mine valuation.
## Context
- AUD is a commodity currency — Minerals exports ~AU$151 bn in 2013-14.
- USD revenue, AUD costs — Weak AUD cushions miners' margins.
- Dutch disease discussion — Booming mining sector crowds out others.
## Data
- Weekly averages 1996-2014
- Kitco spot gold, USD/oz
- RBA spot AUD/USD
- Nominal, natural logs — Also percentage log returns.
## Methods
- Unit-root tests
  - ADF — Levels non-stationary; differences stationary.
  - DF-GLS (ERS) — Lags 1-20 confirm I(1).
- Johansen trace test — 3 lags, one cointegrating vector.
- VECM — Long-run beta and adjustment speeds alpha.
- VAR Granger causality — Levels and returns, Wald chi-square.
- SVAR impulse responses — On first differences of logs.
- Spearman rank correlation — Lags 0, 3, 5.
## Findings
- Both series I(1)
- One cointegrating vector — Trace 18.87 > 18.17.
- Elasticity ≈ 0.5 — 1% gold -> 0.5% AUD rise.
- 1.9% weekly error correction — Through the exchange rate.
- Bi-directional Granger causality — Prices and returns.
- Spearman rho ≈ 0.91
## Contributions
- Long-sample weekly evidence
- Valuation-ready correlation input
## Limitations
- Bivariate, nominal only — Other commodities, rates, inflation omitted.
- Correlation on trending levels — Inflated; returns correlation not reported.
- No structural-break tests — GFC and mining boom inside sample.

---

# Methodology
## Hypotheses
- Gold and AUD/USD cointegrated
- Gold Granger-causes AUD/USD — Higher gold -> more exports -> stronger AUD.
- AUD/USD Granger-causes gold
- Strong positive correlation
## Research design
- Bivariate time-series design
- Long sample for accuracy — Authors argue longer data improves estimates.
- Standard Engle-Granger / Johansen workflow
## Data preparation
- Weekly averages of spot data
- Natural logs, nominal terms
- Log returns x 100 — For the returns VAR.
## Estimation / identification
- ADF and DF-GLS unit roots
  - Three ADF specifications — Trend, drift, no constant.
  - DF-GLS lags 1-20 — No trend and ERS specs.
- Johansen trace, lag 3
- VECM: alpha and beta — Beta normalised on exchange rate.
- Levels VAR per Sims — No differencing to keep cointegration info.
- SVAR for structural IRFs
## Validation & robustness
- VECM eigenvalue stability — One unit root imposed, rest inside circle (Table 8).
- VAR eigenvalue stability — Largest modulus 0.9998 (Table 10).
- Returns VAR replicates causality — Tables 11-12.
- Correlation at lags 0, 3, 5 — Unchanged ~0.91.
## Inference & interpretation
- Beta as elasticity — -0.50 -> 0.5% AUD per 1% gold.
- Alpha as correction speed — ~1.9% per week.
- Wald chi-square for causality
- Mining valuation implications — Correlation for ROV models, hedging.
