# Paper Bot Lab — Latest Report

Updated: 2026-12-30T10:00:32.306372-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,079.22 | -9.21% | $6,810.27 | $10,007.62 | $-919.65 | $-1.13 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,076.15 (-19.24%)

- BOT_D: -1.70% vs benchmark -19.24% → ahead by 17.54 points
- BOT_A: -3.26% vs benchmark -19.24% → ahead by 15.98 points
- BOT_C: -9.21% vs benchmark -19.24% → ahead by 10.03 points
- BOT_B: -15.37% vs benchmark -19.24% → ahead by 3.87 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $342.05 | $341.69 | $345.72 | 39.6 | -0.06% | $354.63 | 0.05 | +1 |
| NVDA | $138.83 | $135.59 | $162.65 | 55.2 | -1.35% | $153.41 | 0.37 | +0 |
| AMD | $485.36 | $460.35 | $481.72 | 60.3 | -0.43% | $515.63 | 0.73 | -1 |
| MSFT | $465.05 | $453.41 | $491.49 | 54.0 | 1.08% | $478.20 | 0.73 | +1 |

## Actions this run

- BOT_C BUY MSFT @ 465.29 — News + Momentum entry rule satisfied

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
