# Multi-Asset Portfolio Optimization (Markowitz Efficient Frontier)

## Motivation & Objective
Following single-asset-class equity analysis, this project demonstrates how combining low-correlation assets across equities (`SPY`, `QQQ`, `XLP`), long-term US Treasuries (`TLT`), and gold (`GLD`) improves risk-adjusted returns through Modern Portfolio Theory (MPT).

## Key Results (Jan 2024 – Jun 2026)
- **Correlation Insights**: `SPY` and `QQQ` exhibit high positive correlation (`0.96`), while `GLD` (`0.14`–`0.15`) and `TLT` (`0.06`–`0.11`) provide strong diversification benefits.
- **Max Sharpe Ratio Portfolio** (5,000 Monte Carlo simulations, *R_f* = 4%):
  - **Expected Annual Return**: 29.05%
  - **Annualized Volatility**: 14.45%
  - **Sharpe Ratio**: **1.73**
  - **Optimal Allocation**: `GLD` (48.14%), `QQQ` (30.35%), `SPY` (14.34%), `XLP` (6.20%), `TLT` (0.97%)

## Tools & Methodology
- **Python**: `yfinance`, `numpy`, `pandas`, `matplotlib`, `seaborn`
- **Methods**: Historical return covariance matrix, correlation heatmap, and Monte Carlo simulation of the Markowitz Efficient Frontier.

## Limitations & Next Steps
- In-sample optimization relies on historical mean returns, which can overweight recent outperformers (e.g., `GLD`).
- Future improvements include out-of-sample walk-forward backtesting and incorporating Ledoit-Wolf covariance shrinkage.
