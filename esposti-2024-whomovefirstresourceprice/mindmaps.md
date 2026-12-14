<!-- Markmap / XMind / Obsidian-compatible outlines for Esposti_2024_WhoMoveFirstResourcePrice.pdf -->

# Who moves first?
## Question
- Is there price interdependence? — Within and across energy, metals and agriculture
- Which commodity moves first? — Identify the 'first mover' whose shocks reach others
- When are links active? — Date sub-periods of Granger causality
- Policy angle: inflation contagion — If one shock spreads, it can become generalised inflation
## Data
- 11 IMF commodity prices — Oil, gas, coal; aluminium, copper, zinc, nickel; wheat, corn, soy, beef
- Monthly 1980-2021 — 504 obs; natural gas 444 obs from 1985
- Nominal, not seasonally adjusted — Prices agents actually face; transformations tested later
- All series I(1) — ADFmax, DF-GLS, KPSS agree (Table 1)
## Methods
- Unit-root battery — ADFmax, DF-GLS, KPSS; drift and drift+trend
- LA-VAR(2+1) — Toda-Yamamoto / Dolado-Lutkepohl lag augmentation
- Robust Wald test — Heteroskedasticity-consistent, on the first 2 lags only
- Three window schemes
  - Forward expanding (FE) — Fixed start, growing end
  - Rolling (RO) — Fixed 72-month window moving forward
  - Recursive evolving (RE) — All start/end pairs; sup Wald per date
- Bootstrap critical values — 400 replications, size-controlled
## Findings
- Energy: oil -> coal <-> gas — Oil itself caused by nothing (Table 2)
- Metals: dense web — All metals caused by >= 2 others (Table 3)
- Agri: wheat <-> beef — Corn-soy weak, 5% only (Table 4)
- Mixed: wheat leads oil, copper — Oil leads nothing (Table 5)
- Links mostly episodic — Appear in spikes: 1980s, 2008, 2021
- Persistent exceptions — Oil->coal post-2008; copper->aluminium; wheat-beef post-2006
## Contributions
- Large heterogeneous set, 42 years — First such application of Shi et al. tests
- Dating of causal episodes — Structural vs occasional links
- Oil's role questioned — Agriculture as overlooked driver
## Limitations
- Linear predictive causality only — Not structural; misses nonlinear spike dynamics
- Bivariate/trivariate systems — Omitted drivers (rates, FX, demand) can confound
- Representative picks are judgmental — Copper, wheat chosen partly by relevance
- Many tests, no multiplicity control — Some 5% hits may be false positives

---

# Methodology
## Hypotheses
- H0: no Granger causality — Lags of p_j add no predictive power for p_i at any time
- H1: causality in some sub-period — Link may switch on and off
- Implicit: oil as first mover — Conventional view the paper tests
## Research design
- Within-group systems — Energy (3), metals (4), agriculture (4)
- Across-group system — Oil, copper, wheat representatives
- Levels and logs in parallel — Logs = elasticity-type reading
## Data preparation
- No deflating, no seasonal adjustment — Avoids transformation artefacts
- Unit-root battery
  - ADFmax — Forward + reverse ADF, more power
  - DF-GLS — GLS detrending, more power
  - KPSS — Null of stationarity, cross-check
- Result: all I(1) — Differences are stationary
## Estimation / identification
- Lag choice S = 2 — AIC said 4, BIC said 2; parsimony
- Augment by d = 1 lag — Extra lag not tested; keeps Wald chi-square valid
- Drift + trend always included — Avoids misspecification
- Sup-Wald over windows — FE, RO, RE sequences; RE preferred
- Min window 72 months — One-seventh of 504 obs
## Validation & robustness
- Bootstrap 95th/99th percentiles — 400 reps, controls size
- Residual serial correlation tests — Rejected for chosen lag
- Deflated by US CPI — Real prices (Table A5)
- Seasonally adjusted — Monthly dummies regression
- First-difference VAR(2) — Alternative to LA-VAR
- LA-VAR(4+2) — AIC lag length
- Log prices — Tables A1-A4, slightly weaker
## Inference & interpretation
- Full-sample sup tests — Is there causality at any time?
- Dating via RE sequence — Months where statistic > 95% CV
- Predictive, not structural — Useful for surveillance and forecasting
