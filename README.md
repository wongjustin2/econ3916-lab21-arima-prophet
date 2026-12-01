# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I forecast monthly U.S. inflation with ARIMA and Prophet and checked whether either one beats a naive forecast.

## Methodology
- I pulled monthly CPI (CPIAUCSL) from FRED from January 1990 to July 2026, filled the one missing month (October 2025) and took logs.
- I held out the last 24 months and let auto_arima choose an order on the rest, which gave ARIMA(0, 1, 2) with an intercept and an AIC of -3821.21.
- I tested the residuals with the Ljung-Box test at lags 6, 12, 18 and 24.
- I fitted Prophet on the same months and scored both 24-month forecasts with MASE.
- I wrote a function, expanding_mae(), that refits ARIMA before each of the 24 test months and forecasts one month ahead, and compared it with the naive forecast on the same months.
- I ran the same pipeline on the U.S. unemployment rate (UNRATE).

## Key Findings
- The Ljung-Box p-values were 0.5803, 0.0034, 0.0013 and 0.0022, so autocorrelation is left in the residuals from lag 12 on.
- From one fit 24 months ahead, ARIMA had a MASE of 1.2564 and Prophet had 1.9529.
- Refitted every month and forecasting one month ahead, ARIMA had an MAE of 0.00140 against 0.00283 for the naive forecast.
- On the unemployment rate, auto_arima picked ARIMA(0, 1, 0) with no intercept, which is the naive forecast, with a MASE of 0.6643. With d=0 it picked ARIMA(2, 0, 1) with an intercept, which had a MASE of 4.0728, and Prophet had 5.3815.
