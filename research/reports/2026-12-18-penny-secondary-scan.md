# Secondary penny watchlist scan — 2026-12-18

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | TYGO | Secondary 20 | Watch | 0.49 | +6.86 | +48.70 | 0.44 | 52.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | CYH | Secondary 20 | Watch | 1.41 | +2.93 | +11.91 | 1.47 | 31.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | VRRM | Secondary 20 | Watch | 1.56 | +6.46 | +8.68 | 1.49 | 51.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AISP | Secondary 20 | Watch | 1.89 | +7.18 | +7.79 | 1.70 | 61.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | AREC | Secondary 20 | Watch | 1.27 | -3.79 | +7.63 | 1.24 | 54.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | MDXG | Secondary 20 | Watch | 3.05 | -0.32 | +6.65 | 3.00 | 41.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | AMPY | Secondary 20 | Watch | 3.35 | +1.98 | +6.17 | 3.40 | 39.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | ALTO | Secondary 20 | Watch | 2.98 | +1.54 | +5.50 | 3.04 | 47.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | SITC | Secondary 20 | Watch | 0.74 | -1.35 | +2.69 | 0.70 | 61.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | VFF | Secondary 20 | Watch | 2.33 | -1.27 | +2.19 | 2.29 | 43.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | NAGE | Secondary 20 | Watch | 1.93 | +0.26 | +1.32 | 1.95 | 48.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | GDRX | Secondary 20 | Watch | 2.00 | +1.27 | +0.76 | 2.24 | 36.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | UWMC | Secondary 20 | Watch | 1.04 | +0.97 | +0.00 | 1.11 | 45.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | GORO | Secondary 20 | Watch | 2.81 | +5.04 | -0.53 | 2.85 | 45.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | SPRO | Secondary 20 | Watch | 0.92 | -2.14 | -0.67 | 0.91 | 55.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | HLLY | Secondary 20 | Watch | 2.35 | +3.30 | -1.05 | 2.42 | 32.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | ARKO | Secondary 20 | Watch | 3.35 | +4.53 | -1.62 | 3.35 | 52.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | ABUS | Secondary 20 | Watch | 4.04 | -0.61 | -2.29 | 4.18 | 39.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | TBLA | Secondary 20 | Watch | 1.85 | -3.89 | -3.89 | 1.95 | 34.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | SABR | Secondary 20 | Watch | 1.75 | +4.49 | -5.68 | 1.76 | 44.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-18 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
