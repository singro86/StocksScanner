# Secondary penny watchlist scan — 2026-12-10

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | SITC | Secondary 20 | Watch | 0.72 | +1.11 | +13.06 | 0.68 | 53.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | AMPY | Secondary 20 | Watch | 3.45 | +4.23 | +2.68 | 3.62 | 27.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | VRRM | Secondary 20 | Watch | 1.39 | +0.00 | +0.00 | 1.59 | 30.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | GORO | Secondary 20 | Watch | 2.74 | -5.84 | -2.14 | 2.99 | 46.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | ABUS | Secondary 20 | Watch | 4.16 | -1.42 | -3.93 | 4.17 | 55.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | MDXG | Secondary 20 | Watch | 2.79 | -3.12 | -4.45 | 3.07 | 26.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | SPRO | Secondary 20 | Watch | 0.94 | -6.54 | -4.65 | 0.91 | 59.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | TBLA | Secondary 20 | Watch | 1.90 | -2.56 | -5.00 | 2.01 | 54.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | HLLY | Secondary 20 | Watch | 2.35 | -4.86 | -5.24 | 2.46 | 43.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | NAGE | Secondary 20 | Watch | 1.94 | -4.90 | -5.83 | 1.99 | 53.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | VFF | Secondary 20 | Watch | 2.23 | -2.19 | -8.23 | 2.30 | 59.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | ARKO | Secondary 20 | Watch | 3.20 | -5.61 | -8.57 | 3.51 | 49.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | AISP | Secondary 20 | Watch | 1.77 | -4.32 | -8.76 | 1.66 | 60.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | ALTO | Secondary 20 | Watch | 2.94 | -5.16 | -9.26 | 3.22 | 44.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | SABR | Secondary 20 | Watch | 1.72 | -3.91 | -12.24 | 1.78 | 46.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | GDRX | Secondary 20 | Watch | 1.95 | -3.46 | -13.72 | 2.68 | 16.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | AREC | Secondary 20 | Watch | 1.35 | -2.17 | -14.01 | 1.16 | 62.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | UWMC | Secondary 20 | Watch | 1.03 | -1.91 | -14.17 | 1.15 | 45.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | CYH | Secondary 20 | Watch | 1.29 | +17.27 | -16.23 | 1.68 | 37.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | TYGO | Secondary 20 | Watch | 0.39 | -2.02 | -17.27 | 0.50 | 19.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-10 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
