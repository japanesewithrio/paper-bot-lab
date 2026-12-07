# Paper Bot Lab — Latest Report

Updated: 2026-12-07T11:00:31.521746-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,763.34 (-22.37%)

- BOT_D: -1.58% vs benchmark -22.37% → ahead by 20.78 points
- BOT_A: -3.26% vs benchmark -22.37% → ahead by 19.11 points
- BOT_C: -8.89% vs benchmark -22.37% → ahead by 13.47 points
- BOT_B: -16.25% vs benchmark -22.37% → ahead by 6.11 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $347.33 | $351.41 | $344.86 | 43.4 | -1.09% | $360.81 | -1.08 | -1 |
| NVDA | $132.06 | $154.36 | $192.87 | 39.8 | -15.75% | $179.91 | -1.76 | +0 |
| AMD | $427.29 | $478.12 | $526.78 | 39.8 | -7.86% | $593.93 | -1.02 | +0 |
| MSFT | $453.21 | $497.16 | $515.55 | 19.2 | -4.64% | $548.27 | -1.76 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
