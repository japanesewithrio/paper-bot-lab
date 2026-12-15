# Paper Bot Lab — Latest Report

Updated: 2026-12-15T10:00:31.762380-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,352.75 (-26.47%)

- BOT_D: -1.70% vs benchmark -26.47% → ahead by 24.77 points
- BOT_A: -3.26% vs benchmark -26.47% → ahead by 23.21 points
- BOT_C: -8.89% vs benchmark -26.47% → ahead by 17.58 points
- BOT_B: -16.25% vs benchmark -26.47% → ahead by 10.22 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $330.36 | $348.03 | $345.91 | 25.8 | -6.25% | $359.49 | -2.43 | +0 |
| NVDA | $122.34 | $142.05 | $180.31 | 21.6 | -7.94% | $171.47 | -1.50 | -1 |
| AMD | $407.45 | $443.10 | $502.60 | 48.7 | -6.96% | $554.99 | -1.01 | -2 |
| MSFT | $430.87 | $473.04 | $507.47 | 26.1 | -5.89% | $526.49 | -1.74 | -1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
