# Paper Bot Lab — Latest Report

Updated: 2026-12-23T14:30:31.598985-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,080.35 | -9.20% | $9,080.35 | $10,007.62 | $-919.65 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,025.97 (-19.74%)

- BOT_D: -1.70% vs benchmark -19.74% → ahead by 18.04 points
- BOT_A: -3.26% vs benchmark -19.74% → ahead by 16.48 points
- BOT_C: -9.20% vs benchmark -19.74% → ahead by 10.54 points
- BOT_B: -15.37% vs benchmark -19.74% → ahead by 4.37 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $342.88 | $343.86 | $345.66 | 46.4 | 4.32% | $359.49 | -0.10 | +0 |
| NVDA | $138.70 | $137.82 | $168.76 | 42.1 | 0.67% | $159.97 | 0.08 | -1 |
| AMD | $478.37 | $449.51 | $486.96 | 47.9 | -5.67% | $515.63 | 0.84 | +0 |
| MSFT | $459.13 | $457.68 | $497.04 | 47.0 | 4.48% | $500.20 | 0.07 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
