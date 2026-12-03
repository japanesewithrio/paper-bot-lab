# Paper Bot Lab — Latest Report

Updated: 2026-12-03T14:30:32.267670-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,266.56 | -7.33% | $6,926.36 | $10,007.62 | $-764.86 | $31.41 | AMD |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,213.14 (-17.87%)

- BOT_D: -1.58% vs benchmark -17.87% → ahead by 16.29 points
- BOT_A: -3.26% vs benchmark -17.87% → ahead by 14.61 points
- BOT_C: -7.33% vs benchmark -17.87% → ahead by 10.53 points
- BOT_B: -16.25% vs benchmark -17.87% → ahead by 1.62 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $345.81 | $351.07 | $344.52 | 39.9 | -3.56% | $360.81 | -1.22 | +0 |
| NVDA | $149.25 | $159.17 | $196.42 | 42.4 | -0.90% | $196.17 | -0.72 | -2 |
| AMD | $482.90 | $476.30 | $534.22 | 36.4 | 13.95% | $593.93 | 0.13 | +3 |
| MSFT | $466.94 | $505.33 | $517.75 | 19.9 | -5.22% | $557.61 | -1.74 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
