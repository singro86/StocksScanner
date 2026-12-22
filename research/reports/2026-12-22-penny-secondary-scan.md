# Secondary penny watchlist scan — 2026-12-22

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.61 | +24.14 | +37.34 | 1.29 | 53.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | TYGO | Secondary 20 | Watch | 0.45 | -1.56 | +25.43 | 0.44 | 48.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | VRRM | Secondary 20 | Watch | 1.69 | +5.31 | +22.99 | 1.49 | 70.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AISP | Secondary 20 | Watch | 1.88 | +0.00 | +16.77 | 1.74 | 47.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | GDRX | Secondary 20 | Watch | 2.10 | +0.24 | +14.48 | 2.16 | 34.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | CYH | Secondary 20 | Watch | 1.39 | +0.00 | +13.93 | 1.45 | 39.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | TBLA | Secondary 20 | Watch | 1.95 | +0.52 | +9.89 | 1.96 | 36.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | GORO | Secondary 20 | Watch | 3.00 | +0.33 | +9.49 | 2.85 | 58.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | SABR | Secondary 20 | Watch | 1.76 | +4.14 | +7.97 | 1.76 | 40.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | ARKO | Secondary 20 | Watch | 3.29 | +1.07 | +7.33 | 3.34 | 49.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | AMPY | Secondary 20 | Watch | 3.48 | -0.14 | +7.25 | 3.39 | 53.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | MDXG | Secondary 20 | Watch | 2.95 | -3.91 | +5.36 | 2.99 | 43.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | HLLY | Secondary 20 | Watch | 2.42 | -0.61 | +4.98 | 2.42 | 46.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | SITC | Secondary 20 | Watch | 0.77 | +1.18 | +4.77 | 0.71 | 75.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | ABUS | Secondary 20 | Watch | 4.09 | +0.61 | +0.86 | 4.18 | 38.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | NAGE | Secondary 20 | Watch | 1.86 | -3.87 | +0.81 | 1.95 | 38.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | ALTO | Secondary 20 | Watch | 2.86 | +0.35 | -1.38 | 3.02 | 31.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | SPRO | Secondary 20 | Watch | 0.93 | +0.86 | -2.22 | 0.93 | 41.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | UWMC | Secondary 20 | Watch | 1.04 | +0.48 | -2.34 | 1.10 | 29.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | VFF | Secondary 20 | Watch | 2.04 | -5.35 | -9.56 | 2.29 | 24.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-22 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
