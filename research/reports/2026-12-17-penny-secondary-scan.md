# Secondary penny watchlist scan — 2026-12-17

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | TYGO | Secondary 20 | Watch | 0.44 | +13.12 | +13.99 | 0.44 | 38.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | MDXG | Secondary 20 | Watch | 3.01 | +1.01 | +7.88 | 3.00 | 42.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | VFF | Secondary 20 | Watch | 2.34 | +4.46 | +4.93 | 2.28 | 47.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | SITC | Secondary 20 | Watch | 0.74 | +0.95 | +3.19 | 0.69 | 67.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | VRRM | Secondary 20 | Watch | 1.43 | +8.33 | +2.88 | 1.49 | 30.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | GDRX | Secondary 20 | Watch | 1.99 | +1.01 | +2.05 | 2.30 | 30.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | CYH | Secondary 20 | Watch | 1.31 | -1.13 | +1.94 | 1.48 | 27.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | ALTO | Secondary 20 | Watch | 2.96 | +2.95 | +0.85 | 3.05 | 48.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | AISP | Secondary 20 | Watch | 1.77 | +3.80 | +0.28 | 1.68 | 62.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | TBLA | Secondary 20 | Watch | 1.91 | +2.42 | +0.26 | 1.95 | 43.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | UWMC | Secondary 20 | Watch | 1.03 | +3.69 | -0.34 | 1.11 | 38.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | SPRO | Secondary 20 | Watch | 0.94 | +1.12 | -0.70 | 0.91 | 58.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | ABUS | Secondary 20 | Watch | 4.13 | +0.00 | -0.72 | 4.18 | 41.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | AREC | Secondary 20 | Watch | 1.31 | +6.91 | -2.59 | 1.22 | 61.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | HLLY | Secondary 20 | Watch | 2.29 | +0.66 | -2.77 | 2.42 | 27.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | ARKO | Secondary 20 | Watch | 3.08 | -4.78 | -3.59 | 3.33 | 41.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | NAGE | Secondary 20 | Watch | 1.86 | +4.78 | -3.87 | 1.95 | 42.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | GORO | Secondary 20 | Watch | 2.62 | -1.13 | -4.38 | 2.85 | 37.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | SABR | Secondary 20 | Watch | 1.64 | +0.61 | -4.94 | 1.76 | 41.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | AMPY | Secondary 20 | Watch | 3.27 | +1.08 | -5.07 | 3.43 | 37.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-17 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
