# Paper Bot Lab — Latest Report

Updated: 2026-12-28T10:30:31.620215-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,080.35 | -9.20% | $9,080.35 | $10,007.62 | $-919.65 | $0.00 | — |
| 4 | BOT_B | ACTIVE | Dip / Mean Reversion | $8,462.93 | -15.37% | $8,462.93 | $8,462.93 | $-1,537.07 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,055.89 (-19.44%)

- BOT_D: -1.70% vs benchmark -19.44% → ahead by 17.74 points
- BOT_A: -3.26% vs benchmark -19.44% → ahead by 16.18 points
- BOT_C: -9.20% vs benchmark -19.44% → ahead by 10.24 points
- BOT_B: -15.37% vs benchmark -19.44% → ahead by 4.07 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $344.13 | $342.60 | $345.74 | 44.9 | 0.65% | $359.38 | 0.18 | +0 |
| NVDA | $140.06 | $137.01 | $165.66 | 57.6 | -0.99% | $159.97 | 0.29 | +0 |
| AMD | $473.25 | $456.27 | $483.59 | 59.1 | -6.27% | $515.63 | 0.50 | -1 |
| MSFT | $464.69 | $455.19 | $494.23 | 52.6 | 1.25% | $495.82 | 0.53 | +0 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
