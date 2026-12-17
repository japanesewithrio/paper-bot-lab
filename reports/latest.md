# Paper Bot Lab — Latest Report

Updated: 2026-12-17T11:00:32.257033-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,803.68 (-21.96%)

- BOT_D: -1.70% vs benchmark -21.96% → ahead by 20.26 points
- BOT_A: -3.26% vs benchmark -21.96% → ahead by 18.71 points
- BOT_C: -8.89% vs benchmark -21.96% → ahead by 13.07 points
- BOT_B: -16.25% vs benchmark -21.96% → ahead by 5.71 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $326.79 | $345.33 | $345.51 | 17.2 | -3.46% | $359.49 | -1.90 | +0 |
| NVDA | $133.90 | $139.43 | $175.85 | 38.0 | 5.11% | $171.47 | -0.41 | -1 |
| AMD | $489.40 | $439.02 | $495.74 | 60.7 | 16.48% | $554.99 | 1.85 | -3 |
| MSFT | $439.03 | $464.81 | $503.28 | 31.1 | -0.16% | $526.49 | -1.02 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
