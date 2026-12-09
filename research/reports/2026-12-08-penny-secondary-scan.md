# Secondary penny watchlist scan — 2026-12-08

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | SPRO | Secondary 20 | Watch | 0.94 | -4.02 | +9.49 | 0.91 | 53.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | AREC | Secondary 20 | Watch | 1.45 | +1.40 | +6.62 | 1.13 | 66.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | AISP | Secondary 20 | Watch | 1.81 | +2.84 | +5.85 | 1.65 | 56.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | SITC | Secondary 20 | Watch | 0.69 | -2.16 | +2.73 | 0.68 | 47.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | ABUS | Secondary 20 | Watch | 4.23 | -1.86 | +1.93 | 4.14 | 59.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | ARKO | Secondary 20 | Watch | 3.42 | -2.29 | +0.59 | 3.61 | 36.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | GORO | Secondary 20 | Watch | 2.84 | -3.07 | +0.35 | 3.05 | 40.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | NAGE | Secondary 20 | Watch | 1.96 | -4.85 | +0.00 | 2.01 | 45.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | VFF | Secondary 20 | Watch | 2.33 | -2.51 | -1.69 | 2.34 | 52.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | ALTO | Secondary 20 | Watch | 3.06 | -2.86 | -2.24 | 3.31 | 31.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | HLLY | Secondary 20 | Watch | 2.45 | -1.21 | -3.54 | 2.47 | 49.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | SABR | Secondary 20 | Watch | 1.75 | -2.78 | -4.89 | 1.79 | 53.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | TBLA | Secondary 20 | Watch | 2.01 | +1.51 | -6.08 | 2.03 | 47.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | VRRM | Secondary 20 | Watch | 1.41 | +4.44 | -7.24 | 1.66 | 34.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | MDXG | Secondary 20 | Watch | 2.89 | +0.35 | -7.67 | 3.12 | 27.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | AMPY | Secondary 20 | Watch | 3.31 | -1.49 | -9.31 | 3.65 | 25.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | GDRX | Secondary 20 | Watch | 2.04 | -2.86 | -10.92 | 2.84 | 13.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | TYGO | Secondary 20 | Watch | 0.41 | -4.19 | -14.17 | 0.53 | 23.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | UWMC | Secondary 20 | Watch | 1.06 | -0.94 | -14.52 | 1.18 | 42.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | CYH | Secondary 20 | Watch | 1.09 | -12.80 | -36.63 | 1.79 | 18.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-08 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
