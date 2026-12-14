<!-- Markmap / XMind / Obsidian-compatible outlines for Andreani_2025_TVGC_gold.pdf -->

# Gold, real rates, geopolitics
## Question
- Is gold still a real-rate hedge? — Rates rose sharply 2022-24 but gold did not fall (Fig. 1).
- Role of geopolitical risk — Does GPR change the gold-RER link, and do threats differ from acts?
- Direction of causality over time — Does RER drive gold, gold drive RER, or both, and when?
## Data
- Monthly 2001-2024, T=274
- Euro 10y real rate (RER) — Deflated by HICP; ECB Data Portal.
- Real gold price, log — USD price from Yahoo Finance, deflated by HICP.
- EURUSD control — Avoids omitted-variable bias from currency moves.
- GPR, threats, acts — Caldara & Iacoviello newspaper-based indices, divided by 100.
## Methods
- Unit-root checks — ADF and PP: GPR stationary; RER, gold, EURUSD have unit roots (Table 2).
- Rolling correlations — Positive gold-RER correlation after wars (Fig. 3).
- TVP-VAR-SV, 3 lags — Del Negro & Primiceri (2015) specification, Bayesian Gibbs sampling.
- Cholesky ordering — GPR -> EURUSD -> Gold -> RER.
- Impulse responses
  - Time-specific: 2016, 2020, 2022 — Calm market, COVID onset, Ukraine invasion.
  - Time-varying: 3, 6, 12 months — Short, medium, long horizons.
- Time-varying Granger causality — Shi, Phillips & Hurn (2018) recursive test, 5% and 10% critical values.
## Findings
- RER->gold flips sign ~2010 — Negative before, positive after (Fig. 5).
- GPR lifts gold, then reverses — Liquidity selling: 'cash is king'.
- Threats > acts for gold — GPRT persistent positive; GPRA slightly negative.
- Threats lower, acts raise RER — Flight to bonds vs inflation / risk premia.
- GPR Granger-causes gold since 2019
- No GPR->RER causality after 2016
## Contributions
- First TV-GC on gold-rates
- Euro-area real-rate perspective
- Threats vs acts decomposition
## Limitations
- Four-variable system only — No inflation expectations, US rates, equities or central-bank gold buying.
- Cholesky ordering assumptions — Results can depend on variable order.
- Contradictory TV-GC text — Text says both gold->RER and RER->gold at different points.
- Mostly visual inference — Results read from figures; few numeric effect sizes reported.

---

# Methodology
## Hypotheses
- Opportunity-cost link is unstable — Gold-RER relation should vary over time, not be constant.
- Geopolitics alters gold's role — GPR shocks change how gold and RER co-move.
- Threats and acts differ — Perceived risk vs realised conflict may act through different channels.
## Research design
- Observational macro-finance time series
- Two model versions — Aggregate GPR; GPRT + GPRA replacing GPR.
- Event dates as natural experiments — Jan 2016 (calm), Mar 2020 (COVID), Mar 2022 (Ukraine).
- Euro-area investor viewpoint — Euro real rate vs USD gold, with EURUSD control.
## Data preparation
- Deflate by HICP — Turns nominal gold and yields into real terms.
- Log real gold; GPR / 100 — Scaling only, no differencing.
- ADF and PP tests — Document unit roots; Bayesian TVP-VAR is run in levels anyway.
- Keep GPR outliers — Spikes are the geopolitical events being studied.
## Estimation / identification
- VAR with drifting coefficients — A_t follows a random walk.
- Stochastic volatility — Log shock volatilities follow random walks.
- Bayesian priors (Nakajima 2011) — Avoid the ML 'pile-up' problem when variation is small.
- Gibbs sampler, 30,000 draws — 3,000 burn-in discarded.
- Lag length p = 3 — One quarter; chosen by economic reasoning, not information criteria.
- Recursive Cholesky identification — Most exogenous first: GPR, EURUSD, gold, RER.
## Validation & robustness
- Geweke convergence diagnostics — Tables 3 and 4; one baseline parameter has p = 0.000.
- Inefficiency factors — Up to ~307 for volatility parameters.
- Gold priced in euros — Appendix Figs. 10-13, results largely unchanged.
- Several rolling windows for correlation — Fig. 3.
## Inference & interpretation
- Time-specific IRFs — Response paths at three chosen dates (Figs. 4, 6).
- Time-varying IRFs — Response at fixed horizon across all dates (Figs. 5, 7).
- TV-GC threshold crossing — Causality claimed when statistic exceeds 5% critical value (Figs. 8, 9).
- Economic narratives — Opportunity cost, flight to safety, cash-is-king, inflation risk premia.
