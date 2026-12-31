# Paper Bot Lab — Latest Report

Updated: 2026-12-31T10:00:32.617677-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,039.90 | -9.60% | $6,810.27 | $10,007.62 | $-919.65 | $-40.46 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,903.22 (-20.97%)

- BOT_D: -1.70% vs benchmark -20.97% → ahead by 19.27 points
- BOT_A: -3.26% vs benchmark -20.97% → ahead by 17.71 points
- BOT_C: -9.60% vs benchmark -20.97% → ahead by 11.37 points
- BOT_B: -15.37% vs benchmark -20.97% → ahead by 5.60 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $337.86 | $340.95 | $345.66 | 46.8 | -2.30% | $354.63 | -0.42 | +1 |
| NVDA | $136.32 | $134.72 | $161.01 | 60.9 | -3.89% | $152.32 | 0.20 | +0 |
| AMD | $465.38 | $460.27 | $480.15 | 65.1 | -3.36% | $515.63 | 0.15 | +0 |
| MSFT | $457.00 | $452.43 | $489.99 | 62.8 | -2.10% | $477.78 | 0.30 | +0 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
