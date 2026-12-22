# Paper Bot Lab — Latest Report

Updated: 2026-12-22T14:00:32.215811-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,095.15 | -9.05% | $9,095.15 | $10,007.62 | $-904.85 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,444.63 | -15.55% | $6,280.99 | $8,459.56 | $-1,625.35 | $69.98 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,959.07 (-20.41%)

- BOT_D: -1.70% vs benchmark -20.41% → ahead by 18.71 points
- BOT_A: -3.26% vs benchmark -20.41% → ahead by 17.15 points
- BOT_C: -9.05% vs benchmark -20.41% → ahead by 11.36 points
- BOT_B: -15.55% vs benchmark -20.41% → ahead by 4.86 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $341.94 | $344.43 | $345.63 | 41.9 | 4.72% | $359.49 | -0.26 | +0 |
| NVDA | $135.50 | $138.68 | $170.56 | 38.5 | 10.11% | $159.97 | -0.27 | -2 |
| AMD | $472.93 | $446.14 | $489.46 | 52.5 | 4.19% | $515.63 | 0.77 | -1 |
| MSFT | $458.06 | $459.50 | $498.71 | 43.6 | 8.64% | $501.75 | -0.06 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
