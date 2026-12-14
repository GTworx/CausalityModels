<!-- Markmap / XMind / Obsidian-compatible outlines for Oikonomou_2025_GlobalitymetalMarkets.pdf -->

# Cross-learning for Al & Cu
## Question
- Does cross-learning beat local models? — Global NN trained on pooled series vs one-model-per-series
- Stocks as auxiliary series — Producers' share prices assumed to carry metal-price expectations
- Horizons 3, 6, 12 months — Budgeting and planning horizons
## Data
- LME Al and Cu, World Bank — Monthly, Oct 2002 - Jul 2024
- 22 producer stocks, Yahoo — Daily closes averaged to monthly; many currencies
- Test: last 100 months — Covers COVID crash and 2020-22 rally
## Methods
- Local benchmarks
  - Naive (no change) — Forecast = last observed price
  - ARIMA(1,1,0) — Auto-ARIMA by AICc; Ljung-Box checked
  - Local NN — 6 lags, 10 ReLU units, differenced, recursive
- Global NNs
  - GlobalUn: all 24 series — No refinement of the pool
  - GlobalSG: by core metal — One model per metal with its producers
  - GlobalFBCL: k-means clusters — 5 features, 4 clusters
  - 50 ReLU units, lags + rolling stats — 6 lags, 12-month rolling mean and std, z-scored
- Local-global ensembles — Simple 50/50 average of one GM and one LM
- Rolling-origin evaluation — ME, MAE, MASE, RMSE
## Findings
- Al: GlobalUn best everywhere — MAE 22% below naive at 12 months
- Cu: blends best, metric-dependent — ARIMA-GlobalUn, Naive-GlobalUn, Naive-GlobalSG
- Gain grows with horizon — Small at 3 months, large at 12
- All models under-forecast — Missed the post-COVID rally
- Clustering adds little — GlobalFBCL never top on MAE/RMSE
## Contributions
- First GM study for Al/Cu — Brings M4/M5 ideas to metals
- Equities as training data — Cross-market information transfer
- Three pooling strategies compared — Unrefined, sector, feature-cluster
## Limitations
- No significance tests — Differences, especially for copper, may be noise
- Fixed architecture and inputs — No tuning or feature selection
- One test window, survivor stocks — Only firms listed since 2002 kept
- Clustering features ad hoc — Other features or methods may cluster better

---

# Methodology
## Hypotheses
- H1: pooled training improves accuracy — More data lets a richer model learn shared patterns
- H2: equity prices carry metal signals — EMH, APT, CAPM, herding arguments
- H3: blending local and global helps — Combination diversifies model risk
## Research design
- Forecast horse race — 15 models, same data, same test window
- Factorial: pool strategy x combination — 3 GMs x (standalone + 3 LM blends)
- Fixed base learner (FFNN) — Isolates the effect of globality, not of the algorithm
## Data preparation
- Daily stocks to monthly averages — Matches Pink Sheet frequency
- Train/test split before preprocessing — Avoids leakage of test information
- Z-score per series (train stats) — Puts $ prices and HKD shares on one scale
- Differencing for local NN — Removes trend for the single-series network
## Estimation / identification
- Auto-ARIMA (Hyndman-Khandakar) — Unit-root tests + AICc search
- Moving-window training matrices — Each series sliced into lag windows and stacked
- Pool selection
  - Sector labels — Core metal from Table A.1
  - tsfeatures + k-means — Trend, stability, lumpiness, ACF1, PACF5; elbow → k = 4
- Recursive multi-step forecasts — One-step model iterated to 3, 6, 12
## Validation & robustness
- Rolling forecasting origin — Refit each month over 100-month test
- Bias and three accuracy metrics — ME, MAE, MASE, RMSE
- Residual diagnostics for ARIMA — Mean residual and Ljung-Box (10 lags)
- No significance testing — No Diebold-Mariano or similar test
## Inference & interpretation
- Information transfers across markets — Stocks help forecast metals
- Al: use standalone GlobalUn — Blending did not help
- Cu long horizon: Naive + sector GM — Metal-specific pool plus anchor
