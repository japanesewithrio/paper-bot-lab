# Paper Bot Lab — Latest Report

Updated: 2026-12-15T10:30:31.831451-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,332.55 (-26.67%)

- BOT_D: -1.70% vs benchmark -26.67% → ahead by 24.98 points
- BOT_A: -3.26% vs benchmark -26.67% → ahead by 23.42 points
- BOT_C: -8.89% vs benchmark -26.67% → ahead by 17.78 points
- BOT_B: -16.25% vs benchmark -26.67% → ahead by 10.42 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $329.00 | $347.96 | $345.89 | 25.1 | -6.63% | $359.49 | -2.55 | +0 |
| NVDA | $120.99 | $141.98 | $180.28 | 21.0 | -8.95% | $171.47 | -1.58 | -1 |
| AMD | $409.75 | $443.25 | $502.66 | 49.3 | -6.44% | $554.99 | -0.95 | -2 |
| MSFT | $429.87 | $472.92 | $507.42 | 24.8 | -6.11% | $526.49 | -1.76 | -1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
