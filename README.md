# Gold as a Swedish Investor: Currency Risk, Decomposition & Hedging

**Author:** Tim Gadd Faller  
**Period:** 2015–2025  
**Data:** Yahoo Finance (GC=F, USDSEK=X)

## Overview

Swedish investors buying gold take on two separate risk exposures: the commodity itself and the USD/SEK exchange rate. This project quantifies how much each component contributes to total portfolio risk, models time-varying volatility, and estimates tail risk using industry-standard measures.

The main finding is that currency exposure accounts for roughly a third of total SEK variance but is not a statistically significant return driver at monthly frequency — which shifts the hedge decision from a return question to a risk mandate question.

## Methods

- **Variance decomposition** — mathematical breakdown of SEK-denominated gold risk into commodity, currency and interaction components, with residual validation
- **GARCH(1,1) with Student-t innovations** — models volatility clustering and fat tails; alpha + beta = 0.99 indicates near-integrated volatility persistence
- **Historical and parametric VaR/CVaR** — tail risk estimation at 99% confidence for a 1M SEK position, with explicit discussion of the Basel sqrt(10) scaling limitation
- **OLS regression with HC3 robust standard errors** — tests USD strength (DXY proxy), USD/SEK and S&P 500 as macro drivers of gold returns
- **Hedging illustration** — compares unhedged (Gold SEK) vs hedged (Gold USD minus carry cost) under covered interest rate parity

## Key Results

| Metric | Gold USD | Gold SEK |
|--------|----------|----------|
| CAGR | 12.60% | 14.27% |
| Volatility | 15.33% | 18.30% |
| Sharpe (rf=2%) | 0.691 | 0.670 |
| VaR 99% (1d) | 2.60% | 2.88% |
| CVaR 99% (1d) | 3.53% | 3.72% |
| Max Drawdown | -20.87% | -19.49% |

**Variance decomposition:** 70% commodity risk, 33% FX risk  
**GARCH persistence (alpha+beta):** 0.99 (USD), 0.96 (SEK)  
**DXY regression coefficient:** -1.09 (p < 0.001)  
**USD/SEK regression coefficient:** 0.15 (p = 0.41, not significant)

## Requirements

```
pip install yfinance numpy pandas matplotlib scipy statsmodels arch jupyterlab
```

## Usage

Open `GoldFXrisk.ipynb` in Jupyter and run all cells in order.

## Limitations

- Futures roll costs on GC=F not modelled (estimated impact: -0.5 to -1.0% p.a. on CAGR)
- Hedge cost approximated without bid-ask spreads or margin requirements
- 10-day VaR uses Basel sqrt(10) rule — understates risk during high-volatility regimes
- Regression R² of 0.23 is typical for commodities but leaves most variation unexplained

---

*For analytical purposes only. Not investment advice.*
