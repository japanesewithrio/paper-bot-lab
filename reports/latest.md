# Paper Bot Lab — Latest Report

Updated: 2026-12-18T10:30:32.230866-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,401.41 | -15.99% | $6,280.99 | $8,401.41 | $-1,625.35 | $26.76 | AAPL |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,969.15 (-20.31%)

- BOT_D: -1.70% vs benchmark -20.31% → ahead by 18.61 points
- BOT_A: -3.26% vs benchmark -20.31% → ahead by 17.05 points
- BOT_C: -8.89% vs benchmark -20.31% → ahead by 11.42 points
- BOT_B: -15.99% vs benchmark -20.31% → ahead by 4.32 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $335.11 | $344.71 | $345.44 | 32.1 | 0.76% | $359.49 | -0.98 | +2 |
| NVDA | $136.44 | $139.13 | $174.04 | 38.9 | 10.45% | $171.47 | -0.20 | -3 |
| AMD | $496.91 | $440.29 | $493.62 | 60.5 | 21.61% | $509.34 | 1.90 | -2 |
| MSFT | $449.17 | $462.39 | $501.83 | 37.4 | 4.89% | $508.64 | -0.55 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
