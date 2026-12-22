# Paper Bot Lab — Latest Report

Updated: 2026-12-22T14:30:32.547863-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,095.15 | -9.05% | $9,095.15 | $10,007.62 | $-904.85 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,437.19 | -15.63% | $6,280.99 | $8,459.56 | $-1,625.35 | $62.55 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,949.55 (-20.50%)

- BOT_D: -1.70% vs benchmark -20.50% → ahead by 18.81 points
- BOT_A: -3.26% vs benchmark -20.50% → ahead by 17.25 points
- BOT_C: -9.05% vs benchmark -20.50% → ahead by 11.46 points
- BOT_B: -15.63% vs benchmark -20.50% → ahead by 4.88 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $340.76 | $344.41 | $345.62 | 41.6 | 4.36% | $359.49 | -0.38 | +0 |
| NVDA | $135.38 | $138.68 | $170.56 | 38.4 | 10.01% | $159.97 | -0.28 | -2 |
| AMD | $473.63 | $446.15 | $489.46 | 52.5 | 4.34% | $515.63 | 0.79 | -1 |
| MSFT | $457.59 | $459.48 | $498.70 | 43.5 | 8.53% | $501.75 | -0.08 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
