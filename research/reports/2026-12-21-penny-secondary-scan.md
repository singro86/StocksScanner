# Secondary penny watchlist scan — 2026-12-21

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | TYGO | Secondary 20 | Watch | 0.46 | -5.97 | +26.67 | 0.44 | 47.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | AREC | Secondary 20 | Watch | 1.30 | +3.17 | +23.81 | 1.26 | 47.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | VRRM | Secondary 20 | Watch | 1.60 | +0.00 | +15.11 | 1.49 | 55.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AISP | Secondary 20 | Watch | 1.88 | +0.00 | +14.98 | 1.72 | 58.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | GORO | Secondary 20 | Watch | 2.99 | +9.93 | +12.83 | 2.85 | 54.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | CYH | Secondary 20 | Watch | 1.39 | +2.96 | +11.20 | 1.46 | 35.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | AMPY | Secondary 20 | Watch | 3.48 | +3.57 | +7.08 | 3.39 | 42.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | TBLA | Secondary 20 | Watch | 1.94 | +1.84 | +6.91 | 1.96 | 35.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | GDRX | Secondary 20 | Watch | 2.09 | +2.96 | +6.09 | 2.21 | 39.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | MDXG | Secondary 20 | Watch | 3.07 | +5.14 | +5.14 | 2.99 | 47.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | SITC | Secondary 20 | Watch | 0.76 | +1.99 | +4.11 | 0.70 | 58.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | HLLY | Secondary 20 | Watch | 2.44 | +4.72 | +2.09 | 2.42 | 42.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | NAGE | Secondary 20 | Watch | 1.94 | +5.43 | +1.57 | 1.96 | 48.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | ABUS | Secondary 20 | Watch | 4.07 | -1.45 | +0.74 | 4.18 | 45.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | ALTO | Secondary 20 | Watch | 2.85 | -4.68 | +0.35 | 3.03 | 35.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | SABR | Secondary 20 | Watch | 1.69 | -2.31 | +0.00 | 1.76 | 42.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | ARKO | Secondary 20 | Watch | 3.26 | -3.26 | -2.98 | 3.35 | 45.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | UWMC | Secondary 20 | Watch | 1.04 | -0.95 | -4.59 | 1.10 | 27.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | SPRO | Secondary 20 | Watch | 0.92 | +3.51 | -5.31 | 0.92 | 55.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | VFF | Secondary 20 | Watch | 2.15 | -1.83 | -6.11 | 2.29 | 34.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-21 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
