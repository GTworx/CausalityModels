<!-- Markmap / XMind / Obsidian-compatible outlines for Butler_2026_TSCasualDiscovery.pdf -->

# Time-series causal discovery

Butler et al. 2026 tutorial

## Question
- How to navigate TSCD? — Fragmented field across communities
- Which method when? — Match assumptions to the problem
## Foundations
- Graph types
  - Full graph — All variables at all times; intractable
  - Summary graph — Who causes whom, no lags; may have cycles
  - Window graph — Minimal time span; default representation
- Interventions & do-operator — do(X_t = x) clamps X and cuts incoming edges
- Three definitions — Predictive, coupled dynamics, structural
- Core assumptions
  - Causal sufficiency — No hidden common causes
  - Faithfulness — Independence implies graph separation
  - Causal stationarity — Same mechanism at all t
## Methods
- Predictive causality
  - Granger causality — Does X's past reduce Y's prediction error?
  - Transfer entropy — Uncertainty reduction; nonparametric GC
- Dynamical systems
  - Convergent cross mapping — Takens' embedding; reverse cross-map
- Structural causality
  - Constraint-based: PCMCI — PC1 parent preselection + MCI test
  - Function-based: VARLiNGAM, TiMINo — Non-Gaussian or additive-noise asymmetry
  - Score-based: DYNOTEARS — Continuous optimisation with acyclicity penalty
- Latent confounding — LPCMCI, SVAR-FCI, tsFCI output PAGs
## Best practices
- Hyperparameters — Window length Q, sampling rate
- Metrics — Precision, recall, F1, SHD, SID
- No free lunch — Assumptions always needed; some untestable
- Benchmarking — Simulated, semi-synthetic, real-world
## Applications
- Agriculture & Earth science — Wheat yields, precipitation, flash droughts
- Health & biology — ICU, EEG, gene networks
- AI systems — Causal inputs for neural models
## Limitations & outlook
- Selective coverage — Missing data, irregular sampling, non-stationarity excluded
- Methods underperform real benchmarks — e.g. CausalRivers
- New paradigms — Ordering methods, amortised, foundation models

---

# Methodology

How to do TSCD, as taught in the tutorial

## Hypotheses
- Define causation first — Predictive vs coupling vs interventional
- State assumptions — Sufficiency, faithfulness, stationarity, linearity, noise type
## Research design
- Pick graph representation — Summary vs window graph
- Match method to setting
  - Stochastic, no hidden drivers — GC, PCMCI, VARLiNGAM
  - Deterministic, low noise — Cross mapping (CCM)
  - Hidden confounders likely — LPCMCI, SVAR-FCI, tsFCI
  - Many variables — GC / DYNOTEARS scale better
## Data preparation
- Choose sampling rate — Avoid collapsing lags to zero-lag links
- Choose window length Q — Match longest physical delay
- Check scale sensitivity — DYNOTEARS not scale-invariant
## Estimation / identification
- Pairwise tests — F-test on lagged coefficients (GC)
- Conditional independence pruning — PCMCI: rival causes + cause's own history
- Asymmetry of noise — ICA un-mixing (VARLiNGAM); residual independence (TiMINo)
- Score optimisation — Least squares + L1 + h(W) acyclicity
## Validation & robustness
- Edge metrics — Precision, recall, F1
- Graph metrics
  - SHD — Count of edge insertions/deletions
  - SID — Count of wrong interventional predictions
- Benchmark ladder — Simulations diagnose; semi-synthetic/real prove impact
- Hyperparameter sensitivity — Vary α, τ_max, Q, ρ
## Inference & interpretation
- Graph is assumption-conditional — Unjustified if assumptions ignored
- PAG edges ≠ identified confounder — Only existence of hidden driver
- Use graph downstream — Effect estimation, feature selection, intervention planning
