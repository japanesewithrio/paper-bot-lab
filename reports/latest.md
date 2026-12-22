# Paper Bot Lab — Latest Report

Updated: 2026-12-22T10:30:32.263055-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,114.20 | -8.86% | $6,827.92 | $10,007.62 | $-896.10 | $10.30 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,459.56 | -15.40% | $6,280.99 | $8,459.56 | $-1,625.35 | $84.91 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,994.85 (-20.05%)

- BOT_D: -1.70% vs benchmark -20.05% → ahead by 18.35 points
- BOT_A: -3.26% vs benchmark -20.05% → ahead by 16.79 points
- BOT_C: -8.86% vs benchmark -20.05% → ahead by 11.19 points
- BOT_B: -15.40% vs benchmark -20.05% → ahead by 4.65 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $344.30 | $344.56 | $345.68 | 44.3 | 5.44% | $359.49 | -0.03 | +0 |
| NVDA | $135.93 | $138.71 | $170.57 | 38.8 | 10.46% | $159.97 | -0.24 | -2 |
| AMD | $470.89 | $446.00 | $489.41 | 52.0 | 3.74% | $515.63 | 0.72 | -1 |
| MSFT | $462.64 | $459.69 | $498.79 | 45.0 | 9.72% | $501.75 | 0.13 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
