# ESG-Constrained Portfolio Optimization & Clean vs. Fossil Energy Risk-Return Analysis

**Author:** Md Mahinur Islam  
**Tools:** Python (`pandas`, `numpy`, `scipy.optimize`, `yfinance`, `matplotlib`), Excel  

## Project Overview
This empirical study evaluates the risk-return trade-offs, tail risk, and systematic market sensitivity of **Clean Energy Equities (`ICLN`)**, **Green Bonds (`BGRN`)**, and **Traditional Energy (`XLE`)** against the **S&P 500 (`SPY`)** over a 5-year daily return series. Using Markowitz Mean-Variance Optimization (SLSQP), it compares an unconstrained portfolio against an institutional **ESG-constrained mandate (≥60% green allocation)**.

## Key Methodology
* **Return Series:** Daily continuously compounded log returns, $\ln(P_t / P_{t-1})$.
* **Risk & Tail-Risk Metrics:** Annualized volatility, 95% Historical Value-at-Risk (VaR), 95% Conditional Value-at-Risk (CVaR / Expected Shortfall), and Maximum Drawdown.
* **Risk-Adjusted Performance:** Sharpe, Sortino, and Treynor ratios ($R_f = 4.0\%$).
* **Dynamic Systematic Risk:** 90-day rolling CAPM Beta against `SPY`.

## Key Findings
* **Unconstrained Max Sharpe Portfolio:** `[XX.X%]` Return | `[XX.X%]` Volatility | Sharpe: `[X.XX]`
* **ESG-Constrained Max Sharpe (≥60% Green):** `[XX.X%]` Return | `[XX.X%]` Volatility | Sharpe: `[X.XX]`
* **ESG-Constrained Minimum Variance:** `[XX.X%]` Return | `[XX.X%]` Volatility | 95% Daily CVaR: `[-X.XX%]`

## Visualizations

### 1. Markowitz Efficient Frontier (Unconstrained vs. ESG-Constrained)
![Efficient Frontier](chart1_efficient_frontier.png)

### 2. 5-Year Cumulative Growth & Historical Drawdowns
![Cumulative Drawdowns](chart2_cumulative_drawdowns.png)

### 3. Dynamic Systematic Risk (90-Day Rolling CAPM Beta)
![Rolling Beta](chart3_rolling_beta.png)

## Repository Contents
* `ESG_Portfolio_Optimization_Colab.ipynb` — Full reproducible Python notebook fetching live 5-year Yahoo Finance data.
* `Live_ESG_Portfolio_Results.xlsx` — Exported empirical tables and raw price series.
