# Paper Bot Lab — Latest Report

Updated: 2026-12-23T10:00:31.637227-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,094.02 | -9.06% | $6,821.36 | $10,007.62 | $-904.85 | $-1.14 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,991.45 (-20.09%)

- BOT_D: -1.70% vs benchmark -20.09% → ahead by 18.39 points
- BOT_A: -3.26% vs benchmark -20.09% → ahead by 16.83 points
- BOT_C: -9.06% vs benchmark -20.09% → ahead by 11.03 points
- BOT_B: -15.37% vs benchmark -20.09% → ahead by 4.71 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $342.51 | $343.84 | $345.65 | 46.0 | 4.21% | $359.49 | -0.14 | +0 |
| NVDA | $136.01 | $137.68 | $168.70 | 39.8 | -1.28% | $159.97 | -0.15 | -2 |
| AMD | $477.81 | $449.42 | $486.93 | 47.6 | -5.78% | $515.63 | 0.82 | +0 |
| MSFT | $458.86 | $457.70 | $497.04 | 47.1 | 4.41% | $500.20 | 0.06 | +1 |

## Actions this run

- BOT_C BUY MSFT @ 459.09 — News + Momentum entry rule satisfied

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
