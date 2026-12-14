<!-- Markmap / XMind / Obsidian-compatible outlines for Luo_2026_forecasting.pdf -->

# Coal Price Forecasting with MFA-GRDN
## Question
- Forecast next-month coal price — One-step-ahead, Qinhuangdao Port.
- Weight drivers adaptively — Importance of factors changes over time.
- Beat statistical and neural baselines — ARIMA, VAR, VECM, MR, FNN, LSTM, GRNN.
## Data
- Two thermal coal grades — 5,800 and 4,500 kcal/kg.
- Monthly 2005-2022, 187 obs — 130 train / 57 test, chronological.
- Four factor blocks
  - International market — Australian coal, gold, FX, trade.
  - Supply and demand — Production, steel output, imports/exports.
  - Alternative energy — WTI, Brent, natural gas.
  - Macroeconomy — PMI, PPI, CPI.
- Min-max normalisation — Fitted on the training set.
## Methods
- Gated residual network (GRN) — Gates control how much non-linearity is used.
- Variable selection network (VSN) — Softmax weights per factor and time.
- Gated recurrent network (GRNN) — Update/reset gates, GRU-type.
- Evaluation metrics — MAE, RMSE, RRMSE, adjusted R².
## Findings
- Best RMSE and R² on both grades — A: RMSE 0.0239, R² 0.959.
- About 36% RMSE cut on grade A — vs GRNN 0.0373 (Table 3).
- Factor-only setting still best — R² 0.779 on A (Table 4).
- Australian coal price dominates — Importance 9.47 for grade A.
## Contributions
- Multi-factor integration — Four dimensions of drivers.
- Dynamic factor weighting — VSN instead of static selection.
- Interpretable weights + SHAP — Average contributions in Table 2.
## Limitations
- Monthly data only — Misses intra-month volatility.
- Predefined factor set — No news or policy text.
- Single market — Chinese port prices only.
- No significance tests — Small test set, no DM test.

---

# Methodology
## Hypotheses
- External factors add information — Beyond the price's own history.
- Factor importance varies over time — Static weights are inadequate.
- Gating captures long-term trends — Recurrent memory helps.
## Research design
- Proposed vs 7 benchmarks — 4 statistical + 3 neural.
- Two datasets (A, B) — Different calorific values.
- Ablation: no own-price input — Tests factor-only forecasting.
## Data preparation
- Factor selection by correlation — 14-15 indicators, Table 1.
- Chronological split 130/57 — Train to Aug 2016.
- Min-max scaling — Training-set parameters reused.
## Estimation / identification
- GRN per factor
  - ELU + linear layers — η2 = ELU(W x + W y + b).
  - GLU gate — σ(·) ⊙ (·) controls non-linear part.
  - Residual + LayerNorm — Output = LayerNorm(x + GLU(η1)).
- VSN weighting — v_t = softmax(GRN(X_t, y_t)); ξ_t = Σ v_t x̃_t.
- GRNN forecaster — Layers [15,64,64,1], lr 0.01, batch 5.
- Benchmark settings — ARIMA(2,1,4) by AIC; VECM lag 3.
## Validation & robustness
- Out-of-sample metrics — MAE, RMSE, RRMSE, R² (Table 3).
- Prediction curves and scatter — Figs. 8-11.
- Factor-only experiment — Table 4, Figs. 12-15.
## Inference & interpretation
- Average VSN weights — Table 2 factor contributions.
- SHAP plots — Direction of each factor (Figs. 16-17).
- Economic reading — Benchmark coal price, gas substitution.
