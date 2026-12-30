# Markowitz Portfolio Optimisation under Long-Only Constraints: Evidence from the S&P 500 and ETFs over 30 Years

[Bachelor’s thesis (PDF)](paper/Koyuncu_2026_Bachelor_Thesis.pdf) · University of Neuchâtel · May 2026

## Summary

The tangency portfolio maximises the estimated Sharpe ratio by construction.
Does its advantage over the global minimum variance portfolio (GMVP) survive
out of sample? I examine this question under a long-only constraint, first with
100 stocks drawn from the S&P 500 and then with 21 US-listed exchange-traded
funds (ETFs).

In my thesis, I find that the tangency portfolio keeps its lead in both
samples, but by a narrow margin. Much of its in-sample advantage disappears
out of sample, and the ranking varies across market regimes. How much I gain
from maximising the Sharpe ratio therefore depends on the period and the
assets I consider.

*After submission.* When I repeated the analysis, the GMVP came out ahead
for the S&P 500 stocks. The ranking for the ETFs was unchanged.

## Data and method

I use monthly adjusted prices from Yahoo Finance and the one-month US Treasury
bill rate from Kenneth French’s Data Library. I estimate both portfolios over
eleven years, with all the capital invested and no short selling.

To minimise portfolio variance, I need to estimate the covariance matrix of
asset returns. To maximise the Sharpe ratio, I also need to estimate expected
returns. I use the GMVP as a benchmark to ask how much I gain, if anything,
by relying on those additional estimates.

## Results reported in the thesis

The figures below are monthly Sharpe ratios from Tables 1 and 2 (pp. 26–27).

| Sample | Estimation period | Out-of-sample period | GMVP | Tangency |
|---|---|---|---:|---:|
| 100 stocks drawn from the S&P 500 | 1995–2005 | 2006–2025 | 0.2151 | 0.2594 |
| 21 US-listed ETFs | 2005–2015 | 2016–2025 | 0.0600 | 0.1308 |

The two evaluation periods differ. I compare the portfolios within each row.
The difference between rows could also reflect the market conditions in
2006–2015, a period covered only by the stock sample.

## Limitations and replication status

**Stock selection.** I drew the stocks from the February 2026 constituents
of the S&P 500. This introduces survivorship bias. I have yet to recover the
exact list of 100 stocks used in the thesis. The list of eligible stocks
changed between runs, so using the same random seed did not preserve the
sample. Adjusted prices also changed. I cannot yet separate the effects of
these changes on the ranking.

**Portfolio weights.** In Section 4.4 (p. 22), I describe the strategy as
buy and hold. Equation (17) and my calculation apply the same weights to
each month’s returns. This implies monthly rebalancing at zero cost.
Under buy and hold, the weights would drift as asset prices changed.
I have yet to measure how this distinction affects the results.

This version contains the thesis. I plan to document the replication
separately. The code and data are not yet included.

## Selected references

- Markowitz, H. (1952). Portfolio selection. *The Journal of Finance*, 7(1), 77–91.
- Sharpe, W. F. (1966). Mutual fund performance. *The Journal of Business*, 39(1), 119–138.

## Authors

**Avole Koyuncu** · Bachelor’s thesis in Economics, University of Neuchâtel

I wrote this thesis under the supervision of Professor Michael Hasler.

This repository was created with the help of AI. 
