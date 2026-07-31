# Options-Market

A small collection of Python scripts exploring options pricing, risk analytics,
and basic quantitative trading strategies. Each script is self-contained and
can be run independently.

## Contents

| Script | What it does |
| --- | --- |
| `butterfloy_spread.py` | This program calculates the final profit or loss of a Long Call Butterfly strategy using the three strike prices, option premiums, and the stock's price at expiry. |
| `q5.py` | Calculates the total cost of a **protective put** strategy (Stock Price + Put Option Premium). |
| `Volatility_check.py` | Downloads 1 year of daily prices via `yfinance` for AAPL, GOOGL, MSFT, AMZN, META and prints **daily and annualized volatility** for each. |
| `technical_indicator.py` | Implements the **MACD** indicator on the SENSEX, generates buy/sell signals, runs a simple backtest, and reports the final portfolio value and Sharpe ratio. |
| `montecarlo.py` | Runs a **Monte Carlo simulation** of future AAPL prices using log-returns, plots the historical and simulated paths, and exports the simulations to `monte_carlo_simulations.xlsx`. |
| `var.py` | Loads a portfolio of asset prices from `historical_prices.csv`, applies user-defined weights, and estimates the **Value at Risk (VaR)** at 95% confidence using the historical method. |

## Requirements

- Python 3.9+
- The following packages:

```bash
pip install yfinance numpy pandas matplotlib openpyxl
```

Some scripts pull market data from Yahoo Finance, so an internet connection is
required for them to run.

## Usage

Run any script directly with Python:

```bash
python butterfloy_spread.py
python q5.py
python Volatility_check.py
python technical_indicator.py
python montecarlo.py
python var.py
```

Notes:

- `var.py` expects a CSV named `historical_prices.csv` in the working
  directory, with a `Date` column and one price column per asset. Adjust the
  `weights` array to match the number of assets in your file.
- `montecarlo.py` writes its output to `monte_carlo_simulations.xlsx` in the
  current directory (requires `openpyxl`).
- `technical_indicator.py` and `montecarlo.py` open matplotlib windows; on a
  headless machine, switch the matplotlib backend or save figures to disk
  instead of calling `plt.show()`.


