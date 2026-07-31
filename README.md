# MONTE-CARLO-SIMULATION
This project implements a Monte Carlo simulation to estimate the risk and return distribution of individual stocks and simple equity portfolios.
It uses historical data from Yahoo Finance, assumes Geometric Brownian Motion (GBM) for prices, and computes key risk metrics such as Value at Risk (VaR), Conditional VaR (CVaR), probability of loss, and return percentiles.
The project is designed to demonstrate practical Python skills in data analysis, simulation, and risk measurement, aligned with topics from the CFA curriculum (quantitative methods, portfolio theory, risk management).

## Features

- Fetch historical adjusted close prices for multiple stocks using `yfinance`.
- Estimate daily log returns, volatility, and correlation/covariance.
- Simulate thousands of possible **1‑year price paths** (252 trading days) using Monte Carlo methods.
- Support for:
  - Single‑stock simulations
  - Multi‑asset portfolio simulations with correlated returns
- Compute and visualize:
  - Distribution of terminal prices / portfolio values
  - 95% and 99% VaR and CVaR
  - Probability of loss, median return, 10th/90th percentiles
  - Sample price paths and histograms
  
    ## Technologies Used

- Python 
- `numpy`, `pandas`
- `yfinance` (for market data)
- `matplotlib`, `seaborn` (for visualization)
- Jupyter Notebook (for exploratory analysis and reporting)
