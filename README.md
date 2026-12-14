## 1 Introduction
This handbook turns a reading list of 21 papers into a structured course. Every paper has its own page with four visuals - an infographic of the paper, a mindmap of the paper, a mindmap of its scientific methodology and an infographic of its step-by-step approach - plus plain-language technical background, business context, a guided walkthrough explaining how and why, a critique and self-test questions.

The collection connects two worlds. The first is causal discovery for time series: how to move beyond correlation to learn which variable drives which, when the data are autocorrelated, high-dimensional, non-stationary or switch between regimes (Runge and co-authors' PCMCI family, CD-NOD, the Butler tutorial). The second is applied commodity-market research: who leads whom among gold, interest rates, geopolitical risk, currencies, iron ore, base metals, steel and coal, and how well prices can be forecast (Granger causality, cointegration/VECM, time-varying VARs, gradient boosting, deep learning and proper forecast-evaluation tests).

Read the method papers to understand what each tool can and cannot claim; read the applied papers to see the tools used - and sometimes misused - on real markets. Each page's critique section points out where a paper's conclusions outrun its evidence, which is itself a core skill this handbook tries to teach.

## 2 Suggested reading path
Essentials of time-series causal discovery - Butler, Machlanski et al. (2026)
Start with the map of the field: three meanings of 'cause', the method families and their assumptions.
Causal inference for Earth systems - Runge, Bathiany et al. (2019)
See with real examples why correlation and bivariate Granger tests mislead, and the 17 challenges causal methods face.
Regime-PCMCI - Saggioro, Wiljes et al. (2020)
Regime-PCMCI handles causal graphs that switch with hidden regimes.
CD-NOD: causal discovery under change - Huang, Zhang et al. (2020)
CD-NOD: turn non-stationarity from a problem into a source of information; applied to stocks.
Uncertainty of long-run causal effects - Debeire, Gerhardus et al. (2025)
From graphs to effect sizes: long-run causal effects with confidence intervals.
Gold price and AUD/USD - Haque, Topal & Lilford (2015)
Now the applied side - a clean textbook example of unit roots, cointegration, VECM and Granger causality.
Iron ore vs 12 commodities - Kim, Ghosh et al. (2022)
The same toolkit across 13 commodities, and how to read conflicting results.
Causality tests for the minerals industry - Magzumov & Kumral (2025)
Classic Granger vs Toda-Yamamoto vs variable-lag Granger - why tests disagree.
Gold and geopolitical risk causality - Qin, Su et al. (2020)
Why a full-sample test can find nothing: rolling-window causality and parameter instability.
Who moves first? Commodity price leaders - Esposti (2024)
Time-varying Granger causality across 11 commodities: who really moves first.
Gold, real rates and geopolitics - Andreani & Tedeschi (2025)
Bayesian time-varying VARs: gold, real rates and geopolitical shocks.
Causal graph of Chinese steel prices - Jin & Xu (2024)
Bridging both worlds: VECM plus PC/LiNGAM causal graphs on steel prices.
Conditional Predictive Ability Tests - Giacomini & White (2006)
Before trusting any forecasting paper, learn how to test forecast superiority.
LightGBM vs ARIMA, base metals - Oikonomou & Damigos (2025)
Honest ML forecasting: LightGBM vs ARIMA with tiny, carefully reported gains.
Cross-learning for Al & Cu - Oikonomou, Damigos & Dimitriou (2025)
Global models that learn across many related series.
Coal Price Forecasting with MFA-GRDN - Luo, Wang et al. (2026)
An attention-based deep model for coal prices - and what to check in such claims.
Gold Price via Econometrics + ML - Gozali, Soewito & Kharisma (2026)
AutoML on 30 annual observations: a case study in overfitting risk.
Causal-LSTM crypto trading - Nair & Smith (2026)
Causal feature selection + deep learning for crypto trading: ambitious, and a good critique exercise.