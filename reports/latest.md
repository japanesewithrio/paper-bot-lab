# Paper Bot Lab — Latest Report

Updated: 2026-12-02T12:00:32.349391-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,841.81 | -1.58% | $9,841.81 | $10,051.61 | $-158.19 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,235.14 | -7.65% | $9,235.14 | $10,007.62 | $-764.86 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $8,207.77 (-17.92%)

- BOT_D: -1.58% vs benchmark -17.92% → ahead by 16.34 points
- BOT_A: -3.26% vs benchmark -17.92% → ahead by 14.66 points
- BOT_C: -7.65% vs benchmark -17.92% → ahead by 10.27 points
- BOT_B: -16.25% vs benchmark -17.92% → ahead by 1.67 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $351.40 | $351.25 | $344.34 | 44.4 | -1.17% | $360.81 | 0.04 | +3 |
| NVDA | $151.57 | $161.71 | $197.95 | 40.4 | 1.51% | $206.79 | -0.62 | +1 |
| AMD | $458.31 | $476.62 | $536.87 | 37.8 | 12.95% | $593.93 | -0.36 | +3 |
| MSFT | $471.99 | $509.54 | $518.33 | 22.2 | -3.67% | $559.12 | -1.62 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
