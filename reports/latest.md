# Paper Bot Lab — Latest Report

Updated: 2026-12-18T12:30:32.579089-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,414.57 | -15.85% | $6,280.99 | $8,426.34 | $-1,625.35 | $39.93 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,084.79 (-19.15%)

- BOT_D: -1.70% vs benchmark -19.15% → ahead by 17.45 points
- BOT_A: -3.26% vs benchmark -19.15% → ahead by 15.89 points
- BOT_C: -8.89% vs benchmark -19.15% → ahead by 10.26 points
- BOT_B: -15.85% vs benchmark -19.15% → ahead by 3.30 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $337.19 | $344.89 | $345.51 | 36.6 | 1.38% | $359.49 | -0.80 | +2 |
| NVDA | $139.38 | $139.28 | $174.10 | 41.0 | 12.83% | $171.47 | 0.01 | -3 |
| AMD | $513.20 | $441.14 | $493.96 | 63.2 | 25.60% | $514.86 | 2.28 | -2 |
| MSFT | $450.48 | $462.45 | $501.85 | 37.9 | 5.20% | $508.64 | -0.50 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
