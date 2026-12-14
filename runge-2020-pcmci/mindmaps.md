<!-- Markmap / XMind / Obsidian-compatible outlines for Runge_2020_PCMCI+.pdf -->

# PCMCI+ (2020)
## Question
- Find lagged and same-time links — Contemporaneous links appear when sampling is coarser than causal delays
- Under strong autocorrelation — Ubiquitous in temperature, prices, etc.
- Causally sufficient case — No hidden common drivers assumed
## Data
- Simulated additive SCMs — Autoregression + floor(1.5N) cross-links, 30% contemporaneous
- Linear Gaussian setup — Main results, Fig. 2
- Mixed-noise and nonlinear setups — Weibull noise, nonlinear f2 links; SM figs. S2-S3
- 500 realisations per setting — Vary a, N, T, tau_max
## Methods
- Phase 1: lagged skeleton — Condition on strongest p lagged adjacencies only
- Phase 2: contemporaneous MCI — Condition on lagged drivers of both variables
- Orientation: collider + rules — PC-stable collider phase, majority/conservative rule, R1-R3
- Baselines
  - PC algorithm (PC-stable) — Same orientation rules, full subset search
  - GCresPC — Granger VAR then PC on residuals
  - VAR-LiNGAM — Non-Gaussian SCM approach, LASSO pruning
## Findings
- Contemp. recall about 2x others — ~70% vs 15-45% across N at a = 0.95
- Recall rises with autocorrelation — Inset slope +25 vs PC -14
- FPR held near 0.3% — PC, GCresPC, LiNGAM inflate in some regimes
- Runtime far below PC — +0.52 vs +5.75 s per variable
- Precision drops more with N — PCMCI+ orientation precision falls faster than PC's
## Contributions
- Cascade-of-errors diagnosis — Missed links in PC lead to false links later
- Effect-size theorem (Thm. 4) — MCI > PCMCI+0 for contemporaneous links at p = 0
- Soundness, completeness, order independence — Theorems 1-3
## Limitations
- No hidden confounders allowed — Addressed by LPCMCI
- Only Markov equivalence class — Isolated same-time links can stay unoriented
- FPR control not proven — Shown empirically; conjectured
- Simulations only — No real-data application in the paper

---

# Methodology
## Hypotheses
- Low effect size causes PC's failure — Min over many conditioning sets becomes tiny under autocorrelation
- Conditioning on both pasts raises effect size — Removes autocorrelation noise from both sides
- Autocorrelation can aid orientation — Creates X(t-1) -> X(t) - Y(t) triples
## Research design
- Toy example (Fig. 1) — 9-variable linear model, a = 0.95, 500 runs
- One-at-a-time parameter sweeps — a, N, T, tau_max around N=5, T=500, a=0.95
- Three noise/link setups — Linear Gaussian, linear mixed, nonlinear mixed
## Data preparation
- Stationary models only — Non-stationary draws discarded
- Coefficients ±[0.1, 0.5] — Noise SD in [0.5, 2]
## Estimation
- Alg. 1 lagged phase
  - Start from all lags to tau_max — Candidate set B(t)
  - Test given strongest p — Remove if p-value > alpha_PC; re-sort by min statistic
- Alg. 2 contemporaneous phase
  - Fully connect same-time variables — Keep lagged links from Alg. 1
  - Iterate contemporaneous subsets S — Add lagged sets of both variables as conditions
- Collider and rule orientation — Majority rule; conservative rule for adjacency faithfulness
- CI tests — ParCorr (linear), GPDC (nonlinear)
## Validation & robustness
- Adjacency TPR/FPR by link type — Lagged, contemporaneous, auto
- Orientation recall/precision — Contemporaneous links only
- Conflicting-link fraction — Inconsistent orientations
- ANOVA slope insets — Baseline value plus change per parameter unit
- Runtime with 90% range — Xeon Platinum 8260
## Inference & interpretation
- Output is a CPDAG — Some same-time links stay o-o
- Conservative p-values per link — Max p-value over all tests
- Link strength from test statistic — Value at the max p-value
