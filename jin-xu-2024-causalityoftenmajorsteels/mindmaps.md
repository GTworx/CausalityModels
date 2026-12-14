<!-- Markmap / XMind / Obsidian-compatible outlines for Jin_Xu_2024_CausalityOfTenMajorSteels.pdf -->

# Causal graph of steel prices
## Question
- Same-day causal links? — Contemporaneous, not lead-lag
- Which products dominate shocks? — Innovation accounting
- Why not Granger? — Predictive, misses same-day flows
## Data
- 10 Chinese steel price indices — Long, flat and tube products
- Daily, 2011-2021 — 2425 observations each
- Non-normal, I(1) — Jarque-Bera, ADF, PP, KPSS (Table 1)
- Nonlinear patterns — BDS test p-values near zero
## Methods
- VECM, lag 4 — Long run + short run
- Johansen trace + recursive — Rank r = 4, stable
- Exclusion and weak exogeneity tests — Restrictions on beta and alpha
- DAG on VECM residuals
  - PC algorithm — Fisher z conditional independence
  - LiNGAM — Non-Gaussianity orients edges
- Impulse responses, 500 days — Shocks identified by the DAG
## Findings
- Cointegration rank 4 — Products imperfect substitutes
- Wire excluded from long run — p = 9.6%
- Narrow strip weakly exogenous — p = 12.1%
- PC: cyclic graph — Two extra edges create a loop
- LiNGAM: 17-edge DAG — Seamless tube is root
- Plate, seamless tube, strip dominate — Largest impulse responses
## Contributions
- All 10 key products covered — No product-dimension omission
- PC vs LiNGAM comparison — Non-Gaussian identification
- Data-driven shock identification — Replaces Cholesky ordering
## Limitations
- Time-invariant VECM — Authors suggest time-varying VECM
- No lead-lag analysis — Authors suggest future work
- Joint test p = 4.9% imposed — Borderline restriction
- No IRF confidence bands — Dominance judged visually

---

# Methodology
## Hypotheses
- Prices are cointegrated — Shared long-run equilibria
- Some products lead same-day — Directed contemporaneous links
- Few products dominate shocks — Tested via impulse responses
## Research design
- VECM + DAG framework — Bessler-style innovation accounting
- Two DAG algorithms — PC and LiNGAM compared
- Daily data, 10 products — Full product coverage
## Data preparation
- Summary statistics — Table 1
- Unit-root tests — ADF, PP (null unit root), KPSS
- Normality tests — Jarque-Bera rejects normality
- BDS nonlinearity test — Dimensions 2-10
## Estimation / identification
- Lag 4 by AIC/BIC/HQ — VAR-in-levels lag
- Trace test r = 4 — Table 2
- Restrictions on beta, alpha
  - Exclusion test — Is variable in long run?
  - Weak exogeneity test — Does variable adjust?
- Residual correlation matrix V — Input to DAG search
- LiNGAM, prune factor 0.9 — Gives A matrix, eq. (8)
- Structural VAR from A — A X_t = Σ A_i X_t-i + v_t
## Validation & robustness
- Recursive cointegration — Rank stable over sample (Fig. 2)
- PC at 5 significance levels — 0.01% to 10%, same result
- Non-normal residuals check — Justifies LiNGAM
## Inference & interpretation
- 500-day impulse responses — Standardised by innovation s.d.
- Dominant products identified — Plate, seamless tube, narrow strip
- Policy and portfolio advice — Monitor the three products
