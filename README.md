# STAT1050 — ARIMA Model Fitting & Forecasting (S&P 500)

Applied time series analysis on S&P 500 daily closes (2000–2023): stationarity checks (ADF), ACF/PACF diagnostics,
ARIMA model identification, fitting, residual diagnostics (Ljung–Box), and forecast evaluation (RMSE/MAPE).
Compared auto-ARIMA **(5,2,0)** vs manual **ARIMA(1,1,1)** and recommended **ARIMA(1,1,1)** for a better
trade‑off between accuracy, robustness and interpretability.

## 🔍 Highlights
- **Stationarity:** Differencing to achieve stationarity validated by **ADF**.
- **Model ID:** ACF/PACF guidance for AR/MA orders.
- **Selection:** **AIC/BIC** favoured ARIMA(1,1,1) over auto-ARIMA(5,2,0).
- **Diagnostics:** Residuals ~ white noise; **Ljung–Box** non‑significant for ARIMA(1,1,1).
- **Forecasts:** Lower **RMSE** and **MAPE** for ARIMA(1,1,1) on 30‑day horizon.

## 🧠 Skills demonstrated
Time series modelling • Statistical testing • Model diagnostics • Forecast evaluation •
Clear reporting of maths & methods

## 📁 What’s inside
- `report/STAT1050_ARIMA_Report.pdf` — full report (4 pages) with tables/plots.
- `data_sample/sp500_sample.csv` — tiny synthetic sample (structure only).
- `docs/ADR-0001-model-choice.md` — why ARIMA(1,1,1) was selected.
- `LICENSE` (MIT), `.gitignore`, `requirements.txt` (R packages list).

## ▶️ Reproduce (R)
This coursework is R‑based; use these packages:
```r
# core
install.packages(c("forecast","tseries","urca","zoo","xts","ggplot2","readr","lubridate"))
```
> Note: The original dataset is not redistributed. Use `data_sample/sp500_sample.csv` to test loading/plots.

## 🏁 Results (at a glance)
- **Winner:** ARIMA(1,1,1)
- **Reason:** Lower AIC/BIC, cleaner residuals (LB test), lower RMSE & MAPE vs auto‑ARIMA(5,2,0).

## 🛣️ Future work
- Rolling‑window backtesting & time‑series cross‑validation
- Volatility modelling (ARIMA+GARCH)
- Exogenous regressors (ARIMAX) for macro shocks
