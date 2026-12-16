# Hedge Fund Replication and Style Analysis

Recover a fund's exposures from its returns with Sharpe's constrained style analysis, track how they drift, and measure what is left as alpha.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Hedge-Fund-Replication/blob/main/hedge_fund_replication.ipynb)

## Data

Daily adjusted prices for ten factor ETFs from Yahoo Finance, 2013 to 2024. The fund is synthetic: a known mix of the ETFs plus noise.

## What is inside

- Unconstrained OLS loadings
- Constrained style analysis: weights between 0 and 1 that sum to 1
- Rolling one-year style weights, re-estimated monthly
- Replica versus fund, and the alpha left over

## Results from the saved run

Style analysis recovers the true weights to within about 1.5 points (for example 35.1% US equity against 35% true). The leftover alpha is −0.7% a year with 1.6% tracking error, which is noise, as it should be for a fund with no alpha.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, statsmodels). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- A synthetic fund is the easy case; real funds trade options and leverage that style analysis cannot see.

## License

MIT
