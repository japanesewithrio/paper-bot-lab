# Paper Bot Lab — Latest Report

Updated: 2026-12-08T11:30:32.284035-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,779.40 (-22.21%)

- BOT_D: -1.70% vs benchmark -22.21% → ahead by 20.51 points
- BOT_A: -3.26% vs benchmark -22.21% → ahead by 18.95 points
- BOT_C: -8.89% vs benchmark -22.21% → ahead by 13.31 points
- BOT_B: -16.25% vs benchmark -22.21% → ahead by 5.95 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $350.34 | $351.50 | $345.14 | 48.1 | -0.21% | $360.81 | -0.31 | +0 |
| NVDA | $129.36 | $151.82 | $190.85 | 39.1 | -14.80% | $177.51 | -1.78 | +0 |
| AMD | $415.73 | $473.52 | $522.95 | 38.6 | -9.15% | $593.93 | -1.14 | +1 |
| MSFT | $467.38 | $493.57 | $514.83 | 32.3 | -1.94% | $544.19 | -1.15 | -1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
