# Secondary penny watchlist scan — 2026-12-23

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.80 | +38.46 | +53.19 | 1.30 | 58.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | MDXG | Secondary 20 | Watch | 3.62 | +18.08 | +29.46 | 3.02 | 65.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | VRRM | Secondary 20 | Watch | 1.63 | +1.88 | +18.98 | 1.49 | 67.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AISP | Secondary 20 | Watch | 1.91 | +1.33 | +18.32 | 1.74 | 49.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | GDRX | Secondary 20 | Watch | 2.15 | +3.11 | +17.76 | 2.16 | 38.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | CYH | Secondary 20 | Watch | 1.43 | +2.52 | +16.80 | 1.45 | 41.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | ARKO | Secondary 20 | Watch | 3.37 | +3.37 | +9.77 | 3.35 | 51.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | TBLA | Secondary 20 | Watch | 1.93 | -0.52 | +8.76 | 1.96 | 35.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | GORO | Secondary 20 | Watch | 2.98 | -0.50 | +8.58 | 2.85 | 58.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | AMPY | Secondary 20 | Watch | 3.50 | +0.43 | +7.87 | 3.39 | 54.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | TYGO | Secondary 20 | Watch | 0.39 | -15.91 | +7.15 | 0.43 | 40.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | HLLY | Secondary 20 | Watch | 2.46 | +0.61 | +6.28 | 2.42 | 48.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | SITC | Secondary 20 | Watch | 0.77 | +0.67 | +4.63 | 0.71 | 81.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | SABR | Secondary 20 | Watch | 1.67 | -1.48 | +2.15 | 1.76 | 34.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | NAGE | Secondary 20 | Watch | 1.86 | -4.12 | +0.54 | 1.95 | 38.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | ABUS | Secondary 20 | Watch | 3.97 | -2.46 | -2.22 | 4.17 | 31.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | SPRO | Secondary 20 | Watch | 0.91 | -1.38 | -4.38 | 0.93 | 39.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | ALTO | Secondary 20 | Watch | 2.76 | -3.16 | -4.83 | 3.01 | 28.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | VFF | Secondary 20 | Watch | 2.12 | -1.63 | -6.00 | 2.29 | 27.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | UWMC | Secondary 20 | Watch | 0.97 | -6.78 | -9.39 | 1.10 | 24.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-23 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
