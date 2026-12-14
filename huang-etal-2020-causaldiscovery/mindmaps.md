<!-- Markmap / XMind / Obsidian-compatible outlines for HUang_etal_2020_CausalDiscovery.pdf -->

# CD-NOD

Huang, Zhang et al., JMLR 2020

## Question
- Mechanisms change over time — Fixed-model methods give spurious edges
- Can change help? — Use distribution shift to find directions
- How do mechanisms change? — Low-dimensional driving force
## Data
- Synthetic graphs
  - 6 variables, 4-6 changing — Random DAGs, edge probability 0.3
  - Heterogeneous vs nonstationary — Domain jumps vs GP drift
  - N = 600-1500 — 100 realisations per setting
- Task fMRI — 25 ROIs, rest vs two tasks
- Stock returns
  - HK: 10 stocks — 10/2006-08/2010
  - US: 80 NYSE stocks — 07/2006-12/2009, 10 sectors
## Methods
- Phase I: skeleton + changes — PC with KCI test on V ∪ {C}
- Phase II: directions
  - Invariance rule — C → V_k − V_l triples (Alg. 2)
  - Independent changes — Kernel embedding + HSIC (Alg. 3)
  - Meek rules — Propagate remaining orientations
- Phase III: driving force — KNV = kernel PCA on embeddings
- Extensions — Lags, stationary confounders, FCMs
## Findings
- Best skeleton precision/F1 — vs PC, IB, MC (Fig. 8)
- Change detection F1 0.93-0.97 — Table 2
- Best orientation accuracy — vs window-based, IB, MC (Figs. 9-10)
- Crisis change points — Jul 2007, May 2008 in US stocks
- Finance/energy drive others — Banks lead in HK and US
## Contributions
- Surrogate index C — Theorem 1 guarantee
- Change as information — Independent-change principle
- Window-free nonparametric — No segmentation, no linearity
## Limitations
- Pseudo causal sufficiency — Confounders must be smooth in C
- No direction flips — Assumes directions stay fixed
- Cubic cost O(N³) — Kernel tests scale poorly
- No ground truth in real data — Plausibility judged by narrative

---

# Methodology
## Hypotheses
- Change is localised — Only a few mechanisms shift
- Changes are independent — P(cause) and P(effect|cause) vary separately
- Confounders depend on C — Pseudo causal sufficiency
## Research design
- Augmented graph — Add C, g(C), θ(C) to the DAG
- Synthetic benchmark — Known truth, four settings
- Real-data case studies — fMRI, HK and US stocks
## Data preparation
- Choose surrogate C — Time index or domain index
- Returns from prices — Linear interpolation of missing days
- Kernel hyperparameters — GP marginal likelihood; empirical widths
## Estimation / identification
- Skeleton via CI tests
  - V_i vs C — Dependence = changing mechanism
  - V_i vs V_j given S ∪ {C} — Removes change-induced edges
- Orientation
  - V-structures with C — C is never an effect
  - HSIC on module embeddings — Lower Δ = causal direction
- Driving force — Eigenvectors of Gram matrix M
## Validation & robustness
- Precision, recall, F1 — Skeleton, change detection, directions
- Competing methods — PC, IB, MC, windows, change-point, GP
- Sample size per domain — N0 = 10-100; +~5% from 40 to 60
## Inference & interpretation
- Identifiability conditions — Theorem 2; else CD-NOD equivalence class
- Soft intervention view — Nature's interventions reveal direction
- External validation — TED spread, stimulus timing
