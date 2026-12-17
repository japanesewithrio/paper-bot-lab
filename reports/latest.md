# Paper Bot Lab — Latest Report

Updated: 2026-12-17T10:30:31.733386-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,776.69 (-22.23%)

- BOT_D: -1.70% vs benchmark -22.23% → ahead by 20.53 points
- BOT_A: -3.26% vs benchmark -22.23% → ahead by 18.98 points
- BOT_C: -8.89% vs benchmark -22.23% → ahead by 13.34 points
- BOT_B: -16.25% vs benchmark -22.23% → ahead by 5.98 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $327.02 | $345.36 | $345.52 | 18.1 | -3.39% | $359.49 | -1.89 | +0 |
| NVDA | $133.01 | $139.36 | $175.83 | 36.8 | 4.41% | $171.47 | -0.47 | -1 |
| AMD | $487.25 | $438.89 | $495.69 | 60.4 | 15.96% | $554.99 | 1.79 | -3 |
| MSFT | $436.69 | $464.75 | $503.26 | 30.5 | -0.69% | $526.49 | -1.11 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
