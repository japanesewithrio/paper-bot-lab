# Paper Bot Lab — Latest Report

Updated: 2026-12-21T12:30:31.878199-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,103.90 | -8.96% | $9,103.90 | $10,007.62 | $-896.10 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,436.69 | -15.63% | $6,280.99 | $8,437.67 | $-1,625.35 | $62.04 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,127.80 (-18.72%)

- BOT_D: -1.70% vs benchmark -18.72% → ahead by 17.02 points
- BOT_A: -3.26% vs benchmark -18.72% → ahead by 15.46 points
- BOT_C: -8.96% vs benchmark -18.72% → ahead by 9.76 points
- BOT_B: -15.63% vs benchmark -18.72% → ahead by 3.09 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $340.68 | $344.68 | $345.57 | 39.1 | 3.97% | $359.49 | -0.41 | +0 |
| NVDA | $141.53 | $140.17 | $172.38 | 39.1 | 18.71% | $171.47 | 0.10 | +0 |
| AMD | $498.63 | $444.77 | $491.74 | 55.6 | 19.93% | $515.63 | 1.61 | +0 |
| MSFT | $461.25 | $461.36 | $500.42 | 45.3 | 9.21% | $508.64 | -0.00 | +2 |

## Actions this run

- BOT_C SELL MSFT @ 461.02 — price<SMA20

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
