# Paper Bot Lab — Latest Report

Updated: 2026-12-23T13:30:31.820358-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,080.35 | -9.20% | $9,080.35 | $10,007.62 | $-919.65 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,019.25 (-19.81%)

- BOT_D: -1.70% vs benchmark -19.81% → ahead by 18.11 points
- BOT_A: -3.26% vs benchmark -19.81% → ahead by 16.55 points
- BOT_C: -9.20% vs benchmark -19.81% → ahead by 10.61 points
- BOT_B: -15.37% vs benchmark -19.81% → ahead by 4.44 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $342.14 | $343.83 | $345.65 | 45.8 | 4.10% | $359.49 | -0.18 | +0 |
| NVDA | $138.74 | $137.81 | $168.76 | 42.0 | 0.69% | $159.97 | 0.08 | -1 |
| AMD | $478.75 | $449.53 | $486.97 | 48.0 | -5.60% | $515.63 | 0.85 | +0 |
| MSFT | $458.49 | $457.66 | $497.03 | 46.9 | 4.33% | $500.20 | 0.04 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
