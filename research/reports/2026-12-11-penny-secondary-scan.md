# Secondary penny watchlist scan — 2026-12-11

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | VRRM | Secondary 20 | Watch | 1.44 | +3.60 | +5.88 | 1.57 | 38.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | SITC | Secondary 20 | Watch | 0.72 | +0.14 | +2.98 | 0.68 | 56.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | SABR | Secondary 20 | Watch | 1.85 | +7.56 | +0.00 | 1.78 | 61.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | MDXG | Secondary 20 | Watch | 2.86 | +2.51 | -1.38 | 3.05 | 36.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | TBLA | Secondary 20 | Watch | 1.93 | +1.58 | -2.52 | 2.00 | 55.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | ARKO | Secondary 20 | Watch | 3.40 | +6.25 | -4.22 | 3.48 | 55.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | ABUS | Secondary 20 | Watch | 4.14 | -0.48 | -5.05 | 4.18 | 57.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | AMPY | Secondary 20 | Watch | 3.16 | -8.41 | -5.95 | 3.58 | 27.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | HLLY | Secondary 20 | Watch | 2.37 | +0.85 | -5.95 | 2.46 | 55.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | AISP | Secondary 20 | Watch | 1.75 | -1.13 | -6.42 | 1.67 | 64.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | VFF | Secondary 20 | Watch | 2.28 | +2.24 | -6.56 | 2.28 | 68.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | SPRO | Secondary 20 | Watch | 0.93 | -1.59 | -8.02 | 0.91 | 67.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | GORO | Secondary 20 | Watch | 2.83 | +3.29 | -8.12 | 2.96 | 47.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | NAGE | Secondary 20 | Watch | 1.90 | -2.06 | -8.21 | 1.98 | 53.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | UWMC | Secondary 20 | Watch | 1.04 | +0.97 | -8.77 | 1.14 | 44.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | GDRX | Secondary 20 | Watch | 1.98 | +1.54 | -9.17 | 2.60 | 19.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | ALTO | Secondary 20 | Watch | 2.82 | -4.08 | -11.60 | 3.18 | 43.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | CYH | Secondary 20 | Watch | 1.26 | -2.33 | -12.50 | 1.64 | 35.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | TYGO | Secondary 20 | Watch | 0.33 | -14.43 | -22.97 | 0.48 | 18.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | AREC | Secondary 20 | Watch | 1.18 | -12.59 | -30.59 | 1.16 | 56.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-11 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
