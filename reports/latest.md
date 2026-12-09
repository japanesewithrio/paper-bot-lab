# Paper Bot Lab — Latest Report

Updated: 2026-12-09T15:00:31.754862-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,782.42 (-22.18%)

- BOT_D: -1.70% vs benchmark -22.18% → ahead by 20.48 points
- BOT_A: -3.26% vs benchmark -22.18% → ahead by 18.92 points
- BOT_C: -8.89% vs benchmark -22.18% → ahead by 13.28 points
- BOT_B: -16.25% vs benchmark -22.18% → ahead by 5.92 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $349.13 | $351.75 | $345.62 | 47.5 | 0.66% | $360.81 | -0.71 | +0 |
| NVDA | $131.39 | $149.99 | $188.95 | 41.8 | -12.69% | $177.51 | -1.46 | -1 |
| AMD | $428.81 | $469.51 | $519.49 | 36.5 | -12.59% | $593.93 | -0.81 | +0 |
| MSFT | $454.65 | $490.16 | $513.95 | 30.6 | -2.67% | $534.50 | -1.62 | +0 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
