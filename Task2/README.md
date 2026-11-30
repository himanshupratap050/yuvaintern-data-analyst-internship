# Task 2: Creating Financial Forecasts

Virtual Junior Data Analyst Internship - Banking & Financial Services

## Overview
A 30-trading-day forecast of the HDFC Bank (HDFCBANK.NS) closing price, built on the cleaned dataset from Task 1.

## What is done
- Data checks: ADF stationarity test and autocorrelation (ACF/PACF)
- Six models: Naive, Drift, Moving Average, Linear Trend, Holt damped trend, AR(1) on returns
- Rolling-origin back-testing (8 tests) with MAE, RMSE, MAPE and direction accuracy
- Best model: Holt damped trend
- Final forecast with a 95% range, saved as CSV for Tableau
- Word report generated automatically

## Files
- `Task2_HDFC_Bank_Forecast.ipynb` - full notebook
- `Task2_HDFC_Bank_Forecast_Report.docx` - final report
- `charts/` - all charts
- `data/hdfc_forecast.csv` - forecast with lower and upper 95% range
- `data/hdfc_close_used.csv` - closing prices used

## How to run
Keep the Task1 folder next to this folder, open the notebook in Jupyter and run all cells.

Author: Himanshu Pratap
