# Paper Bot Lab — Latest Report

Updated: 2026-12-18T10:00:32.660135-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,373.60 | -16.26% | $6,280.99 | $8,374.65 | $-1,625.35 | $-1.05 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,882.60 (-21.17%)

- BOT_D: -1.70% vs benchmark -21.17% → ahead by 19.48 points
- BOT_A: -3.26% vs benchmark -21.17% → ahead by 17.92 points
- BOT_C: -8.89% vs benchmark -21.17% → ahead by 12.28 points
- BOT_B: -16.26% vs benchmark -21.17% → ahead by 4.91 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $330.71 | $344.49 | $345.35 | 25.6 | -0.56% | $359.49 | -1.37 | +2 |
| NVDA | $136.06 | $139.10 | $174.03 | 38.6 | 10.14% | $171.47 | -0.23 | -3 |
| AMD | $488.45 | $440.44 | $493.68 | 61.1 | 19.54% | $509.34 | 1.59 | -2 |
| MSFT | $445.53 | $462.21 | $501.76 | 35.8 | 4.04% | $508.64 | -0.69 | +2 |

## Actions this run

- BOT_B BUY AAPL @ 330.88 — Dip / Mean Reversion entry rule satisfied

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
