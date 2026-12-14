# Paper Bot Lab — Latest Report

Updated: 2026-12-14T10:00:32.247627-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,610.16 (-23.90%)

- BOT_D: -1.70% vs benchmark -23.90% → ahead by 22.20 points
- BOT_A: -3.26% vs benchmark -23.90% → ahead by 20.64 points
- BOT_C: -8.89% vs benchmark -23.90% → ahead by 15.01 points
- BOT_B: -16.25% vs benchmark -23.90% → ahead by 7.64 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $339.18 | $349.48 | $346.10 | 39.2 | -4.21% | $359.49 | -1.95 | +2 |
| NVDA | $127.56 | $143.92 | $182.71 | 19.9 | -1.71% | $171.47 | -1.32 | -2 |
| AMD | $432.66 | $449.16 | $507.58 | 46.4 | 3.24% | $554.99 | -0.46 | -1 |
| MSFT | $439.23 | $477.89 | $509.54 | 27.9 | -7.91% | $527.55 | -1.67 | +0 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
