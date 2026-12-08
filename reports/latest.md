# Paper Bot Lab — Latest Report

Updated: 2026-12-08T14:30:32.154454-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,875.91 (-21.24%)

- BOT_D: -1.70% vs benchmark -21.24% → ahead by 19.54 points
- BOT_A: -3.26% vs benchmark -21.24% → ahead by 17.98 points
- BOT_C: -8.89% vs benchmark -21.24% → ahead by 12.35 points
- BOT_B: -16.25% vs benchmark -21.24% → ahead by 4.99 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $352.34 | $351.59 | $345.18 | 50.4 | 0.36% | $360.81 | 0.20 | +0 |
| NVDA | $131.55 | $151.93 | $190.89 | 39.9 | -13.36% | $177.51 | -1.63 | -1 |
| AMD | $421.11 | $473.71 | $523.03 | 39.0 | -7.98% | $593.93 | -1.04 | +1 |
| MSFT | $475.38 | $493.96 | $514.98 | 36.9 | -0.27% | $544.19 | -0.83 | -1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
