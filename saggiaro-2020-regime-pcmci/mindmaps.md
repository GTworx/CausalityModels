<!-- Markmap / XMind / Obsidian-compatible outlines for Saggiaro_2020_Regime-PCMCI.pdf -->

# Regime-PCMCI
## Question
- Causal links change with hidden regimes — Links can appear, vanish, flip sign or change lag depending on a persistent background state.
- Stationarity assumption fails — PCMCI and most methods assume one fixed graph over the whole sample.
- Learn regimes and graphs jointly — Goal: regime-assigning process Γ(t) plus parents and coefficients per regime.
## Data
- Synthetic 2-variable systems — T = 3000, 2 or 3 regimes, 40 switches, 100 realizations each.
  - Five change scenarios — Arrow direction, causal effect (strength), lag, sign of auto-link, sign of cross-link (Table II).
  - Heterogeneous noise tests — Different noise variances, Gaussian vs uniform noise (Appendix A).
- Synthetic 10-variable networks — T = 15000, 30 random cross-links, 70 realizations (Table VIII).
- ENSO and Indian rainfall — Monthly 1871-2016, 1740 values per series (Sec. V).
## Methods
- Cost functional with regime weights — Sum over time and regimes of γk(t) times squared prediction error (Eq. 4).
- Persistence constraint NC — At most NC switches per regime (Eq. 6).
- Step 1: PCMCI per regime — Find parents with PC1 + MCI using partial correlation, then OLS coefficients.
- Step 2: regime re-assignment — Linear program assigns each time step to the regime that predicts it best.
- Annealing restarts — Many random starts to escape local minima; best cost kept.
- AICc for number of regimes — Penalized fit picks NK at the plateau.
## Findings
- Structure changes well recovered — Regime error 3-6%, TPR ~1 (Table IV).
- Strength-only change fails often — 43% regime error, FPR 0.11 (Table IV).
- Works for 3 regimes, 10 variables — Tables VII and X.
- AICc plateaus at true NK — Fig. 9.
- Summer ENSO effect -0.4 — 70% of Jun-Sep months in the linked regime (Fig. 10).
## Contributions
- First regime-aware PCMCI — Discrete, persistent regimes learned from data.
- Flexible regime durations — Only the number of switches is bounded.
- Benchmark of regime-change types — Shows where the approach succeeds and fails.
## Limitations
- Linear models only — Partial correlation test and linear regression; nonlinear extension left for future work.
- NK and NC must be chosen — Needs domain knowledge of typical regime length.
- Non-convex, local minima — Best-fit run is not always the best regime estimate.
- No consistency proof — Asymptotic guarantees shown for PCMCI but not for Regime-PCMCI.
- No contemporaneous links, no hidden confounders — Assumes lagged effects and causal sufficiency.

---

# Methodology
## Hypotheses
- Piece-wise stationary causal graphs — Within each regime, parents and coefficients are fixed (Assumption 1).
- Finite number of persistent regimes — NK regimes, each lasting NM steps on average.
- Joint learning beats pooled analysis — Expect pooled PCMCI to miss or blur links.
## Research design
- Known-truth simulations — Generate data from Eq. 18 with known regimes and graphs.
- Vary one feature at a time — Direction, sign, lag or strength changes between regimes.
- Oracle baseline — PCMCI given the true regimes (superscript ref) = best achievable.
- Real case with known physics — ENSO-monsoon link expected only in summer.
## Data preparation
- Random regime sequences — 41 windows of 70-100 steps, T capped at 3000.
- Unit-variance Gaussian noise — Plus appendix tests with other noise.
- Rainfall anomalies — Seasonal climatology subtracted from AIR.
## Estimation / identification
- Random initial regime weights — γ(0) drawn at random per annealing run.
- PCMCI on each regime's subset — Time steps with γk(t) ≥ 0.5; ParCorr, α = 0.01, αPC = 0.2, τmax = 3.
- OLS link coefficients — Regress each variable on its detected parents (Eq. 12).
- Linear program for Γ — Minimize weighted prediction error subject to NC switches (Eq. 13).
- Iterate to convergence — Stop when Γ stops changing; NQ = 20 iterations usually enough.
- Keep lowest-cost annealing — NA = 50 random restarts (100 for ENSO).
## Validation & robustness
- Regime error Δγ% — Share of wrongly assigned time steps.
- TPR and FPR of links — Versus the oracle values with known regimes.
- Coefficient error Δφ% — Relative error of link strengths.
- AICc model selection test — NK = 1..5 tried for NK true = 2, 3 (Fig. 9).
- Noise robustness checks — σ² of X2 = 0.25, 0.5, 2.0; uniform noise (Tables XII-XIII).
- Runtime and convergence — Share of runs reaching a minimum; minutes to hours (Table XI).
## Inference & interpretation
- Read graphs per regime — Each regime gives its own causal network.
- Map regimes to calendar — Count months per regime to reveal seasonality.
- Average over top annealings — 13 best runs on real data, links above 0.1 shown.
- Domain knowledge still needed — To set NK, NC and interpret regimes.
