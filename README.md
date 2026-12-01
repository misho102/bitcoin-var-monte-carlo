# Bitcoin vs S&P 500: Value at Risk and Expected Shortfall

How risky is Bitcoin compared to the S&P 500 and which VaR method actually holds up on real data?

This project estimates 1-day Value at Risk (VaR) and Expected Shortfall (ES) for Bitcoin and the S&P 500 with 3 methods and backtests them on 6 years of daily data.

## Data
- Daily closing prices from Yahoo Finance (`yfinance`), 2019-01-01 to 2025-12-31
- Bitcoin (BTC-USD): 2,556 daily log returns
- S&P 500 (^GSPC): 1,759 daily log returns

## Methods
1. Descriptive statistics and normality checks (skewness, kurtosis, Jarque-Bera test, days below −3σ)
2. Historical VaR
3. Parametric VaR (normal distribution)
4. Monte Carlo VaR (Student's t distribution fitted to the returns, 10,000 simulations)
5. Historical Expected Shortfall
6. Rolling-window backtest 2020–2025 (365 days for Bitcoin, 252 for the S&P 500) with the Kupiec test

## Key results
- Neither asset is normally distributed: kurtosis is 18.9 for Bitcoin and 15.5 for the S&P 500 (Jarque-Bera p < 0.001). Bitcoin had 22 days below −3σ versus 3.5 expected under normality.
- At 99% the normal model underestimates Bitcoin's tail risk: parametric VaR is 7.51% versus 9.10% historical. ES at 99% is 13.07%, so on the worst 1% of days the average loss is 44% larger than VaR.
- Bitcoin backtest at 99%: historical VaR (24 breaches vs 21.9 expected) and Monte Carlo VaR (16 breaches) pass the Kupiec test, while parametric VaR fails (36 breaches, p = 0.0056).
- For the S&P 500 all 3 methods fail at 99%: a 1-year window did not prepare the models for the March 2020 crash.

## Figures
![Bitcoin returns vs normal distribution](figura1.png)
![Bitcoin VaR 99% by 3 methods](figura2.png)
![Breaches vs expected at 99%](figura33.png)
![Monte Carlo price paths for Bitcoin](figura4.png)

## Limitations
- 1-year rolling window
- The fitted t distribution for the S&P 500 has ν < 2 (infinite variance)
- The Kupiec test does not check whether breaches cluster (no Christoffersen test)
- No GARCH model

## How to run
`pip install numpy pandas matplotlib scipy yfinance openpyxl`

Open `CaBkursova.ipynb` and run all cells. The Monte Carlo backtest takes about 4 minutes. The random seed is fixed (42), so results are reproducible.

Code comments and chart labels are in Bulgarian.
