# Risk, Return and Diversification: Five NIFTY 50 Stocks

This Project has been done as a part of an assignment of the winter project PortfolioX
at Finance and Analytics Club IITK.

Python analysis of five NIFTY 50 stocks from five sectors against the NIFTY 50 index,
covering returns, risk, correlation and diversification. Part B of the FAC Assignment 2.

## Repository layout
- `FAC.ipynb`: the full analysis (run top to bottom)
- `data/`: downloaded daily prices (`prices.csv`)
- `outputs/graphs/`: charts (growth, drawdown, scatter, heatmap, volatility curve)
- `outputs/tables/`: result tables (returns, risk, correlation, portfolio comparison)

## Stocks analysed
| Stock | Ticker | Sector |
|---|---|---|
| Reliance Industries | RELIANCE.NS | Energy / conglomerate |
| TCS | TCS.NS | IT services |
| ICICI Bank | ICICIBANK.NS | Banking |
| Maruti Suzuki | MARUTI.NS | Automobiles |
| Sun Pharma | SUNPHARMA.NS | Pharma |

Benchmark: NIFTY 50 (^NSEI).
**Why these stocks:** 

This code has been implemented for 5 stocks,
namely Reliance, TCS, ICICI bank, Maruti and SunPharma.
These have been carefully chosen to include a
variety of stocks, like:

Maruti, a cyclical stock which rises and falls directly with
the economy(people are more likely to buy a car when the economy
is good than bad, and other factors like fuel prices and prices
of raw material directly affect it)

SunPharma, a defensive stock, as it deals in the pharmaceutical
business and medicines are sold more or less irrespective of the
economy or other factors(interest rates or inflation)

ICICI bank, which is directly tied to the economy

Reliance, which is a mixed stock as it is a hybrid conglomerate
of several industries under the Reliance brand

TCS earns about 94% of its revenue outside India (North America
~48%, UK and Europe ~33%, India only ~6%), mostly in dollars,
pounds and euros, but reports in rupees. A fall in the rupee
therefore raises its rupee revenue and, because most of its
costs are in rupees, its margins.


## Data
- Source: Yahoo Finance via the `yfinance` library, daily adjusted closing prices
  (adjusted for splits and dividends).
- Period: 20 Dec 2021 to 18 Dec 2026 (about 5 years, 1234 trading days).
- Risk-free rate: 6.5% per year. Trading days per year: 252.

## How to run
```bash
pip install yfinance pandas numpy matplotlib seaborn
```
Open `FAC.ipynb` in VS Code or Jupyter and run all cells.
(`prices.csv` is included, so results can be reproduced without re-downloading.)

## Methodology
- **Returns:** simple = P_t/P_(t-1) - 1; log = ln(P_t/P_(t-1)).
- **Annualised return:** mean daily return x 252. **CAGR:** (final/initial)^(1/years) - 1.
- **Volatility:** sample standard deviation of daily returns x sqrt(252).
- **Sharpe ratio:** (annualised return - 6.5%) / annualised volatility.
- **Maximum drawdown:** largest fall from a running peak of the growth of Rs 1.
- **Portfolios:** daily weighted sum of stock returns, i.e. assumes rebalancing to
  target weights every day.

## Key results
| | Ann. return | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal-weight portfolio | 12.91% | 13.83% | 0.464 | -18.82% |
| Custom-weight portfolio | 15.21% | 13.62% | 0.640 | -15.42% |
| NIFTY 50 | 9.84% | 13.83% | 0.242 | -16.47% |

Custom weights: Reliance 15%, TCS 15%, ICICI Bank 25%, Maruti 15%, Sun Pharma 30%.


- Individual stocks ranged from -1.6% (TCS) to 23.4% (Sun Pharma) annualised return.
- Diversification cut volatility from 21.8% (weighted average of the five stocks)
  to 13.8%, because average pairwise correlation is only 0.25.

![Growth of Rs 1](outputs/graphs/b1_growth.png)
![Correlation heatmap](outputs/graphs/b3_heatmap.png)
![Volatility curve](outputs/graphs/b4_vol_curve.png)

## Limitations
- Results cover one five-year period and do not predict the future.
- Ignores taxes, brokerage and trading costs.
- The custom-weight portfolio was chosen with hindsight, so its advantage over equal
  weight may not repeat.
- Correlations rise during market crashes, so diversification benefits are
  smaller exactly when they matter most.

## Disclaimer
Educational project. Not investment advice.