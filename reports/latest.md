# Paper Bot Lab — Latest Report

Updated: 2026-12-04T11:00:32.151673-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,866.18 (-21.34%)

- BOT_D: -1.58% vs benchmark -21.34% → ahead by 19.76 points
- BOT_A: -3.26% vs benchmark -21.34% → ahead by 18.08 points
- BOT_C: -8.89% vs benchmark -21.34% → ahead by 12.44 points
- BOT_B: -16.25% vs benchmark -21.34% → ahead by 5.08 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $346.96 | $351.22 | $344.76 | 38.6 | -1.59% | $360.81 | -1.04 | +0 |
| NVDA | $137.23 | $157.02 | $194.70 | 39.3 | -9.95% | $194.89 | -1.46 | -1 |
| AMD | $441.73 | $478.65 | $530.65 | 38.1 | 3.29% | $593.93 | -0.75 | +3 |
| MSFT | $452.21 | $501.11 | $516.84 | 16.2 | -6.98% | $548.27 | -2.06 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
