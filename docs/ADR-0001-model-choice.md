# ADR-0001 — Model Choice: ARIMA(1,1,1) vs auto-ARIMA(5,2,0)

## Context
S&P 500 daily closes (2000–2023). Candidate models from ACF/PACF & auto.arima.  
Goal: robust short-term forecasting with interpretable parameters and well-behaved residuals.

## Decision
Select **ARIMA(1,1,1)**.

## Rationale
- **AIC/BIC** lower than ARIMA(5,2,0) → better parsimony/fit trade-off.  
- **Residual diagnostics:** Ljung–Box not significant; residual ACF ~ 0 → near white-noise.  
- **Forecast error:** Lower **RMSE** and **MAPE** on 30-day horizon.  
- **Simplicity:** Fewer parameters reduce overfitting risk and ease interpretation.

## Consequences
- Good short-term performance; may miss higher-order dependencies.  
- Future iterations can test ARIMAX or seasonal/volatility extensions (SARIMA, GARCH).
