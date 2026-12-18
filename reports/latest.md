# Paper Bot Lab — Latest Report

Updated: 2026-12-18T09:31:01.964124-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $8,374.65 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,925.93 (-20.74%)

- BOT_D: -1.70% vs benchmark -20.74% → ahead by 19.04 points
- BOT_A: -3.26% vs benchmark -20.74% → ahead by 17.48 points
- BOT_C: -8.89% vs benchmark -20.74% → ahead by 11.85 points
- BOT_B: -16.25% vs benchmark -20.74% → ahead by 4.49 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $329.66 | $344.51 | $345.36 | 26.5 | -0.88% | $359.49 | -1.48 | +2 |
| NVDA | $136.28 | $139.13 | $174.04 | 38.9 | 10.32% | $171.47 | -0.21 | -3 |
| AMD | $502.38 | $440.56 | $493.73 | 61.5 | 22.95% | $509.34 | 2.04 | -2 |
| MSFT | $444.45 | $462.20 | $501.75 | 35.7 | 3.79% | $508.64 | -0.73 | +2 |

## Actions this run

- BOT_B RESUMED after cooldown at $8,374.65

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
