# Momentum Trading Strategy

Long-only moving-average momentum strategy with a volatility filter on 25 hand-picked US large caps, tested **walk-forward** and stress-tested through a single shared backtest function.

> This repository contains no stored results. Run the notebook and read the tables it prints; do not quote numbers from anywhere else.

## What the notebook does

1. Downloads daily prices (Yahoo Finance, 2018 to 2024). Data before 2021 is used for indicator warm-up and for the first parameter selection.
2. Computes indicators on the full history, then slices, so the moving averages are already warmed up at the start of the test period.
3. **Walk-forward selection:** for each test year 2021 to 2024, picks the (short, long) moving-average pair from a small grid (short in 10/20/50, long in 100/150/200) using only data from before that year. Yearly signals are stitched into one out-of-sample signal. Volatility-filter windows (20/60) are fixed in advance.
4. **One backtest function** (`backtest`) runs every scenario: 1-day signal lag, equal weights with cash otherwise, costs charged on absolute weight changes, optional volatility targeting (10%, scaling clipped to 0.5x to 2x).
5. **Stress tests** on the same signal: no costs, 3x costs, 2-day delay, 5% missing returns (treated as zero) and return noise (the last two over 200 random seeds, shown as mean ± sd).
6. **Benchmarks:** equal-weight of the 25 stocks and SPY buy-and-hold.
7. **Regime and calendar-year analysis:** SPY above / below its 200-day average, and per year.
8. **Block bootstrap** (5,000 paths, mean block 20 days) of the net strategy returns to show sampling uncertainty. This is not a statement that large drawdowns are impossible.

## Limitations

- The 25 stocks were chosen with hindsight (survivorship bias).
- Four out-of-sample years is a short sample.
- Long-only, daily close-to-close, flat per-trade cost, no market impact, taxes or borrowing.
- Sharpe ratios do not subtract the risk-free rate.
- The volatility-targeted variant can use up to 2x leverage with no financing cost.
- The volatility-filter and regime windows were fixed in advance but not tested for sensitivity.

## How to run

```bash
git clone https://github.com/Shivansh-96/Momentum-Trading-Strategy.git
cd Momentum-Trading-Strategy
pip install -r requirements.txt
jupyter notebook momentum_strategy_1.ipynb
```

Requires internet access for Yahoo Finance via `yfinance`.
