# Paper Bot Lab — Latest Report

Updated: 2026-12-23T09:31:00.570959-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,095.15 | -9.05% | $9,095.15 | $10,007.62 | $-904.85 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,905.29 (-20.95%)

- BOT_D: -1.70% vs benchmark -20.95% → ahead by 19.25 points
- BOT_A: -3.26% vs benchmark -20.95% → ahead by 17.69 points
- BOT_C: -9.05% vs benchmark -20.95% → ahead by 11.90 points
- BOT_B: -15.37% vs benchmark -20.95% → ahead by 5.58 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $345.00 | $343.73 | $345.61 | 44.1 | 4.97% | $359.49 | 0.13 | +0 |
| NVDA | $133.88 | $137.59 | $168.67 | 38.5 | -2.84% | $159.97 | -0.34 | -2 |
| AMD | $471.25 | $449.14 | $486.81 | 46.6 | -7.08% | $515.63 | 0.65 | +0 |
| MSFT | $446.84 | $457.50 | $496.96 | 45.7 | 1.68% | $500.20 | -0.51 | +1 |

## Actions this run

- BOT_B SELL AAPL @ 344.83 — mean reversion to SMA20

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
