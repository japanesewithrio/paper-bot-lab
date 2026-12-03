# Paper Bot Lab — Latest Report

Updated: 2026-12-03T12:00:31.896427-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,308.86 | -6.91% | $6,926.36 | $10,007.62 | $-764.86 | $73.72 | AMD |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,281.92 (-17.18%)

- BOT_D: -1.58% vs benchmark -17.18% → ahead by 15.60 points
- BOT_A: -3.26% vs benchmark -17.18% → ahead by 13.92 points
- BOT_C: -6.91% vs benchmark -17.18% → ahead by 10.27 points
- BOT_B: -16.25% vs benchmark -17.18% → ahead by 0.93 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $344.77 | $351.01 | $344.50 | 38.9 | -3.85% | $360.81 | -1.42 | +0 |
| NVDA | $151.20 | $159.26 | $196.46 | 43.1 | 0.40% | $196.17 | -0.59 | -2 |
| AMD | $491.63 | $476.69 | $534.37 | 37.7 | 16.01% | $593.93 | 0.29 | +3 |
| MSFT | $471.62 | $505.39 | $517.78 | 20.1 | -4.27% | $557.61 | -1.54 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
