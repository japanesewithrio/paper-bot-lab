# Paper Bot Lab — Latest Report

Updated: 2026-12-23T10:30:31.755898-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,088.82 | -9.11% | $6,821.36 | $10,007.62 | $-904.85 | $-6.34 | MSFT |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,968.66 (-20.31%)

- BOT_D: -1.70% vs benchmark -20.31% → ahead by 18.61 points
- BOT_A: -3.26% vs benchmark -20.31% → ahead by 17.06 points
- BOT_C: -9.11% vs benchmark -20.31% → ahead by 11.20 points
- BOT_B: -15.37% vs benchmark -20.31% → ahead by 4.94 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $342.66 | $343.77 | $345.62 | 44.6 | 4.25% | $359.49 | -0.12 | +0 |
| NVDA | $135.37 | $137.66 | $168.69 | 39.5 | -1.75% | $159.97 | -0.21 | -2 |
| AMD | $474.68 | $449.30 | $486.88 | 47.2 | -6.40% | $515.63 | 0.74 | +0 |
| MSFT | $457.81 | $457.48 | $496.96 | 45.7 | 4.18% | $500.20 | 0.02 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
