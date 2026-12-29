# Paper Bot Lab — Latest Report

Updated: 2026-12-29T14:00:31.044923-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,080.35 | -9.20% | $9,080.35 | $10,007.62 | $-919.65 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,044.99 (-19.55%)

- BOT_D: -1.70% vs benchmark -19.55% → ahead by 17.85 points
- BOT_A: -3.26% vs benchmark -19.55% → ahead by 16.29 points
- BOT_C: -9.20% vs benchmark -19.55% → ahead by 10.35 points
- BOT_B: -15.37% vs benchmark -19.55% → ahead by 4.18 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $343.44 | $342.13 | $345.74 | 39.2 | 0.53% | $354.63 | 0.16 | +0 |
| NVDA | $139.74 | $136.47 | $164.21 | 58.5 | 3.58% | $159.97 | 0.33 | +0 |
| AMD | $477.50 | $459.25 | $482.76 | 61.9 | 0.42% | $515.63 | 0.54 | -1 |
| MSFT | $460.70 | $453.86 | $492.84 | 42.4 | 0.42% | $484.72 | 0.42 | +0 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
