# Paper Bot Lab — Latest Report

Updated: 2026-12-17T15:00:32.227948-05:00

> Simulation only. No Alpaca brokerage orders are submitted.

## Leaderboard

| Rank | Bot | Status | Strategy | Equity | Return | Cash | Peak | Realized P/L | Unrealized P/L | Open positions |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | BOT_D | ACTIVE | Conservative Confirmation | $9,830.15 | -1.70% | $9,830.15 | $10,051.61 | $-169.85 | $0.00 | — |
| 2 | BOT_A | ACTIVE | Trend / Breakout | $9,674.23 | -3.26% | $9,674.23 | $10,000.00 | $-325.77 | $0.00 | — |
| 3 | BOT_C | ACTIVE | News + Momentum | $9,110.68 | -8.89% | $9,110.68 | $10,007.62 | $-889.32 | $0.00 | — |
| 4 | BOT_B | COOLDOWN | Dip / Mean Reversion | $8,374.65 | -16.25% | $8,374.65 | $10,009.55 | $-1,625.35 | $0.00 | — |

**Buy & hold benchmark** (equal split of $10,000 over AAPL, NVDA, AMD, MSFT since 2026-10-07): $7,923.29 (-20.77%)

- BOT_D: -1.70% vs benchmark -20.77% → ahead by 19.07 points
- BOT_A: -3.26% vs benchmark -20.77% → ahead by 17.51 points
- BOT_C: -8.89% vs benchmark -20.77% → ahead by 11.87 points
- BOT_B: -16.25% vs benchmark -20.77% → ahead by 4.51 points

## Portfolio risk rules

- Stop at 80% of the equity at the last (re)start, or after a 15% drawdown from the peak.
- A stopped bot sells everything and sits out 28 calendar days (COOLDOWN), then restarts from its current equity.
- Pause new entries for the rest of the trading day after a 5% daily equity loss.
- No profit ceiling: active bots may continue compounding.
- New position sizes are a percentage of current equity: A/B/C 25%, D 20%.

## Current signals

| Symbol | Price | SMA20 | SMA50 | RSI14 | 5D % | Prior 20D High | Z20 | News |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | $328.53 | $345.45 | $345.56 | 20.9 | -2.95% | $359.49 | -1.77 | +1 |
| NVDA | $138.21 | $139.63 | $175.94 | 41.5 | 8.49% | $171.47 | -0.11 | -2 |
| AMD | $503.28 | $439.71 | $496.01 | 62.4 | 19.78% | $554.99 | 2.21 | -3 |
| MSFT | $440.64 | $464.94 | $503.33 | 32.3 | 0.21% | $526.49 | -0.97 | +2 |

## Actions this run

- No virtual trades this run.

## Notes

- Prices use IEX market data when available.
- Entries include 5 bps simulated slippage; exits also include 5 bps.
- Completed daily bars are used for rolling indicators; current market price is used for live comparisons and P/L.
- Portfolio stops are virtual risk controls only; this program does not submit broker orders.
