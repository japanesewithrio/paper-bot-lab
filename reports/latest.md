# Paper Bot Lab — Latest Report

Updated: 2026-12-01T11:30:31.967549-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,235.14 | -7.65% | $9,235.14 | $10,007.62 | $-764.86 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,296.40 (-17.04%)

- BOT_D: -1.58% vs benchmark -17.04% → ahead by 15.45 points
- BOT_A: -3.26% vs benchmark -17.04% → ahead by 13.78 points
- BOT_C: -7.65% vs benchmark -17.04% → ahead by 9.39 points
- BOT_B: -16.25% vs benchmark -17.04% → ahead by 0.78 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $350.63 | $350.25 | $344.10 | 52.5 | -1.02% | $360.81 | 0.07 | +2 |
| NVDA | $157.25 | $164.50 | $199.51 | 45.2 | 1.14% | $209.09 | -0.39 | +2 |
| AMD | $459.11 | $477.71 | $540.10 | 43.3 | 11.14% | $593.93 | -0.36 | +0 |
| MSFT | $478.63 | $512.11 | $518.90 | 20.6 | -3.53% | $559.12 | -1.57 | +3 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
