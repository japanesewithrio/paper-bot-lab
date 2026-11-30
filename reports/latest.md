# Paper Bot Lab — Latest Report

Updated: 2026-11-30T09:31:01.584431-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,900.56 | -0.99% | $7,886.46 | $10,051.61 | $-141.92 | $42.49 | AAPL |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,235.14 | -7.65% | $9,235.14 | $10,007.62 | $-764.86 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $359.04 | $349.94 | $343.99 | 59.8 | 2.76% | $360.81 | 1.35 | -2 |
| NVDA | $147.66 | $166.54 | $200.83 | 37.7 | -10.61% | $209.97 | -0.92 | +1 |
| AMD | $431.67 | $478.25 | $543.29 | 40.1 | -4.71% | $593.93 | -0.92 | +0 |
| MSFT | $494.35 | $514.00 | $519.55 | 22.9 | 0.28% | $559.12 | -1.01 | +1 |

## Actions this run

- BOT_C SELL AAPL @ 358.86 — negative news

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
