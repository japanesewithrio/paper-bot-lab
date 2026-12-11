# Paper Bot Lab — Latest Report

Updated: 2026-12-11T09:31:01.069197-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,537.61 (-24.62%)

- BOT_D: -1.70% vs benchmark -24.62% → ahead by 22.93 points
- BOT_A: -3.26% vs benchmark -24.62% → ahead by 21.37 points
- BOT_C: -8.89% vs benchmark -24.62% → ahead by 15.73 points
- BOT_B: -16.25% vs benchmark -24.62% → ahead by 8.37 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $341.58 | $350.49 | $346.05 | 48.1 | -2.24% | $360.81 | -1.93 | +0 |
| NVDA | $126.16 | $145.62 | $184.81 | 50.0 | -3.53% | $171.47 | -1.55 | +0 |
| AMD | $407.76 | $453.68 | $511.38 | 47.4 | -4.87% | $571.00 | -1.13 | -2 |
| MSFT | $443.61 | $482.08 | $511.08 | 32.0 | -3.31% | $527.55 | -1.63 | -2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
