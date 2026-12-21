# Paper Bot Lab — Latest Report

Updated: 2026-12-21T11:30:32.695538-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,125.20 | -8.75% | $6,833.01 | $10,007.62 | $-889.32 | $14.53 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,437.67 | -15.62% | $6,280.99 | $8,437.67 | $-1,625.35 | $63.02 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,132.90 (-18.67%)

- BOT_D: -1.70% vs benchmark -18.67% → ahead by 16.97 points
- BOT_A: -3.26% vs benchmark -18.67% → ahead by 15.41 points
- BOT_C: -8.75% vs benchmark -18.67% → ahead by 9.92 points
- BOT_B: -15.62% vs benchmark -18.67% → ahead by 3.05 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $340.84 | $344.76 | $345.60 | 40.8 | 4.02% | $359.49 | -0.41 | +0 |
| NVDA | $141.54 | $140.18 | $172.39 | 39.2 | 18.72% | $171.47 | 0.11 | +0 |
| AMD | $494.63 | $444.64 | $491.69 | 55.1 | 18.96% | $515.63 | 1.50 | +0 |
| MSFT | $465.35 | $461.56 | $500.50 | 46.7 | 10.18% | $508.64 | 0.16 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
