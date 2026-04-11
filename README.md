# Momentum Trading Strategy

A systematic momentum trading strategy built on U.S. equities with a focus on
real-world robustness — not just in-sample performance.

## Overview

Most backtests look great on paper. This one is stress-tested. The strategy
implements cross-sectional momentum with walk-forward validation, volatility
filtering, and a full robustness testing suite to evaluate how performance
degrades under realistic conditions.

## Key Features

- **Walk-forward validation** — avoids lookahead bias, tests on rolling out-of-sample windows
- **Volatility filtering** — regime-aware position sizing based on realized volatility
- **Robustness testing** — performance evaluated under:
  - Transaction costs
  - Execution delay
  - Data corruption
  - Random noise injection
- **Regime analysis** — strategy performance decomposed by market regime
- **Monte Carlo simulation** — 5,000 bootstrapped paths to validate stability

## Results

| Metric | Value |
|---|---|
| Sharpe Ratio (with costs) | 1.31 |
| Max Drawdown | -4.4% |
| P(Drawdown > 20%) | 0% across 5,000 Monte Carlo paths |

## Tech Stack

- Python
- yfinance — market data
- pandas / numpy — data processing
- matplotlib — visualization

## How to Run

```bash
git clone https://github.com/Shivansh-96/Momentum-Trading-Strategy.git
cd Momentum-Trading-Strategy
pip install yfinance pandas numpy matplotlib
jupyter notebook momentum_strategy_1.ipynb
```

## Data Source

Yahoo Finance via `yfinance`. No paid data required.