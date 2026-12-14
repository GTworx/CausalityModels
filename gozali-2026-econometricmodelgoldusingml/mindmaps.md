<!-- Markmap / XMind / Obsidian-compatible outlines for Gozali_2026_EconometricModelGoldUsingML.pdf -->

# Gold Price via Econometrics + ML
## Question
- Forecast annual gold price — Using macro variables and commodity prices.
- Which drivers matter? — Interest rates, FX, inflation, other metals, CPO.
- Econometrics vs machine learning — Can a hybrid beat traditional methods?
## Data
- 30 annual rows, 1994-2023 — 15 columns; gold_1994-2023.xlsx.
- Macro variables — Fed rate, lending rate, real rate, inflation, GDP deflator, growth, IDR/USD.
- Commodity prices — Silver, platinum, tin, nickel, aluminium, crude palm oil.
- 80/20 train-test split — Roughly 24 training and 6 test years.
## Methods
- Classical diagnostic tests — JB, Shapiro-Wilk, Breusch-Pagan, Durbin-Watson, Ljung-Box, VIF.
- Econometric regression equation — Linear model with 11 regressors.
- 75+ ML regressors compared — Linear, robust, Bayesian, trees, boosting.
- Three feature sets — All variables, PCA, random-forest importance.
- Hyperparameter tuning + K-fold — Tuned subset of models; K-fold CV mentioned.
- SHAP explanations — Direction and size of each feature's effect.
## Findings
- Lasso LARS R² 0.990 — MAPE 3.16%, MAE 42.25 (tuned).
- Gradient Boosting R² 0.961 — Best tree-based model (tuned).
- Tuning gain about 19% — Lasso LARS R² 0.829 -> 0.990.
- Lending rate most influential — SHAP top feature; silver second.
- Severe multicollinearity — VIF up to 408 (GDP deflator).
## Contributions
- Gold-macro-commodity dataset — Includes emerging-market context.
- Large model benchmark — Single table of 75+ runs.
- Diagnostics plus SHAP — Interpretability alongside accuracy.
## Limitations
- Tiny sample — 30 annual points; about 6 test years.
- No formal forecast test — No DM/GW test or naive benchmark.
- Hybrid step not shown — Residual-learning stage not reported.
- Sign inconsistencies — Lending-rate sign differs between SHAP and coefficients.

---

# Methodology
## Hypotheses
- Macro drivers move gold — Interest rates, FX, inflation, growth.
- Commodity interlinkages — Silver, tin, nickel, CPO co-move with gold.
- Hybrid beats single method — Econometrics + ML more accurate.
## Research design
- Research-flow chart (Fig. 1) — Literature -> data -> classic tests -> econometrics -> validation.
- Hybrid residual concept — ML learns econometric residuals (Sec. III).
- Model horse race — PyCaret-style comparison table (Fig. 5).
## Data preparation
- Annual series 1994-2023 — Public sources; names normalised.
- 80/20 split — Training set also used for tuning.
- Feature selection variants
  - All variables — Full 13 predictors.
  - PCA components — Compresses collinear inputs.
  - Random-forest importance — Keeps 7 variables (Table 1).
- Multicollinearity handling — Lasso regularisation; VIF check.
## Estimation / identification
- OLS-type econometric equation — Intercept 1007.6; tin +544, lending rate -318.
- Regularised linear models — Lasso, Lasso LARS, Elastic Net, Ridge, ARD.
- Robust regressors — Huber, RANSAC, Theil-Sen.
- Tree ensembles — Random forest, AdaBoost, GBR, XGBoost, LightGBM, CatBoost.
- Hyperparameter tuning — Improves top models; K-fold CV.
## Validation & robustness
- Error metrics — R², MAE, MSE, RMSE, MAPE.
- Residual normality — JB p = 0.125; SW p = 0.300.
- Heteroskedasticity / autocorrelation — BP p = 0.506; DW = 2.24; LB p = 0.453.
- Variance inflation factors — Up to 408 in full set.
## Inference & interpretation
- SHAP summary plot — Lending rate, silver dominate (Fig. 7).
- Coefficient bar chart — Tin, lending rate, silver largest (Fig. 6).
- Safe-haven narrative — Gold rises after 2008 and 2020 crises.
