<!-- Markmap / XMind / Obsidian-compatible outlines for Gerhardus_Runge_2020_LPCMCI.pdf -->

# LPCMCI (2020)
## Question
- Causal discovery with hidden confounders — Lagged and contemporaneous links, latent drivers allowed
- Why FCI variants fail — Low recall under autocorrelation
- Goal: high recall, FPR control — Keep false positives at alpha
## Data
- Simulated linear SVAR models — 30% of variables hidden, 30% links contemporaneous
- Sweeps over a, N, tau_max, k — 500 realisations, T = 500
- Danube river discharges — 3 gauges, daily, 2017-2019
## Methods
- Effect-size theorem — Parents as default conditions raise min CI statistic
- Two design principles
  - Drop non-ancestor conditions — Only ancestors of A or B are needed to separate
  - Add known parents by default — S plus S_def = parents of A and B
- Middle marks and LPCMCI-PAGs — Edges keep a sound meaning at every step
- Iterative preliminary phase (k) — Learn parents, restart with them as defaults
- Final removal phases — Alg. S2 then S3 (like FCI's second phase)
- Baselines — SVAR-FCI, SVAR-RFCI with ParCorr
## Findings
- +0.4 contemp. orientation recall — k = 4 vs baselines, Fig. 2B
- Recall holds for high autocorrelation — Baselines collapse for a >= 0.5
- k = 1 gives biggest jump — Converges by k = 4
- Better FPR control at small N — Baselines inflate lagged FPR at N = 3
- Lower lagged precision at k = 0 — Precision cost before iterating
## Contributions
- Diagnosis: effect size, not dimension — Main cause of missed links
- New orientation rules — Applicable at any point, in any order
- Sound, complete, order-independent — Theorems 2-3
- Open-source baselines — Tigramite
## Limitations
- Faithfulness required — Adjacency-faithfulness version open
- Only equivalence class — Cannot separate all PAG members
- Worse for discrete / non-time-series — Inflated FPR for k = 4 there
- Real-data demo is small — One wrong arrow; stationarity doubtful

---

# Methodology
## Hypotheses
- Recall loss is an effect-size problem — Not mainly estimation dimension
- Parents as defaults raise effect size — Theorem 1 conditions i) and ii)
- Ancestors only: no spurious dependence — Lemma S4
## Research design
- Motivational toy (Fig. 1) — Latent confounder of X and Y, autocorrelation 0.9
- Simulation sweeps
  - Iterations k = 0..4 — Fig. 2A
  - Autocorrelation a — Fig. 2B
  - Number of variables N — Fig. 2C
  - Time window tau_max — Fig. 2D
- Real-data plausibility check — Danube network with known flow directions
## Data preparation
- Hide 30% of variables — lambda = 0.3 latent
- Stationary models only — Unstable draws discarded
- True PAG per tau_max — Target depends on time window
## Estimation
- Initialise complete LPCMCI-PAG — Lagged o-> with middle mark L, contemporaneous o-o with ?
- Preliminary phase x k — Remove edges, orient, keep parents, restart
- Final Alg. S2 + S3 — Remove remaining false links between non-ancestors
- Cap |S| at 3 in late phase — For runtime; defaults may add more
## Validation & robustness
- Adjacency TPR/FPR by link type — Lagged, contemporaneous, auto
- Edgemark recall and precision — Orientation quality
- Effect size and cardinality — Mechanism check for the theory
- Runtime with 90% range — Xeon Platinum 8260
## Inference & interpretation
- Output is a PAG — -> causal, <-> confounded, o marks undecided
- Bidirected = hidden common driver — Not a direct causal effect
- Interruptible with sound meaning — Middle marks keep claims valid
