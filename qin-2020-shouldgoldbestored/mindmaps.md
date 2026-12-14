<!-- Markmap / XMind / Obsidian-compatible outlines for Qin_2020_ShouldGoldBeStored.pdf -->

# Gold and geopolitical risk
## Question
- Store gold in chaotic eras? — Does gold rise when geopolitical risk rises?
- Two-way relationship — GPR -> gold and gold -> GPR.
- Time-varying or stable? — Is one full-sample answer valid?
## Theory
- CAPM with two trader types — Informed traders price GPR risk; feedback traders chase past prices.
- Predicts positive GPR -> gold — Total coefficient (1 - c·GP_{t-1}) > 0.
## Data
- Monthly 1979-2018, 480 obs
- GPR index, logged — Newspaper-based, 11 papers, measures intensity.
- Gold price, log returns — World Gold Council USD monthly average.
- Fat tails, non-normal — Jarque-Bera 1337.8 (GPR), 108.3 (gold).
## Methods
- Bivariate VAR, lag 2 (SIC)
- Bootstrap LR Granger test — Residual-based bootstrap, 10,000 reps.
- Parameter stability tests
  - Sup-F, Ave-F, Exp-F — Andrews (1993), Andrews & Ploberger (1994).
  - Nyblom-Hansen Lc — Random-walk parameter alternative.
- Rolling-window bootstrap causality — 24-month windows, Balcilar et al. (2010).
- Sum of rolling coefficients — Sign of effect with 90% bootstrap band.
## Findings
- No full-sample causality — p = 0.439 and 0.613 (Table 2).
- Parameters unstable — Sup-F system p = 0.004 (Table 3).
- Positive GPR->gold periods
  - 1998:M4-1999:M9 — Eritrea, Iraq strikes, Kosovo.
  - 2016:M12-2017:M9 — Terror attacks, North Korea.
- Negative GPR->gold periods
  - 2007 and 2010-11 — Economic crises lift gold while GPR is low.
  - 2013:M4-2014:M8 — GPR high, gold falls: dollar, taper.
- Gold->GPR positive — 1995-96 and 2014-15.
## Contributions
- Intensity index, not dummies
- Global perspective
- Time-varying, signed causality
## Limitations
- Bivariate model only — Dollar, rates, crises omitted from VAR.
- 10% significance, many windows — Multiple-testing risk.
- Narrative explanations post hoc — Events assigned after seeing results.

---

# Methodology
## Hypotheses
- H: GPR raises gold — From the CAPM-style model (Eq. 4).
- H: gold predicts GPR — Gold shocks affect national interests and uncertainty.
- H0 in each direction: no Granger causality
## Research design
- Bivariate time-series design
- Full sample, then sub-samples — Test stability before trusting full sample.
- Event narratives to interpret windows
## Data preparation
- Log GPR — Reduce heteroskedasticity.
- Log-difference gold — Remove non-stationarity; becomes returns.
- Normality check — Jarque-Bera rejects -> use bootstrap.
## Estimation / identification
- VAR(2) chosen by SIC
- Residual-based bootstrap LR — Shukur & Mantalos: better size/power in small samples.
- Rolling 24-month windows — T - l + 1 sub-samples, each re-tested.
- Bootstrap mean of summed coefficients — Sign and size of effect, 5th-95th percentile band.
## Validation & robustness
- Sup-F / Ave-F / Exp-F — Sudden vs gradual parameter change.
- Lc test — Random-walk parameters.
- Windows 20, 28, 32 months — Results consistent (note 6).
- 10,000 bootstrap repetitions
## Inference & interpretation
- Significant at 10% in rolling p-values — Figs. 2 and 4.
- Sign from coefficient sums — Figs. 3 and 5.
- Link to historical events — Wars, crises, Fed policy, dollar.
- Compare with CAPM prediction — Positive periods support it; negative ones contradict it.
