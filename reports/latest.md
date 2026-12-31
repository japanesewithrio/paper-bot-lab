# Paper Bot Lab — Latest Report

Updated: 2026-12-31T11:30:32.185643-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,033.99 | -9.66% | $6,810.27 | $10,007.62 | $-919.65 | $-46.36 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,854.94 (-21.45%)

- BOT_D: -1.70% vs benchmark -21.45% → ahead by 19.75 points
- BOT_A: -3.26% vs benchmark -21.45% → ahead by 18.19 points
- BOT_C: -9.66% vs benchmark -21.45% → ahead by 11.79 points
- BOT_B: -15.37% vs benchmark -21.45% → ahead by 6.08 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $336.00 | $340.82 | $345.61 | 44.1 | -2.84% | $354.63 | -0.64 | +1 |
| NVDA | $134.89 | $134.63 | $160.97 | 58.8 | -4.91% | $152.32 | 0.03 | +0 |
| AMD | $461.85 | $459.92 | $480.02 | 63.0 | -4.10% | $515.63 | 0.06 | +0 |
| MSFT | $455.78 | $452.20 | $489.90 | 59.0 | -2.36% | $477.78 | 0.24 | +0 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
