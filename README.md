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

| Strategy | Weights (ICLN / BGRN / XLE) | Green Share | Ann. Return | Ann. Volatility | CAPM Beta | Sharpe | Sortino | 95% Daily CVaR | Max Drawdown |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Unconstrained Max Sharpe** | 0.0% / 0.0% / 100.0% | 0.0% | 17.34% | 25.81% | 0.58 | 0.52 | 0.78 | -3.74% | -28.25% |
| **ESG-Constrained Max Sharpe (≥60% Green)** | 0.0% / 60.0% / 40.0% | 60.0% | 7.63% | 11.79% | 0.36 | 0.31 | 0.44 | -1.64% | -11.09% |
| **ESG-Constrained Min Variance (≥60% Green)** | 0.0% / 92.7% / 7.3% | 92.7% | 2.33% | 7.36% | 0.24 | -0.23 | -0.31 | -1.06% | -19.83% |

### Analytical Takeaways
* **The Risk-Return Trade-off of ESG Mandates:** Enforcing a ≥60% green allocation reduces the maximum achievable Sharpe ratio by **0.21** (from `0.52` to `0.31`), but delivers substantial downside protection—cutting annualized volatility by **54.3%** (`25.81%` → `11.79%`), 95% Daily CVaR (Expected Shortfall) by **56.1%** (`-3.74%` → `-1.64%`), and Maximum Drawdown by **60.7%** (`-28.25%` → `-11.09%`).
* **Green Bonds vs. Clean Energy Equities:** Under the 5-year sample period, the optimizer fulfills the green constraint entirely through **Green Bonds (`BGRN`)** rather than **Clean Energy Equities (`ICLN`)**, reflecting how higher interest-rate sensitivity and equity volatility weighed on clean-energy stocks while green fixed income acted as a low-beta (`0.36` portfolio beta) stabilizer.
* **Minimum-Variance Trade-off:** Pushing green bond exposure to `92.7%` minimizes daily tail risk (`-1.06%` 95% CVaR; `7.36%` volatility), but yields an annualized return (`2.33%`) below the `4.0%` risk-free rate, resulting in a negative Sharpe ratio (`-0.23`).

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
