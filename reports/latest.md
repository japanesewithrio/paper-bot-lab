# Paper Bot Lab — Latest Report

Updated: 2026-12-07T10:00:32.227876-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,760.22 (-22.40%)

- BOT_D: -1.58% vs benchmark -22.40% → ahead by 20.82 points
- BOT_A: -3.26% vs benchmark -22.40% → ahead by 19.14 points
- BOT_C: -8.89% vs benchmark -22.40% → ahead by 13.50 points
- BOT_B: -16.25% vs benchmark -22.40% → ahead by 6.14 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $350.48 | $351.57 | $344.92 | 47.6 | -0.20% | $360.81 | -0.30 | -1 |
| NVDA | $129.26 | $154.21 | $192.81 | 38.8 | -17.54% | $179.91 | -1.92 | +0 |
| AMD | $424.43 | $477.79 | $526.64 | 39.1 | -8.47% | $593.93 | -1.07 | +0 |
| MSFT | $456.19 | $497.33 | $515.61 | 21.7 | -4.02% | $548.27 | -1.66 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
