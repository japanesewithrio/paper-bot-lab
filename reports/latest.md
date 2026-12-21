# Paper Bot Lab — Latest Report

Updated: 2026-12-21T09:31:00.934036-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,421.44 | -15.79% | $6,280.99 | $8,426.34 | $-1,625.35 | $46.79 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,175.88 (-18.24%)

- BOT_D: -1.70% vs benchmark -18.24% → ahead by 16.54 points
- BOT_A: -3.26% vs benchmark -18.24% → ahead by 14.98 points
- BOT_C: -8.89% vs benchmark -18.24% → ahead by 9.35 points
- BOT_B: -15.79% vs benchmark -18.24% → ahead by 2.46 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $338.27 | $344.62 | $345.54 | 37.6 | 3.24% | $359.49 | -0.65 | +0 |
| NVDA | $144.98 | $140.34 | $172.45 | 42.0 | 21.61% | $171.47 | 0.36 | +0 |
| AMD | $505.51 | $445.27 | $491.94 | 57.5 | 21.58% | $515.63 | 1.75 | +0 |
| MSFT | $461.89 | $461.40 | $500.44 | 45.6 | 9.36% | $508.64 | 0.02 | +3 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
