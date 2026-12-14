<!-- Markmap / XMind / Obsidian-compatible outlines for Oikonomou_2025_shorttermForecastingBaseMetals.pdf -->

# LightGBM vs ARIMA, base metals
## Question
- Can autoregressive LightGBM beat classics? — Pure lag-based tree model vs mean, ES, ARIMA
- Does LightGBM + ARIMA help? — Equal-weight ensemble of non-linear and linear models
- 6-month horizon — Matches the maximum lag window; longer horizons revert to the mean
## Data
- Six LME metals, World Bank — Al, Cu, Pb, Sn, Ni, Zn
- Monthly, 1990-2023 — 403 log returns each
- Log returns for stationarity — r_t = ln(p_t/p_{t-1})
## Methods
- Benchmarks
  - Global mean — Average of all past returns
  - Simple exponential smoothing — Exponentially weighted average; α by SSE
  - Auto-ARIMA — Hyndman-Khandakar, AICc; Ljung-Box
- AutoRegLightGBM
  - Lags 1-6 as only inputs — Lag count tuned jointly with hyperparameters
  - Random-search tuning — Rolling 100-month validation, MSE
- Ensemble = ½ ARIMA + ½ LGBM — Simple average, no weight optimisation
- Rolling-origin test — 80 months, 75 forecasts; RMSE, MAE, RMSSE
## Findings
- LGBM best: Al, Ni — RMSE 0.04400, 0.07376
- Ensemble best: Cu, Zn — RMSE 0.04330, 0.05976
- ARIMA best: Pb, Sn — RMSE 0.04461, 0.05711
- Gains about 0.1-2% of RMSE — Returns are close to unpredictable
- LGBM forecasts mean-revert — Except copper, which shows persistent patterns
## Contributions
- Tree-based AR for metals — Fills a literature gap
- Robust rolling evaluation — Not a single split
- Complexity not a panacea — ARIMA still competitive
## Limitations
- No significance tests — Deliberate, citing Armstrong (2007)
- Univariate only — No external drivers or expert input
- Coarse random search — Finer or grid search might help
- No economic evaluation — No trading or hedging value tested

---

# Methodology
## Hypotheses
- H1: non-linear lag effects exist — Trees may capture longer-memory, non-linear patterns
- H2: blending linear + non-linear helps — Reduces model-selection uncertainty
## Research design
- Univariate horse race — 5 models x 6 metals
- Fixed 6-month horizon — Same as maximum lag window
- Train / tune / test in time order — No shuffling, no look-ahead
## Data preparation
- Log transform — Stabilises variance
- First difference → returns — Removes trend; trees cannot extrapolate
- Stationarity confirmed (d = 0) — Auto-ARIMA chose no further differencing
## Estimation / identification
- ARIMA by AICc search
  - AR(1) for 5 metals — φ from 0.21 to 0.39
  - MA(2) for tin — θ = 0.23, 0.18
- ES α by minimising SSE — Collapsed to the mean for Al, Pb, Ni
- LightGBM random search
  - Trees, depth, learning rate, lags — Chosen by lowest tuning MSE
  - Recursive 6-step forecasts — Own predictions fed back as lags
## Validation & robustness
- Ljung-Box on ARIMA residuals — No autocorrelation in the first 10 lags
- Rolling origin, refit each step — 75 forecasts per metal
- Three metrics — RMSE, MAE, scaled RMSSE
- No significance tests — Author choice
## Inference & interpretation
- Metal-specific best model — No universal winner
- Small but consistent gains — Mostly vs mean / ES
- Combine with expert judgement — Authors' recommendation
