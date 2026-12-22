# Paper Bot Lab — Latest Report

Updated: 2026-12-22T10:00:32.724565-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,102.76 | -8.97% | $6,827.92 | $10,007.62 | $-896.10 | $-1.14 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,403.50 | -15.97% | $6,280.99 | $8,442.86 | $-1,625.35 | $28.85 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,906.37 (-20.94%)

- BOT_D: -1.70% vs benchmark -20.94% → ahead by 19.24 points
- BOT_A: -3.26% vs benchmark -20.94% → ahead by 17.68 points
- BOT_C: -8.97% vs benchmark -20.94% → ahead by 11.96 points
- BOT_B: -15.97% vs benchmark -20.94% → ahead by 4.97 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $335.44 | $344.49 | $345.66 | 43.1 | 2.73% | $359.49 | -0.94 | +0 |
| NVDA | $135.93 | $138.73 | $170.58 | 39.0 | 10.45% | $159.97 | -0.24 | -2 |
| AMD | $467.87 | $445.90 | $489.36 | 51.7 | 3.07% | $515.63 | 0.64 | -1 |
| MSFT | $460.33 | $459.59 | $498.75 | 44.3 | 9.17% | $501.75 | 0.03 | +1 |

## Actions this run

- BOT_C BUY MSFT @ 460.56 — News + Momentum entry rule satisfied

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
