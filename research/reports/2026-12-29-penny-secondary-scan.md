# Secondary penny watchlist scan — 2026-12-29

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.80 | -13.64 | +38.85 | 1.46 | 59.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | MDXG | Secondary 20 | Watch | 3.40 | +1.95 | +10.91 | 3.03 | 63.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | ARKO | Secondary 20 | Watch | 3.44 | +0.58 | +5.52 | 3.35 | 50.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | SITC | Secondary 20 | Watch | 0.79 | +2.60 | +3.95 | 0.73 | 74.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | VRRM | Secondary 20 | Watch | 1.65 | -2.08 | +2.81 | 1.48 | 69.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | TBLA | Secondary 20 | Watch | 1.95 | -1.51 | +0.78 | 1.95 | 45.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | HLLY | Secondary 20 | Watch | 2.46 | +0.61 | +0.61 | 2.42 | 50.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | VFF | Secondary 20 | Watch | 2.16 | +1.41 | +0.47 | 2.27 | 39.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | GORO | Secondary 20 | Watch | 3.00 | -5.22 | +0.17 | 2.87 | 55.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | AMPY | Secondary 20 | Watch | 3.46 | +1.62 | -0.72 | 3.38 | 57.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | CYH | Secondary 20 | Watch | 1.38 | +3.38 | -1.08 | 1.35 | 71.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | UWMC | Secondary 20 | Watch | 1.02 | +0.49 | -1.44 | 1.07 | 45.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | ALTO | Secondary 20 | Watch | 2.81 | +2.00 | -1.58 | 2.95 | 36.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | TYGO | Secondary 20 | Watch | 0.45 | +2.60 | -3.20 | 0.42 | 54.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | GDRX | Secondary 20 | Watch | 2.00 | -3.61 | -4.07 | 2.08 | 47.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | SABR | Secondary 20 | Watch | 1.61 | -0.31 | -4.44 | 1.74 | 41.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | SPRO | Secondary 20 | Watch | 0.88 | +0.11 | -5.10 | 0.94 | 41.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | NAGE | Secondary 20 | Watch | 1.84 | -1.07 | -5.16 | 1.93 | 42.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | AISP | Secondary 20 | Watch | 1.77 | -1.93 | -5.58 | 1.81 | 47.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | ABUS | Secondary 20 | Watch | 3.15 | -18.31 | -22.73 | 4.08 | 13.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-29 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
