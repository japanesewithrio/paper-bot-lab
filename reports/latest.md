# Paper Bot Lab — Latest Report

Updated: 2026-12-03T10:27:03.895719-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,233.99 | -7.66% | $6,926.36 | $10,007.62 | $-764.86 | $-1.15 | AMD |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,171.88 (-18.28%)

- BOT_D: -1.58% vs benchmark -18.28% → ahead by 16.70 points
- BOT_A: -3.26% vs benchmark -18.28% → ahead by 15.02 points
- BOT_C: -7.66% vs benchmark -18.28% → ahead by 10.62 points
- BOT_B: -16.25% vs benchmark -18.28% → ahead by 2.03 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $346.09 | $351.06 | $344.52 | 39.8 | -3.48% | $360.81 | -1.15 | +0 |
| NVDA | $147.91 | $159.10 | $196.40 | 41.9 | -1.78% | $196.17 | -0.81 | -2 |
| AMD | $476.19 | $475.97 | $534.09 | 35.3 | 12.36% | $593.93 | 0.00 | +3 |
| MSFT | $466.24 | $505.29 | $517.74 | 19.7 | -5.36% | $557.61 | -1.77 | +1 |

## Actions this run

- BOT_C BUY AMD @ 476.42 — News + Momentum entry rule satisfied

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
