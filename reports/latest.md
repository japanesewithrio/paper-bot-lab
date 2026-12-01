# Paper Bot Lab — Latest Report

Updated: 2026-12-01T10:00:32.274037-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,235.14 | -7.65% | $9,235.14 | $10,007.62 | $-764.86 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,288.30 (-17.12%)

- BOT_D: -1.58% vs benchmark -17.12% → ahead by 15.54 points
- BOT_A: -3.26% vs benchmark -17.12% → ahead by 13.86 points
- BOT_C: -7.65% vs benchmark -17.12% → ahead by 9.47 points
- BOT_B: -16.25% vs benchmark -17.12% → ahead by 0.86 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $350.15 | $350.23 | $344.09 | 52.1 | -1.15% | $360.81 | -0.01 | +2 |
| NVDA | $159.28 | $164.61 | $199.55 | 46.2 | 2.44% | $209.09 | -0.28 | +2 |
| AMD | $449.03 | $477.29 | $539.93 | 42.1 | 8.70% | $593.93 | -0.55 | +0 |
| MSFT | $481.42 | $512.32 | $518.98 | 21.6 | -2.97% | $559.12 | -1.47 | +3 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
