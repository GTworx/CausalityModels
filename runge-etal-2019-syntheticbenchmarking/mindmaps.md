<!-- Markmap / XMind / Obsidian-compatible outlines for Runge_etal_2019_SyntheticBenchmarking.pdf -->

# Causal inference for Earth systems
## Question
- Causation without experiments — Earth-scale interventions are infeasible or unethical.
- Beyond correlation and regression — Still the dominant tools in Earth science.
- Which method for which problem? — Assumptions and challenges guide the choice.
## Data
- Box 1 toy model — Four variables with lagged and contemporaneous links.
- Three published examples
  - Walker circulation — Tropical Pacific pressure and temperature, monthly.
  - Arctic winter drivers — Sea ice, snow, pressure, polar vortex.
  - Sardine, anchovy, SST — California Current ecosystem.
- Synthetic benchmarks — Known ground truth on causeme.net.
## Methods
- Granger causality — Does X's past improve prediction of Y?
- Nonlinear state-space (CCM) — Cross-predict reconstructed attractors.
- Causal network learning
  - PC algorithm — Remove links by conditional independence.
  - FCI algorithm — Allows hidden common drivers.
  - PCMCI — Time-series PC + MCI test.
- Structural causal models — LiNGAM uses non-Gaussian noise asymmetry.
- Invariance and Bayesian methods — Listed in Table 1.
## Findings
- Correlation, bivariate GC: spurious links — Fully connected graph in Fig. 1a.
- PCMCI recovers Walker circulation — Physically consistent graph.
- 17 challenges mapped — Process, data, computational (Fig. 4).
- Benchmarks largely missing — Motivates causeme.net.
## Contributions
- Accessible method overview — Bridges users and developers.
- Four generic problem types — Hypothesis testing, networks, extremes, model evaluation.
- causeme.net platform — Ground-truth method intercomparison.
- Research agenda — Combine methods; integrate with physical models.
## Limitations
- No systematic benchmark results — Platform launched, results not reported.
- Examples are illustrative — Selected published cases, not a test.
- Assumptions often untestable — Causal sufficiency, faithfulness.

---

# Methodology
## Hypotheses
- Causal methods beat correlation — They separate direct, indirect and common-driver links.
- No method fits all challenges — Each trades assumptions for identifiability.
- Benchmarks enable fair comparison — Ground truth needed to validate methods.
## Research design
- Conceptual review — Organize methods by underlying principle.
- Toy-model demonstration — Same known graph analysed by five approaches (Box 1).
- Case illustrations — Three published real-data examples (Fig. 1).
- Challenge taxonomy — 17 points at three levels (Fig. 4).
## Data preparation
- Extract causal variables — Regional averages, indices or dimension reduction from gridded data.
- Mind time aggregation — Coarse sampling makes lagged links look contemporaneous.
- Remove confounding cycles — E.g., filter the seasonal cycle.
## Estimation / identification
- Prediction-based (Granger) — Lagged links only.
- Conditional independence (PC, PCMCI, FCI) — Up to Markov equivalence.
- Functional assumptions (SCM) — Orient contemporaneous links.
- Attractor reconstruction (CCM) — Deterministic nonlinear dynamics.
## Validation & robustness
- Synthetic ground-truth data — Mimic real-data challenges.
- Expert-labelled real data — Few exist; call for submissions.
- Out-of-sample prediction — Partial validation only.
- Physical model experiments — Expensive but informative.
## Inference & interpretation
- State the assumptions — Conclusions are only as good as them.
- Absent links are more robust — Need fewer assumptions than present links.
- Combine with domain expertise — Guide variable choice and interpretation.
