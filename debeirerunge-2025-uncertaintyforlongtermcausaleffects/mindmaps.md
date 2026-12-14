<!-- Markmap / XMind / Obsidian-compatible outlines for DebeireRunge_2025_uncertaintyForlongtermcausaleffects.pdf -->

# Uncertainty of long-run causal effects
## Question
- Local effects of sustained forcing — Effect on each grid point, not just aggregates.
- With uncertainty bounds — Confidence intervals and significance per point.
## Data
- Synthetic SAVAR systems — 5 modes, 600 grid points, T = 500 default.
  - Exp. 1: 250 realizations each — Vary T, modes, links, autocorrelation, grid, noise.
  - Exp. 2: 100 models — T from 100 to 20,000; W known.
- Po Valley NO2 satellite field — 1996-2017, 0.25° grid, quarterly.
- Italian economic series — VA-EG and FCE-HWE from ISTAT, 88 quarters.
## Methods
- SAVAR model — VAR on modes mapped to grid via weights W.
- Long-run effects formula — Ψ∞ = (I − W⁺ΣA W)⁻¹.
- Sensitivity — Regional mean response per unit forcing.
- Delta-method asymptotics — Normal limit for CIs.
- Weights: PCA vs Varimax — Dimension reduction to modes.
- Coefficients: VAR vs PCMCI-CCM — Full model vs causal links only.
- Four bootstrap variants — Residual or covariance resampling; standard or Hall percentile.
## Findings
- Varimax-PCMCI-CCM most accurate — Lowest MAE in most settings (Fig. 2).
- Bootstrap undercovers at T = 100 — ~75% vs 90% nominal (Fig. 5).
- Asymptotic CIs conservative at large T — Wider with PCMCI-CCM.
- NO2 sensitivity 0.04 and 0.02 — VA-EG and FCE-HWE, significant.
- Effects concentrated in cities — Sparse significance maps (Fig. 10).
## Contributions
- Grid-level LREs and sensitivity — New explicit formulas.
- Analytic uncertainty — Asymptotic distributions.
- Benchmark of pipelines and CIs — Synthetic ground truth.
- Open code and data — GitHub repository.
## Limitations
- Weight uncertainty ignored — CIs cover only VAR coefficients.
- No hidden variables allowed — Causal sufficiency assumed.
- Linear, stable, stationary — Equilibrium after forcing assumed.
- Short real sample — 88 quarters; no sample splitting.

---

# Methodology
## Hypotheses
- Local effects follow from aggregate dynamics — Emergent mode-level links drive grid-level response.
- Causal sparsity improves estimates — Removing spurious coefficients reduces error propagation.
- Economic activity raises NO2 — Prior evidence from crisis periods.
## Research design
- Analytic derivation — Equilibrium mean before vs after forcing.
- Simulation with known truth — SAVAR data, one parameter varied at a time.
- Coverage study for CIs — Share of 90% CIs containing the truth.
- Illustrative real application — No ground truth available.
## Data preparation
- Quarterly averaging of NO2 — Match economic data frequency.
- Linear detrending and standardization — All seven series.
- ADF stationarity tests — Before VAR modelling.
- Seasonal dummies — Centered quarterly dummies.
## Estimation / identification
- Estimate weights W — PCA-Varimax, 5 components ~90% variance.
- Find causal parents — PCMCI (synthetic) / PCMCI+ (real).
- OLS on parents (CCM) — Coefficient matrix A.
- Plug into formulas — LREs and sensitivity.
- Contemporaneous links restricted — Only economy -> NO2 allowed.
## Validation & robustness
- MAE vs true sensitivity — 250 realizations per setting.
- Empirical coverage of CIs — 100 models, T = 100-20,000.
- Asymptotic vs bootstrap maps — Compare significant cells.
- Alternative component numbers — Qualitatively similar results.
## Inference & interpretation
- One-sided 10% significance — Per grid point.
- Use both CI types — Bootstrap and asymptotic side by side.
- Map local effects — Urban hot spots, small negative artefacts.
