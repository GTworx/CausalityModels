<!-- Markmap / XMind / Obsidian-compatible outlines for Nair_2026_ExplainableCausalDL.pdf -->

# Causal-LSTM crypto trading

Nair & Smith 2026, IEEE CE2CT

## Question
- Correlation vs causation — Black-box ML finds correlations that may not be real drivers
- Accuracy plus explainability — Can causal filtering improve accuracy AND give per-trade reasons?
- Weekly BTC/ETH forecasts — Main horizon 7 days; also 2-4 weeks
## Data
- 63 features, six categories
  - Price & technicals — Yahoo Finance OHLCV; TA-Lib 50+ indicators
  - On-chain & network — CoinMetrics, Blockchain.com: flows, SOPR, hash rate
  - Sentiment & macro — Fear & Greed index; FRED DXY, VIX, yields
- Free APIs only — Cost and reproducibility argument
- Preprocessing — Winsorise 1/99%, z-clip ±3σ, differencing, scaling
## Methods
- Causal discovery consensus — PC, GES, LiNGAM, pgmpy BN; edge kept if ≥2 agree, strength ≥0.1
- Double Machine Learning — Random-forest nuisance models, 5-fold cross-fitting, bootstrap CIs
- Feature filter 63 -> 30 — Keep p<0.05 and |θ|>0.05
- LSTM forecasters
  - Short-term 128-64 — 168 steps, dropout 0.2
  - Medium-term 256-128 — 4-hour model, dropout 0.3
  - Weekly 512-256 + attention — 90 days history, dropout 0.3
- Expanding-window backtest — 90-day start, +7 days per step
- Black-Litterman portfolio — Forecasts become views Q; τ = 0.025
## Findings
- 86.61% 1-week win rate — vs 46.58-65.75% for baselines (Table II)
- 2.64% average error — 2.1-3.3x lower than baselines (Table IV)
- 84.03% across 1-4 weeks — BTC 72.86-92.06%, ETH 84.42-93.65% (Table III)
- Causal pathways
  - Exchange flows, SOPR: negative — θ = -0.15, p<0.001
  - Network health: positive — θ = +0.12, p<0.001
  - Sentiment: mild positive — θ = +0.06, p<0.05
- Ablations — Without on-chain 68%; without technicals 71%
## Contributions
- Causal filter before deep net — DML-validated features feed the LSTM
- Per-trade explanations — BULLISH/BEARISH factor contributions
- Free reproducible data — Six public sources
## Limitations
- Sample period not reported — Number of test weeks unknown
- Pre-cost Sharpe only — Transaction costs ignored in reported Sharpe 1.35
- i.i.d. causal tools on time series — PC/GES/LiNGAM ignore autocorrelation and lags
- Very high, unreplicated accuracy — Needs out-of-sample confirmation

---

# Methodology
## Hypotheses
- Causal features generalise better — Spurious correlations removed -> less overfitting
- Specialised weekly LSTM helps — Longer memory + attention for 7-day horizon
## Research design
- Backtest comparison — Our model vs four literature baselines
- Same data, same protocol — Identical BTC/ETH data, 63 features, windows, metrics
- Multi-horizon evaluation — 1, 2, 3, 4 weeks per asset
## Data preparation
- Temporal alignment — All features synced to daily close
- Gap filling — Forward-fill on-chain; interpolate continuous series
- Outlier treatment — Winsorise 1st/99th pct; z-score clip ±3σ
- Scaling & stationarity — MinMax for LSTM, standard for causal; first differences
## Estimation / identification
- Discovery: four algorithms
  - PC (constraint-based) — CI tests at α = 0.01
  - GES (score-based) — Greedy search maximising BIC
  - LiNGAM (functional) — Linear non-Gaussian acyclic model
  - pgmpy Bayesian network — Hill climbing + BIC
- Consensus graph — Edges found by ≥2 algorithms, strength ≥0.1
- DML effect θ — Y = θT + g(X) + ε; T = f(X) + η
- Feature selection — p<0.05 and |θ|>0.05 -> 30 features
- Weekly LSTM training — Adam lr 0.001, MSE, L2 0.001, early stop 15
## Validation & robustness
- Expanding window — Retrain at each step on past data only
- Significance tests — Win rate > 50% and vs baselines, p<0.001
- Hyperparameter sensitivity — 50+ combos -> 84-88% win rate
- Feature ablation — No on-chain 68%; no technicals 71%
- Period variation & CV — s.d. 3.2% across 90-day periods; 5-fold CV 85.2%
## Inference & interpretation
- Win rate = direction hit rate — Share of predictions with correct up/down
- Explainability output — Feature contributions labelled BULLISH/BEARISH
- Portfolio translation — Black-Litterman blends equilibrium and causal views
