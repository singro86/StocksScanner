# Secondary penny watchlist scan — 2026-12-06

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.70 | +8.28 | +81.24 | 1.10 | 69.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | AISP | Secondary 20 | Watch | 1.87 | -3.61 | +24.67 | 1.65 | 62.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | SPRO | Secondary 20 | Watch | 1.01 | +2.02 | +19.81 | 0.92 | 50.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | SITC | Secondary 20 | Watch | 0.70 | +9.94 | +12.12 | 0.68 | 54.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | ALTO | Secondary 20 | Watch | 3.19 | -1.54 | +6.33 | 3.37 | 33.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | NAGE | Secondary 20 | Watch | 2.07 | +0.48 | +4.54 | 2.02 | 50.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | ARKO | Secondary 20 | Watch | 3.55 | +1.43 | +4.11 | 3.67 | 38.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | SABR | Secondary 20 | Watch | 1.85 | -5.61 | +3.93 | 1.79 | 49.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | VFF | Secondary 20 | Watch | 2.44 | +0.41 | +2.95 | 2.39 | 51.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | ABUS | Secondary 20 | Watch | 4.36 | +0.69 | +2.59 | 4.08 | 65.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | GORO | Secondary 20 | Watch | 3.08 | +10.00 | +1.32 | 3.09 | 46.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | HLLY | Secondary 20 | Watch | 2.52 | +1.61 | +0.00 | 2.46 | 52.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | TBLA | Secondary 20 | Watch | 1.98 | -1.00 | -1.49 | 2.03 | 34.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | UWMC | Secondary 20 | Watch | 1.14 | -5.00 | -3.39 | 1.23 | 41.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | AMPY | Secondary 20 | Watch | 3.36 | +0.00 | -4.82 | 3.64 | 23.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | MDXG | Secondary 20 | Watch | 2.90 | -0.69 | -8.23 | 3.16 | 26.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | GDRX | Secondary 20 | Watch | 2.18 | -3.54 | -9.17 | 2.99 | 13.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | TYGO | Secondary 20 | Watch | 0.43 | -8.10 | -15.98 | 0.56 | 24.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | VRRM | Secondary 20 | Watch | 1.36 | -2.16 | -20.93 | 1.74 | 24.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | CYH | Secondary 20 | Watch | 1.44 | -6.49 | -22.58 | 1.89 | 20.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-06 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
