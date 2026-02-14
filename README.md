# Portfolio Stress Testing and VaR Backtesting

## Author
Behnia Khaleghi

## Objective
Evaluate downside risk using Historical and Parametric (Gaussian) Value-at-Risk (VaR) and Expected Shortfall (ES), and assess model adequacy via rolling-window backtesting.

## Data
- Assets: SPY, AAPL, MSFT, JPM, XOM, TSLA
- Start Date: 2016-01-01
- Frequency: Daily adjusted close
- Source: Yahoo Finance (yfinance)

## Methodology
1. Compute log returns
2. Normality check (Jarque–Bera)
3. Risk metrics:
   - Historical VaR (95%, 99%)
   - Gaussian VaR (95%, 99%)
   - Historical ES (95%, 99%)
   - Gaussian ES (95%, 99%)
4. Rolling 250-day VaR and violation rate

## Key Findings
- Returns are strongly non-normal (Jarque–Bera p-value ~ 0).
- Gaussian VaR tends to underestimate tail risk (especially at 99%).
- ES captures extreme downside risk more effectively.
- Rolling VaR violation rate is close to the theoretical 5%.
  
## Statistical Backtesting

### Kupiec Test Result
The Kupiec likelihood ratio test yields a p-value of 0.104, 
indicating that the observed violation rate is not statistically 
different from the expected 5% level.

Therefore, the rolling 95% VaR model cannot be rejected and is 
statistically adequate.

## Figures

### Returns Distribution
![Histogram](figures/returns_histogram.png)

### VaR Comparison
![VaR Comparison](figures/var_comparison.png)

### Rolling VaR Backtest
![Rolling VaR](figures/rolling_var.png)

## How to Run
Open `01_download_data.ipynb` and run all cells top-to-bottom.