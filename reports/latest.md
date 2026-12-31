# Paper Bot Lab — Latest Report

Updated: 2026-12-31T13:00:32.011126-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,014.96 | -9.85% | $9,014.96 | $10,007.62 | $-985.04 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,833.33 (-21.67%)

- BOT_D: -1.70% vs benchmark -21.67% → ahead by 19.97 points
- BOT_A: -3.26% vs benchmark -21.67% → ahead by 18.41 points
- BOT_C: -9.85% vs benchmark -21.67% → ahead by 11.82 points
- BOT_B: -15.37% vs benchmark -21.67% → ahead by 6.30 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $335.70 | $340.80 | $345.60 | 43.7 | -2.93% | $354.63 | -0.68 | +1 |
| NVDA | $134.55 | $134.62 | $160.97 | 58.6 | -5.15% | $152.32 | -0.01 | +0 |
| AMD | $462.25 | $460.00 | $480.05 | 63.4 | -4.01% | $515.63 | 0.07 | +0 |
| MSFT | $452.11 | $452.13 | $489.87 | 58.0 | -3.14% | $477.78 | -0.00 | +0 |

## Actions this run

- BOT_C SELL MSFT @ 451.88 — price<SMA20

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
