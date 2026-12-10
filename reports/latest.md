# Paper Bot Lab — Latest Report

Updated: 2026-12-10T10:30:32.495926-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,731.62 (-22.68%)

- BOT_D: -1.70% vs benchmark -22.68% → ahead by 20.99 points
- BOT_A: -3.26% vs benchmark -22.68% → ahead by 19.43 points
- BOT_C: -8.89% vs benchmark -22.68% → ahead by 13.79 points
- BOT_B: -16.25% vs benchmark -22.68% → ahead by 6.43 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $347.96 | $351.51 | $345.97 | 49.2 | 0.65% | $360.81 | -0.97 | +0 |
| NVDA | $129.00 | $147.78 | $186.98 | 42.5 | -6.97% | $171.47 | -1.54 | -2 |
| AMD | $423.05 | $463.34 | $515.85 | 40.4 | -6.13% | $593.93 | -0.85 | -1 |
| MSFT | $455.79 | $486.98 | $512.83 | 32.9 | 1.24% | $529.51 | -1.43 | -2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
