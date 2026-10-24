# Market Making Simulator

A modular Python framework for simulating market activity, managing an order book, generating machine-learning signals, and evaluating market-making strategies through backtesting. It includes a Monte Carlo study of the Avellaneda–Stoikov (2008) optimal quoting model, an adverse-selection analysis, and parameter sensitivity experiments.

## Overview

This project explores the engineering and quantitative concepts behind algorithmic market making. It combines an exchange simulation, order-flow features, market-regime modeling, and a backtesting workflow to evaluate strategy behavior.

## Key Components

- **Order Book and Exchange Engine** — manages simulated orders and exchange interactions.
- **Market Simulation** — generates market events under configurable market regimes.
- **Order-Flow Features** — calculates market features such as mid-price, spread, bid and ask volume, and order-book imbalance.
- **Machine-Learning Signals** — uses model probabilities to produce directional signals.
- **Market-Making Strategy** — makes quoting decisions and manages inventory through the backtest engine.
- **Backtesting** — tracks trades, equity, and profit and loss (PnL).
- **Avellaneda–Stoikov Monte Carlo** — simulates mid-price paths (geometric Brownian motion) and market-maker PnL and inventory under the A–S optimal quoting framework.
- **Adverse Selection Model** — studies how signal noise from informed traders affects optimal spread and PnL per trade.
- **Sensitivity Analysis** — measures how optimal spread, PnL, and risk-adjusted return respond to risk aversion and volatility.

## Technology Stack

- Python
- NumPy
- pytest
- Machine-learning and quantitative strategy components

## Project Structure

```text
src/
└── market_maker/
    ├── backtest/
    ├── features/
    ├── ml/
    ├── orderbook/
    └── simulation/
tests/
```

The directory layout above is a high-level overview; individual files and responsibilities may vary as the project evolves.

## Installation

Clone the repository:

```bash
git clone https://github.com/Qivoxe/Market-making.git
cd Market-making
```

Create and activate a virtual environment.

**Windows PowerShell**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Install the project dependencies using the repository's dependency file, if provided. For example:

```powershell
pip install -r requirements.txt
```

## Run Tests

Run the test suite from the project root:

```powershell
pytest -q
```

## Run a Backtest

The repository includes a market-making backtest runner. Its configuration supports parameters such as the number of simulation steps and random seed.

Use the project's runner or comparison module to execute the backtest. Check the current module interfaces before adapting example commands.

## Results

### Avellaneda–Stoikov Monte Carlo

Mid-price follows geometric Brownian motion starting at 50 over a normalized horizon of t ∈ [0, 1]. The table summarizes terminal PnL across all simulated paths.

| Metric                    | Value  |
| ------------------------- | -----: |
| Paths                     | 1,500  |
| Mean terminal PnL         | 0.747  |
| Std. dev. of terminal PnL | 1.484  |
| Sharpe ratio (see note)   | 0.504  |
| 5th percentile PnL        | −1.040 |
| 95th percentile PnL       | 3.521  |
| Paths with positive PnL   | 51.1%  |
| Max drawdown (proxy)      | −5.650 |

Terminal PnL percentiles: p5 ≈ −1.0, p25 ≈ 0.0, p50 ≈ 0.1, p75 ≈ 1.4, p95 ≈ 3.5.

Notes on interpretation:

- **Sharpe ratio** here is the mean divided by the standard deviation of terminal PnL across paths (0.747 / 1.484 ≈ 0.50). It is a cross-path signal-to-noise ratio, not an annualized return Sharpe.
- **Optimal spread** is largest at t = 0 (about 1.65) and declines toward about 1.3 at t = 1. It does not reach zero because the model's spread has a component that does not depend on time remaining; only the inventory-risk term shrinks as the horizon closes.
- **Inventory** is centered at zero, and its standard deviation widens over the horizon (the ±2 std band reaches roughly ±2 shares by t = 1).
- **Standard error** of mean terminal PnL is about 1.484 / √1500 ≈ 0.038, so differences smaller than roughly 0.1 in mean PnL are not distinguishable from noise at this path count.
- Model parameters are set in `configs/`.

![Avellaneda–Stoikov Model](results/avellaneda_stoikov.png)

### Adverse Selection Analysis

Informed traders are modeled through signal noise (σ_signal, swept from 1.0 to 15.0 across 10 levels). Mean PnL per trade is highest at the narrowest spreads and falls as spreads widen. Across the sweep, maximum PnL per trade declines from roughly 24 at low noise to roughly 22.5 at high noise. The optimal-spread curve is noisy across σ_signal and should be read as a trend, not point estimates.

![Adverse Selection Analysis](results/adverse_selection.png)

### Sensitivity Analysis

- **Risk aversion:** a higher risk-aversion parameter widens the optimal spread at t = 0 (from roughly 1.75 to 3.1 over the swept range). The Sharpe ratio stays within about 0.50–0.54, a range comparable to the sampling error, so it should not be read as evidence of a real effect.
- **Volatility:** higher volatility widens the optimal spread (from roughly 2.0 to 3.8 over the swept range) while mean terminal PnL drifts down from about 0.75 to 0.60.

![Sensitivity Analysis](results/sensitivity.png)

## Example Experiment

One local event-driven simulation with a fixed seed produced:

| Metric              | Observed result |
| ------------------- | --------------: |
| Simulation steps    |             100 |
| Equity observations |             100 |
| Trades              |              40 |
| Reported PnL        |         +0.9748 |

This is a single run of the event-driven backtest and is separate from the Monte Carlo study above. It is not evidence of consistent profitability. Results depend on the configuration, random seed, market assumptions, and strategy behavior.

## Limitations

- Results come from synthetic price paths (GBM), not real market data.
- The Monte Carlo uses 1,500 paths at a single configuration; parameter sweeps use the same budget per setting, so small differences between settings are within sampling noise.
- There is no baseline comparison yet, so the results do not show that A–S quoting beats a fixed symmetric-spread strategy.
- Transaction costs, latency, and queue-position effects are not modeled.
- "Max drawdown (proxy)" is an approximation of path drawdown, not a full mark-to-market drawdown.

## Future Improvements

- Evaluate performance across multiple random seeds and market regimes (single-configuration Monte Carlo is done; multi-regime comparison is not).
- Compare strategy results against baseline approaches, starting with a fixed symmetric-spread quoter at matched average spread.
- Analyze inventory risk, drawdown, and risk-adjusted returns (initial analysis above; add confidence intervals and common random numbers across parameter settings).
- Add reproducible experiment reports and visualizations.
- Improve realism in execution, transaction costs, and market dynamics.

## Disclaimer

This project is for educational and research purposes. Simulated performance does not guarantee real-world trading performance and should not be interpreted as investment advice.

## Author

**Shivam Roy**

GitHub: [Qivoxe](https://github.com/Qivoxe)
