# Secondary penny watchlist scan — 2026-12-07

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.43 | -15.88 | +25.44 | 1.11 | 64.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | SPRO | Secondary 20 | Watch | 0.98 | -2.87 | +13.15 | 0.92 | 53.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | AISP | Secondary 20 | Watch | 1.76 | -5.88 | +7.97 | 1.65 | 56.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | ARKO | Secondary 20 | Watch | 3.50 | -1.41 | +7.53 | 3.65 | 36.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | NAGE | Secondary 20 | Watch | 2.06 | -0.48 | +5.64 | 2.02 | 53.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | ALTO | Secondary 20 | Watch | 3.15 | -1.25 | +4.30 | 3.34 | 32.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | SITC | Secondary 20 | Watch | 0.69 | -2.16 | +2.73 | 0.68 | 47.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | ABUS | Secondary 20 | Watch | 4.31 | -1.15 | +2.62 | 4.11 | 65.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | VFF | Secondary 20 | Watch | 2.39 | -2.05 | -0.42 | 2.36 | 54.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | GORO | Secondary 20 | Watch | 2.93 | -4.87 | -1.01 | 3.07 | 41.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | UWMC | Secondary 20 | Watch | 1.07 | -6.14 | -1.83 | 1.20 | 41.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | SABR | Secondary 20 | Watch | 1.80 | -2.70 | -2.17 | 1.79 | 54.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | HLLY | Secondary 20 | Watch | 2.48 | -1.59 | -2.36 | 2.48 | 48.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | TBLA | Secondary 20 | Watch | 1.98 | +0.00 | -5.71 | 2.03 | 41.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | AMPY | Secondary 20 | Watch | 3.36 | +0.00 | -6.14 | 3.65 | 24.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | GDRX | Secondary 20 | Watch | 2.10 | -3.67 | -6.25 | 2.92 | 13.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | TYGO | Secondary 20 | Watch | 0.43 | -0.23 | -9.47 | 0.54 | 27.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | MDXG | Secondary 20 | Watch | 2.88 | -0.69 | -10.56 | 3.14 | 26.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | VRRM | Secondary 20 | Watch | 1.35 | -0.73 | -12.34 | 1.70 | 27.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | CYH | Secondary 20 | Watch | 1.25 | -13.19 | -33.51 | 1.85 | 19.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-07 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
