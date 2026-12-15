# Paper Bot Lab — Latest Report

Updated: 2026-12-15T11:00:32.132987-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,316.36 (-26.84%)

- BOT_D: -1.70% vs benchmark -26.84% → ahead by 25.14 points
- BOT_A: -3.26% vs benchmark -26.84% → ahead by 23.58 points
- BOT_C: -8.89% vs benchmark -26.84% → ahead by 17.94 points
- BOT_B: -16.25% vs benchmark -26.84% → ahead by 10.58 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $328.90 | $347.94 | $345.88 | 24.9 | -6.66% | $359.49 | -2.54 | +0 |
| NVDA | $120.91 | $141.96 | $180.27 | 20.9 | -9.02% | $171.47 | -1.58 | -1 |
| AMD | $408.31 | $443.17 | $502.63 | 49.0 | -6.77% | $554.99 | -0.99 | -2 |
| MSFT | $427.96 | $472.79 | $507.36 | 23.6 | -6.52% | $526.49 | -1.82 | -1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
