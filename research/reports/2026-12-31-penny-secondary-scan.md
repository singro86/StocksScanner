# Secondary penny watchlist scan — 2026-12-31

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | TYGO | Secondary 20 | Watch | 0.41 | +2.91 | +6.62 | 0.42 | 53.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | GORO | Secondary 20 | Watch | 3.06 | +6.62 | +3.38 | 2.88 | 60.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | ALTO | Secondary 20 | Watch | 2.77 | +2.97 | +2.59 | 2.91 | 40.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AREC | Secondary 20 | Watch | 1.72 | -4.72 | +2.08 | 1.49 | 60.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | AMPY | Secondary 20 | Watch | 3.54 | +2.76 | +1.29 | 3.37 | 54.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | TBLA | Secondary 20 | Watch | 1.90 | +0.53 | +0.53 | 1.92 | 50.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | NAGE | Secondary 20 | Watch | 1.83 | -1.34 | -1.34 | 1.91 | 42.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | VFF | Secondary 20 | Watch | 2.07 | -3.27 | -1.90 | 2.24 | 40.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | MDXG | Secondary 20 | Watch | 3.43 | -1.15 | -2.00 | 3.06 | 67.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | ARKO | Secondary 20 | Watch | 3.31 | -2.65 | -2.93 | 3.35 | 53.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | VRRM | Secondary 20 | Watch | 1.55 | -5.18 | -3.42 | 1.49 | 62.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | GDRX | Secondary 20 | Watch | 2.03 | +0.49 | -4.25 | 2.04 | 56.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | UWMC | Secondary 20 | Watch | 0.93 | -7.62 | -4.80 | 1.04 | 38.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | SABR | Secondary 20 | Watch | 1.56 | -2.13 | -4.82 | 1.71 | 39.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | SPRO | Secondary 20 | Watch | 0.86 | +2.14 | -5.19 | 0.93 | 37.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | HLLY | Secondary 20 | Watch | 2.31 | +0.22 | -5.89 | 2.40 | 46.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | AISP | Secondary 20 | Watch | 1.73 | -4.42 | -8.47 | 1.80 | 47.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | CYH | Secondary 20 | Watch | 1.29 | -5.15 | -9.79 | 1.32 | 50.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | ABUS | Secondary 20 | Watch | 3.15 | +2.11 | -20.18 | 3.97 | 16.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | SITC | Secondary 20 | Watch | 0.42 | -2.33 | -46.09 | 0.70 | 19.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-31 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
