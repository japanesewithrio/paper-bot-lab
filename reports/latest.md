# Paper Bot Lab — Latest Report

Updated: 2026-12-21T14:30:31.946711-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,103.90 | -8.96% | $9,103.90 | $10,007.62 | $-896.10 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,437.67 | -15.62% | $6,280.99 | $8,439.19 | $-1,625.35 | $63.02 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,117.51 (-18.82%)

- BOT_D: -1.70% vs benchmark -18.82% → ahead by 17.13 points
- BOT_A: -3.26% vs benchmark -18.82% → ahead by 15.57 points
- BOT_C: -8.96% vs benchmark -18.82% → ahead by 9.86 points
- BOT_B: -15.62% vs benchmark -18.82% → ahead by 3.20 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $340.84 | $344.76 | $345.60 | 40.7 | 4.02% | $359.49 | -0.40 | +0 |
| NVDA | $140.46 | $140.13 | $172.37 | 38.6 | 17.82% | $171.47 | 0.03 | +0 |
| AMD | $500.93 | $444.86 | $491.77 | 55.9 | 20.48% | $515.63 | 1.66 | +0 |
| MSFT | $459.32 | $461.27 | $500.38 | 44.6 | 8.76% | $508.64 | -0.08 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
