# Paper Bot Lab — Latest Report

Updated: 2026-12-08T10:30:31.370914-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,840.82 | -1.59% | $7,873.45 | $10,051.61 | $-158.19 | $-0.98 | AAPL |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,844.37 (-21.56%)

- BOT_D: -1.59% vs benchmark -21.56% → ahead by 19.96 points
- BOT_A: -3.26% vs benchmark -21.56% → ahead by 18.30 points
- BOT_C: -8.89% vs benchmark -21.56% → ahead by 12.66 points
- BOT_B: -16.25% vs benchmark -21.56% → ahead by 5.30 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $352.23 | $351.60 | $345.18 | 50.5 | 0.33% | $360.81 | 0.17 | +0 |
| NVDA | $131.70 | $151.92 | $190.89 | 39.8 | -13.25% | $177.51 | -1.62 | -1 |
| AMD | $420.62 | $473.58 | $522.97 | 38.7 | -8.08% | $593.93 | -1.04 | +1 |
| MSFT | $468.94 | $493.61 | $514.84 | 32.8 | -1.62% | $544.19 | -1.09 | -1 |

## Actions this run

- BOT_D BUY AAPL @ 352.40 — Conservative Confirmation entry rule satisfied

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
