# Paper Bot Lab — Latest Report

Updated: 2026-12-22T12:30:31.809470-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,095.15 | -9.05% | $9,095.15 | $10,007.62 | $-904.85 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,435.61 | -15.64% | $6,280.99 | $8,459.56 | $-1,625.35 | $60.96 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,898.68 (-21.01%)

- BOT_D: -1.70% vs benchmark -21.01% → ahead by 19.31 points
- BOT_A: -3.26% vs benchmark -21.01% → ahead by 17.76 points
- BOT_C: -9.05% vs benchmark -21.01% → ahead by 11.96 points
- BOT_B: -15.64% vs benchmark -21.01% → ahead by 5.37 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $340.51 | $344.38 | $345.61 | 41.2 | 4.28% | $359.49 | -0.40 | +0 |
| NVDA | $134.09 | $138.61 | $170.54 | 37.7 | 8.96% | $159.97 | -0.39 | -2 |
| AMD | $466.07 | $445.77 | $489.31 | 51.3 | 2.68% | $515.63 | 0.59 | -1 |
| MSFT | $456.27 | $459.41 | $498.68 | 43.1 | 8.21% | $501.75 | -0.14 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
