<!-- Markmap / XMind / Obsidian-compatible outlines for Runge_etal_2019_PCMCI_org.pdf -->

# PCMCI (2019)
## Question
- Causal links in large time series — Which variables drive which, at what lag, with N in the dozens to hundreds
- Why Granger fails here — High dimension plus autocorrelation means low power; bivariate tests cannot separate common drivers
- Goal: high power, controlled FPR — Detect many true links while keeping false positives at alpha
## Data
- Nino -> BC temperature — 1979-2017, T = 468; ground truth known from atmospheric physics
- Walker circulation — 1948-2012, T = 780 monthly anomalies, 4 regions
- Cardiovascular — 13 women, 600 beats each; heart rate, diastolic, systolic
- Synthetic networks — N = 2-100, 20 random topologies x 100 realisations each
## Methods
- Time series graph — Nodes are variables at each lag; links point forward in time
- Stage 1: PC1 condition selection — Iterative tests that drop irrelevant past variables, liberal alpha_PC
- Stage 2: MCI test — Test X(t-tau) -> Y(t) given the parents of Y and the parents of X(t-tau)
- Pluggable CI tests
  - ParCorr — linear partial correlation
  - GPDC — Gaussian-process regression + distance correlation of residuals
  - CMI — k-nearest-neighbour conditional mutual information, model-free
- Baselines — Correlation, FullCI (Granger-like VAR), Lasso, PC algorithm, CCM
## Findings
- Power >80% vs 40% (FullCI) — Nino example with 8 variables, Fig. 2C
- High power up to N = 100 — T = 150, Fig. 5C
- FPR near 5% under autocorrelation — PC algorithm up to 25% for some links
- Best in nonlinear settings — GPDC and CMI implementations, Fig. 5D-E
- Sharper causal effect estimates — CE-PCMCI close to CE-True, Fig. 6
- Weak on deterministic chaos — CCM has more power there but poor FPR control, fig. S18
## Contributions
- MCI conditioning idea — Condition on parents of both cause and effect
- Theory: effect size, consistency — MCI >= FullCI effect size; polynomial complexity
- Tigramite + causeme.net — Open code and a benchmark platform
## Limitations
- Causal sufficiency assumed — No hidden common drivers; addressed later by LPCMCI
- No contemporaneous links — Lag-0 effects not oriented; addressed by PCMCI+
- Stationarity required — Regimes and trends can create spurious links
- alpha_PC has no finite-sample theory — Chosen by AIC or fixed at 0.2

---

# Methodology
## Hypotheses
- Irrelevant conditions reduce power — Higher dimension and explained-away signal
- Conditioning on driver's parents fixes autocorrelation — Makes the test well calibrated
- Better graph gives better effects — Parents form a small sufficient adjustment set
## Research design
- Illustrative toy with real data — Nino/BCT plus artificial Z and W variables, 500 realisations
- Known-mechanism real cases — Walker circulation, cardiovascular chain
- Factorial simulation study
  - Vary N and T — N = 2-100; T = 150, 250, 500 and more
  - Weak vs strong autocorrelation — Split at average autocorrelation 0.7
  - Linear and nonlinear links — Two nonlinear link types in GPDC/CMI runs
- Assumption-violation tests — Observational noise, sinusoidal trend, deterministic chaos
## Data preparation
- Climate anomalies — Remove mean seasonal cycle; regional averages
- Heart data transient cut — Drop first 300 beats, keep 600
- Choose tau_max — Largest physically plausible lag or last significant correlation lag
## Estimation
- PC1: iterate p = 0,1,2... — Test X(t-tau) independent of Y(t) given strongest p parents; remove if p > alpha_PC
- alpha_PC by AIC — Grid {0.1,0.2,0.3,0.4} per variable; 0.2 fixed for GPDC/CMI
- MCI test per link — Conditions: parents of Y(t) minus X, plus p_X strongest parents of X(t-tau)
- Optional FDR correction — Benjamini-Hochberg q-values over all N^2 tau_max tests
## Validation & robustness
- TPR and FPR per link — Box plots across links and networks
- ANCOVA on N and T — Tables S9-S12
- Runtime comparison — Seconds to hours, Fig. 5 and S16
- Denser networks, longer series — figs. S4-S7, S9-S13
## Inference & interpretation
- Link = rejected MCI independence — P-values give significance; statistic gives strength
- MCI value ranks causal strength — Normalised, comparable across links
- Absent link is more robust claim — Non-causality needs weaker assumptions
