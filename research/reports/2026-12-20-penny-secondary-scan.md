# Secondary penny watchlist scan — 2026-12-20

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | TYGO | Secondary 20 | Watch | 0.49 | +5.84 | +47.29 | 0.44 | 52.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | VRRM | Secondary 20 | Watch | 1.60 | +8.84 | +11.11 | 1.49 | 54.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | AISP | Secondary 20 | Watch | 1.88 | +6.82 | +7.43 | 1.70 | 61.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | CYH | Secondary 20 | Watch | 1.35 | -1.46 | +7.14 | 1.47 | 28.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | AREC | Secondary 20 | Watch | 1.26 | -4.54 | +6.78 | 1.24 | 53.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | AMPY | Secondary 20 | Watch | 3.36 | +2.13 | +6.33 | 3.40 | 39.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | ALTO | Secondary 20 | Watch | 2.99 | +2.05 | +6.03 | 3.04 | 48.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | SITC | Secondary 20 | Watch | 0.75 | -0.71 | +3.36 | 0.70 | 62.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | GDRX | Secondary 20 | Watch | 2.03 | +3.05 | +2.52 | 2.25 | 38.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | MDXG | Secondary 20 | Watch | 2.92 | -4.58 | +2.10 | 2.99 | 36.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | UWMC | Secondary 20 | Watch | 1.05 | +1.94 | +0.96 | 1.11 | 46.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | ABUS | Secondary 20 | Watch | 4.13 | +1.47 | -0.24 | 4.18 | 45.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | ARKO | Secondary 20 | Watch | 3.37 | +5.31 | -0.88 | 3.35 | 53.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | TBLA | Secondary 20 | Watch | 1.90 | -1.55 | -1.55 | 1.96 | 36.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | HLLY | Secondary 20 | Watch | 2.33 | +2.64 | -1.69 | 2.42 | 30.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | NAGE | Secondary 20 | Watch | 1.84 | -4.17 | -3.16 | 1.95 | 43.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | GORO | Secondary 20 | Watch | 2.72 | +1.49 | -3.89 | 2.84 | 42.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | VFF | Secondary 20 | Watch | 2.19 | -7.20 | -3.95 | 2.29 | 35.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | SPRO | Secondary 20 | Watch | 0.89 | -5.51 | -4.09 | 0.91 | 52.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | SABR | Secondary 20 | Watch | 1.73 | +3.59 | -6.49 | 1.76 | 43.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-20 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
