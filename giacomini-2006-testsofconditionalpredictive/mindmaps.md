<!-- Markmap / XMind / Obsidian-compatible outlines for Giacomini_2006_TestsofConditionalPredictive.pdf -->

# Conditional Predictive Ability Tests
## Question
- Is forecast A really better? — Out-of-sample test of equal accuracy under a general loss function.
- Can we predict the winner? — Conditional objective: use today's information to forecast which method wins at t+τ.
- Valid under misspecification — Unmodelled dynamics, heterogeneity, wrong functional form, structural breaks.
## Data
- Monte Carlo on real CPI — Second log difference of US CPI 1959-1998 drives simulated Y_t; 5,000 replications.
- Stock-Watson panel — 146 monthly US series, 1959:1-1998:12, T = 468.
- Four targets — IP, real personal income, CPI, PPI; horizons 1, 6, 12 months.
## Methods
- Method-level null hypothesis — E[L(f̂) - L(ĝ) | G_t] = 0 with estimated, not true, parameters.
- Rolling-window asymptotics — Window m stays finite, test sample n grows: estimation noise never vanishes.
- Conditional Wald test — Regress loss difference on test function h_t; statistic n·Z̄'Ω̂⁻¹Z̄ ~ χ²_q.
- Unconditional DM-type t-test — Mean loss difference over HAC standard error ~ N(0,1).
- Two-step switching rule — If rejected, choose g when δ̂'h_T > 0, else f.
## Findings
- Correct size, nested models — 2.4%-7.3% rejections vs CM up to 52.5% (Table I).
- Power to detect state dependence — Conditional test catches regime/persistence effects (Figs 1-2).
- Rolling beats expanding often — MSE ratios as low as 0.01 (Table II).
- Bayesian shrinkage wins real series — Prices: AR hard to beat (Tables III-IV).
- Switching rule helps — 26 of 30 cases at least as good (Table V).
## Contributions
- Evaluate methods, not models — Includes estimator and window choice.
- One test for nested/non-nested — Non-vanishing estimation error avoids singular variance.
- Any estimator allowed — Bayesian, semi- and non-parametric forecasts.
- Easy regression implementation — n·R² from an artificial regression.
## Limitations
- No expanding windows — Ruled out by assumption (except discounted weights).
- Test-function choice matters — Power only in directions included in h_t.
- Unit roots excluded — Short-memory data assumed; difference series first.
- Unconditional HAC sensitivity — Over-rejects with highly autocorrelated loss differences.

---

# Methodology
## Hypotheses
- H0 conditional — E[ΔL_{m,t+τ} | F_t] = 0: no current information predicts the winner.
- H0 unconditional — E[ΔL_{m,t+τ}] = 0: equal accuracy on average (DM-type).
- Alternative — Loss differences correlate with test function h_t.
## Research design
- Theory: asymptotic tests — Theorems 1-4 give null distributions and consistency.
- Monte Carlo: size — Nested models with equal expected loss by construction.
- Monte Carlo: power — AR(1) loss differences; two-state economy.
- Empirical horse race — 5 methods x 4 targets x 3 horizons.
## Data preparation
- Stock-Watson transformations — Each series made stationary as in SW Appendix B.
- Collinearity averaging — Groups with correlation > 0.98 averaged -> 130 regressors.
- Rolling window m = 150+τ — First sample 1960:1-1972:6+τ; n = 318-τ forecasts.
## Estimation / identification
- Forecasting methods
  - Sequential selection (Seq.) — Simplified Hoover-Perez; tests at α = 0.01.
  - Diffusion indexes (DI) — PCA factors (1-12) + lags, chosen by BIC.
  - Bayesian shrinkage (Bay) — Litterman prior, w = λ = 0.2.
  - AR and random walk — Benchmarks; AR lags 0-6 by BIC.
- Loss differences — Squared error loss; linex in simulations.
- Test statistics
  - Conditional Wald — h_t = (1, ΔL_t)'; χ²_2 critical values.
  - Unconditional t — HAC with truncation lag τ-1.
## Validation & robustness
- Size vs Clark-McCracken — GW near 5%; CM up to 52.5%.
- Linex loss check — Slightly oversized, 4.6%-7.7%.
- Multiple comparisons — Hochberg-Bonferroni p-value bounds.
- Rolling vs expanding MSE — Table II ratios.
## Inference & interpretation
- Pairwise p-values — Tables III (conditional) and IV (unconditional).
- Win frequency I_{n,c} — Share of periods the rule picks the column method.
- Hybrid forecast check — 26/30 cases at least as accurate (Table V).
