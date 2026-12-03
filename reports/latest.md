# Paper Bot Lab — Latest Report

Updated: 2026-12-03T11:30:31.620954-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,302.59 | -6.97% | $6,926.36 | $10,007.62 | $-764.86 | $67.44 | AMD |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,258.86 (-17.41%)

- BOT_D: -1.58% vs benchmark -17.41% → ahead by 15.83 points
- BOT_A: -3.26% vs benchmark -17.41% → ahead by 14.15 points
- BOT_C: -6.97% vs benchmark -17.41% → ahead by 10.44 points
- BOT_B: -16.25% vs benchmark -17.41% → ahead by 1.16 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $345.87 | $351.04 | $344.51 | 39.4 | -3.54% | $360.81 | -1.19 | +0 |
| NVDA | $150.48 | $159.22 | $196.44 | 42.8 | -0.08% | $196.17 | -0.63 | -2 |
| AMD | $490.34 | $476.63 | $534.35 | 37.5 | 15.70% | $593.93 | 0.27 | +3 |
| MSFT | $467.69 | $505.32 | $517.75 | 19.8 | -5.07% | $557.61 | -1.71 | +1 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
