# Paper Bot Lab — Latest Report

Updated: 2026-12-01T09:31:01.445481-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,235.14 | -7.65% | $9,235.14 | $10,007.62 | $-764.86 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,127.23 (-18.73%)

- BOT_D: -1.58% vs benchmark -18.73% → ahead by 17.15 points
- BOT_A: -3.26% vs benchmark -18.73% → ahead by 15.47 points
- BOT_C: -7.65% vs benchmark -18.73% → ahead by 11.08 points
- BOT_B: -16.25% vs benchmark -18.73% → ahead by 2.47 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $348.74 | $350.13 | $344.06 | 50.0 | -1.55% | $360.81 | -0.23 | +2 |
| NVDA | $157.25 | $164.49 | $199.51 | 45.2 | 1.14% | $209.09 | -0.39 | +2 |
| AMD | $428.18 | $476.56 | $539.64 | 40.0 | 3.65% | $593.93 | -0.93 | +0 |
| MSFT | $471.16 | $512.34 | $518.99 | 21.7 | -5.04% | $559.12 | -1.96 | +3 |

## Actions this run

- BOT_D SELL AAPL @ 348.57 — price<SMA20

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
