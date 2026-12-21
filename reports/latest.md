# Paper Bot Lab — Latest Report

Updated: 2026-12-21T11:00:33.105774-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,123.70 | -8.76% | $6,833.01 | $10,007.62 | $-889.32 | $13.02 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,429.89 | -15.70% | $6,280.99 | $8,436.25 | $-1,625.35 | $55.24 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,149.51 (-18.50%)

- BOT_D: -1.70% vs benchmark -18.50% → ahead by 16.81 points
- BOT_A: -3.26% vs benchmark -18.50% → ahead by 15.25 points
- BOT_C: -8.76% vs benchmark -18.50% → ahead by 9.74 points
- BOT_B: -15.70% vs benchmark -18.50% → ahead by 2.80 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $339.61 | $344.79 | $345.61 | 41.4 | 3.64% | $359.49 | -0.54 | +0 |
| NVDA | $142.31 | $140.23 | $172.41 | 40.1 | 19.37% | $171.47 | 0.16 | +0 |
| AMD | $499.56 | $444.86 | $491.77 | 55.9 | 20.15% | $515.63 | 1.62 | +0 |
| MSFT | $465.04 | $461.57 | $500.50 | 46.7 | 10.11% | $508.64 | 0.15 | +3 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
