<!-- Markmap / XMind / Obsidian-compatible outlines for Magzumov_2025_CointegrationandCausality.pdf -->

# Causality tests for mining
## Question
- Correlation is not enough — Instantaneous, symmetric, can be spurious
- Which variables lead which? — Direction and lag of relationships
- Which test works best? — Compare cointegration, GC, TY, VLGC
## Data
- Case 1: nickel market
  - 198 monthly obs, 2005-2022 — Oct 2005 - Mar 2022, CPI-deflated
  - Cu, Pb, Zn, Brent oil — LME and EIA prices
  - Aus, Can, US 10y bonds — Nickel-producer economies
  - Coffee as placebo — Should show no causality
- Case 2: mine and SAG mill
  - Ore type and hardness — Geology, not controllable
  - Blast fragmentation sizes — F80, fines, intermediate, coarse
  - Mill operating variables — Power, pressure, rotation, crusher, recycle
## Methods
- ADF unit-root tests — Decide levels vs differences
- Lag choice AIC/BIC/HQ — Lag 2 (Case 1), lag 1 (Case 2)
- Johansen cointegration — Trace and max-eigenvalue
- Granger causality (F-test) — Pairwise, on differenced data
- Toda-Yamamoto (Wald) — VAR(k + dmax) in levels
- Variable-lag GC — Dynamic time warping alignment, BIC
## Findings
- 4 cointegrating vectors (trace) — Long-run links among 9 prices
- Zn and bonds lead Ni — Agreed by GC, TY and VLGC
- Coffee placebo: no link — Supports test validity
- GC finds most links — TY and VLGC are stricter
- Mill variables drive throughput — Rotation, power, crusher output (TY)
- Intrusive B -> throughput (VLGC) — Missed by GC and TY
## Contributions
- Four-test comparison in mining — Same data, different answers
- First VLGC use in minerals — Variable lags via DTW
- Operational causality example — Plant data, not just prices
## Limitations
- Bivariate tests only — Omitted common drivers
- No multiple-testing control — Many pairwise p-values
- Some method claims imprecise — TY is linear and parametric
- Case 2 details missing — Frequency, sample size, confidential

---

# Methodology
## Hypotheses
- H0: X does not GC Y — Lagged X adds nothing to Y forecast
- H0: no cointegration (rank 0) — No long-run equilibrium
- Placebo hypothesis — Coffee should not cause nickel
## Research design
- Two case studies — Market prices and plant operations
- Target variable per case — Nickel price; SAG throughput
- Four tests on same data — Compare agreement and disagreement
## Data preparation
- CPI deflation, US$ — Base March 2021 (Case 1)
- ADF in levels and differences
  - Case 1: all I(1) — Stationary after differencing (Table 1)
  - Case 2: all I(0) — Stationary in levels (Table 8)
- Correlation matrices — Benchmark to compare with causality
## Estimation / identification
- Lag selection
  - Case 1: AIC 6, BIC/HQ 2 — Lag 2 chosen (Table 2)
  - Case 2: AIC 2, BIC/HQ 1 — Lag 1 chosen (Table 9)
- Johansen VECM rank — Trace test preferred (small sample)
- GC restricted vs unrestricted — F-test on SSR difference
- TY: VAR(k + dmax), Wald on k lags — Valid for I(0), I(1), cointegrated
- VLGC: DTW alignment + BIC — R package VLGC
## Validation & robustness
- Placebo variable — Coffee: no causality found
- Cross-test agreement — Links found by several tests
- Trace vs max-eigenvalue — 4 vs 2 cointegrating vectors
## Inference & interpretation
- Bond links possibly spurious — 2008 flight-to-safety story
- Controllable vs uncontrollable — Mill settings vs geology
- Use tests jointly — Each has strengths and weaknesses
