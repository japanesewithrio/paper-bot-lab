# Paper Bot Lab — Latest Report

Updated: 2026-12-21T10:00:32.034899-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,109.54 | -8.90% | $6,833.01 | $10,007.62 | $-889.32 | $-1.14 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,432.42 | -15.68% | $6,280.99 | $8,432.42 | $-1,625.35 | $57.77 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,125.03 (-18.75%)

- BOT_D: -1.70% vs benchmark -18.75% → ahead by 17.05 points
- BOT_A: -3.26% vs benchmark -18.75% → ahead by 15.49 points
- BOT_C: -8.90% vs benchmark -18.75% → ahead by 9.85 points
- BOT_B: -15.68% vs benchmark -18.75% → ahead by 3.07 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $340.00 | $344.71 | $345.58 | 39.7 | 3.77% | $359.49 | -0.48 | +0 |
| NVDA | $141.31 | $140.14 | $172.37 | 38.7 | 18.53% | $171.47 | 0.09 | +0 |
| AMD | $498.69 | $444.76 | $491.73 | 55.6 | 19.94% | $515.63 | 1.61 | +0 |
| MSFT | $462.16 | $461.40 | $500.43 | 45.5 | 9.43% | $508.64 | 0.03 | +3 |

## Actions this run

- BOT_C BUY MSFT @ 462.40 — News + Momentum entry rule satisfied

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
