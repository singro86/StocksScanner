# Secondary penny watchlist scan — 2026-12-03

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.43 | -5.63 | +91.79 | 1.05 | 62.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | AISP | Secondary 20 | Watch | 2.00 | +3.91 | +40.49 | 1.64 | 64.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | SPRO | Secondary 20 | Watch | 1.02 | +0.99 | +20.85 | 0.92 | 51.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | VFF | Secondary 20 | Watch | 2.50 | +2.67 | +13.93 | 2.41 | 47.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | SABR | Secondary 20 | Watch | 1.93 | +0.19 | +13.74 | 1.78 | 51.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | NAGE | Secondary 20 | Watch | 2.13 | +2.90 | +11.52 | 2.03 | 49.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | ALTO | Secondary 20 | Watch | 3.29 | +3.13 | +8.58 | 3.40 | 36.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | HLLY | Secondary 20 | Watch | 2.49 | +0.81 | +3.75 | 2.44 | 57.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | SITC | Secondary 20 | Watch | 0.67 | +2.64 | +3.27 | 0.82 | 47.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | ABUS | Secondary 20 | Watch | 4.28 | +0.47 | +2.40 | 4.04 | 65.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | TBLA | Secondary 20 | Watch | 2.02 | -5.84 | +2.28 | 2.04 | 43.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | ARKO | Secondary 20 | Watch | 3.46 | +4.07 | +2.22 | 3.68 | 33.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | AMPY | Secondary 20 | Watch | 3.44 | +0.73 | -0.43 | 3.64 | 28.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | TYGO | Secondary 20 | Watch | 0.45 | -2.23 | -1.16 | 0.57 | 22.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | UWMC | Secondary 20 | Watch | 1.19 | -2.87 | -2.07 | 1.25 | 43.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | GDRX | Secondary 20 | Watch | 2.31 | -2.74 | -3.15 | 3.06 | 17.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | GORO | Secondary 20 | Watch | 2.79 | +3.05 | -3.37 | 3.09 | 34.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | MDXG | Secondary 20 | Watch | 2.98 | -4.02 | -5.24 | 3.19 | 28.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | CYH | Secondary 20 | Watch | 1.56 | -2.19 | -13.54 | 1.94 | 24.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | VRRM | Secondary 20 | Watch | 1.39 | -1.77 | -21.75 | 1.79 | 22.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-03 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
