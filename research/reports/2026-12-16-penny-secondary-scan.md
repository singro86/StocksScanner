# Secondary penny watchlist scan — 2026-12-16

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | CYH | Secondary 20 | Watch | 1.33 | +9.02 | +20.91 | 1.51 | 30.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | SITC | Secondary 20 | Watch | 0.74 | +0.82 | +3.92 | 0.69 | 62.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | MDXG | Secondary 20 | Watch | 2.98 | +6.43 | +3.47 | 3.01 | 41.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | TYGO | Secondary 20 | Watch | 0.39 | +8.39 | -1.19 | 0.45 | 39.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | VFF | Secondary 20 | Watch | 2.24 | -0.44 | -1.75 | 2.27 | 54.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | AMPY | Secondary 20 | Watch | 3.24 | +0.00 | -2.12 | 3.46 | 40.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | ABUS | Secondary 20 | Watch | 4.13 | +1.72 | -2.13 | 4.18 | 46.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | GDRX | Secondary 20 | Watch | 1.97 | +7.65 | -2.48 | 2.37 | 30.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | ARKO | Secondary 20 | Watch | 3.24 | +5.54 | -4.42 | 3.37 | 45.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | TBLA | Secondary 20 | Watch | 1.86 | +5.08 | -4.62 | 1.96 | 42.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | VRRM | Secondary 20 | Watch | 1.32 | -3.65 | -5.04 | 1.51 | 16.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | UWMC | Secondary 20 | Watch | 0.99 | -7.48 | -5.71 | 1.12 | 32.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | ALTO | Secondary 20 | Watch | 2.88 | -0.69 | -7.10 | 3.06 | 41.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | AISP | Secondary 20 | Watch | 1.71 | +6.21 | -7.57 | 1.67 | 62.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | HLLY | Secondary 20 | Watch | 2.27 | -1.73 | -8.10 | 2.43 | 39.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | SPRO | Secondary 20 | Watch | 0.93 | -2.53 | -8.23 | 0.91 | 57.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | GORO | Secondary 20 | Watch | 2.65 | -3.29 | -8.94 | 2.88 | 43.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | SABR | Secondary 20 | Watch | 1.62 | -0.31 | -9.22 | 1.76 | 46.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | AREC | Secondary 20 | Watch | 1.23 | +4.68 | -10.87 | 1.20 | 63.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | NAGE | Secondary 20 | Watch | 1.78 | -3.78 | -12.74 | 1.95 | 40.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-16 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
