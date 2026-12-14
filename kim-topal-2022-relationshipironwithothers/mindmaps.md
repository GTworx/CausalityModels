<!-- Markmap / XMind / Obsidian-compatible outlines for Kim_Topal_2022_RelationshipIronWithOthers.pdf -->

# Iron ore vs 12 commodities
## Question
- Long-run links with iron ore? — Is iron ore co-integrated with each of 12 commodity prices / index?
- Short-run responses and direction — Which prices adjust to disequilibrium and who Granger-causes whom?
- Motivation: mining NPV and portfolios — Price drives pit limits, NPV and portfolio mix of diversified miners
## Data
- Monthly 1990-2020, Indexmundi — About 30 years; exact observation count not reported
- Energy: oil, coal, LNG — Fuels for industry and steelmaking
- Base metals: Al, Cu, Ni, Zn, Sn, Pb — Industrial metals with end uses similar to steel
- Precious: gold, silver — Indicators of economic climate and risk appetite
- Metals price index (CPI) — Commodity Price Index for metals - not consumer prices
## Methods
- ADF unit-root test — Null: unit root. Lags 0-6; three test models (AR, AR with drift, trend-stationary)
- Johansen co-integration
  - Bivariate: iron ore vs each — Repeated for lags 0-45 months; h = 1 means co-integrated
  - Multivariate: all 13 series — Rank r = number of co-integrating vectors, for each lag
- VECM estimation — Log prices; α = speed of adjustment, β = long-run vector
- Granger causality — 2x2 VARs in levels, lags 0, 1, 2, 12, 18
## Findings
- All series non-stationary — ADF p from 0.12 to 0.99 (Table 2)
- Al and LNG co-integrate at most lags — 45/46 and 41/46 lag settings (Table 3)
- System rank cycles 2 to 10 — Peak of 10 at 20-27 months; sine fit (Fig. 1)
- Oil, coal, copper: significant VECMs — p < 0.05 for both α (Table 6)
- Elasticities 1.34, 1.29, 0.017 — β1 for oil, coal, copper
- Two-way Granger links — Iron ore ↔ coal, oil, copper at lags ≥ 1-12 (Tables 4-5)
## Contributions
- Broad commodity cross-section — 12 series covering a miner's portfolio
- Lag-scan of co-integration — Shows sensitivity of conclusions to lag choice
- Energy-lifecycle interpretation — Coal powers, copper wires, oil runs steel products
## Limitations
- Text and tables disagree — e.g. Granger lags, sign of α2, which 3 commodities persist
- Long lags overfit a 13-variable VAR — Parameters per equation can exceed observations
- Granger in levels, no breaks — Non-standard inference; pricing regime change not modelled
- Economic mechanism untested — Authors call for future economic analysis

---

# Methodology
## Hypotheses
- H1: series are I(1) — Prerequisite for co-integration
- H2: iron ore co-integrated with others — A stationary linear combination exists
- H3: short-run adjustment to equilibrium — Non-zero α in the VECM
- H4: mutual predictive causality — Lags of one price improve prediction of the other
## Research design
- Observational time-series study — No experiment; associations over 1990-2020
- Bivariate and multivariate views — Pairwise detail vs whole-market picture
- Sensitivity over 46 lag settings — Lag 0 to 45 months
## Data preparation
- Single source: Indexmundi — Consistent monthly nominal US$ prices
- Natural logs for VECM — β becomes an elasticity
- No deflation or break dummies — Nominal prices; 2005-2010 pricing shift not modelled
## Estimation / identification
- ADF in Excel — p > 0.05 → keep unit-root null
- Johansen trace / max-eigenvalue — MATLAB jcitest; h-values read via Table 1 rules
- VECM (Engle-Granger style)
  - α1 < 0, α2 > 0 required — Error correction pulls prices back to equilibrium
  - β normalised on iron ore — β = (1, −β1)
- Granger Wald tests — Statistic vs χ² critical value, e.g. 3.84 at 1 lag
## Validation & robustness
- Two methods must agree — Granger used to confirm VECM picks
- Lag-by-lag consistency — Pattern of co-integration across lags
- No out-of-sample test — No forecast evaluation or sub-sample stability check
## Inference & interpretation
- Oil, coal, copper interlinked with iron ore — Energy lifecycle of steel production
- 20-27 month market adjustment — Read from peak of multivariate rank
- Use for portfolio mix and NPV risk — Miners and commodity investors
- Causality = predictive, not structural — Granger ≠ economic causation
