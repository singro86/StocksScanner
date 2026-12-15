# Secondary penny watchlist scan — 2026-12-15

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | SITC | Secondary 20 | Watch | 0.73 | +1.25 | +6.57 | 0.69 | 50.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | VRRM | Secondary 20 | Watch | 1.39 | -3.47 | +2.96 | 1.54 | 30.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | UWMC | Secondary 20 | Watch | 1.09 | +4.81 | +1.87 | 1.13 | 47.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | MDXG | Secondary 20 | Watch | 2.92 | +2.10 | +1.39 | 3.04 | 38.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | CYH | Secondary 20 | Watch | 1.25 | -0.79 | +0.00 | 1.59 | 34.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | SPRO | Secondary 20 | Watch | 0.97 | +4.84 | -0.71 | 0.90 | 67.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | AMPY | Secondary 20 | Watch | 3.25 | +2.85 | -3.27 | 3.54 | 39.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | HLLY | Secondary 20 | Watch | 2.39 | +0.84 | -3.63 | 2.45 | 43.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | ARKO | Secondary 20 | Watch | 3.36 | -1.18 | -4.00 | 3.45 | 47.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | VFF | Secondary 20 | Watch | 2.29 | +0.44 | -4.18 | 2.28 | 64.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | SABR | Secondary 20 | Watch | 1.69 | -8.65 | -6.11 | 1.77 | 47.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | GDRX | Secondary 20 | Watch | 1.97 | -0.51 | -6.19 | 2.52 | 12.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | ABUS | Secondary 20 | Watch | 4.04 | -2.42 | -6.26 | 4.18 | 41.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | AISP | Secondary 20 | Watch | 1.64 | -6.57 | -7.10 | 1.67 | 55.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | NAGE | Secondary 20 | Watch | 1.91 | +0.53 | -7.28 | 1.97 | 50.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | TBLA | Secondary 20 | Watch | 1.81 | -6.22 | -8.59 | 1.98 | 43.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | GORO | Secondary 20 | Watch | 2.65 | -6.36 | -9.56 | 2.94 | 42.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | ALTO | Secondary 20 | Watch | 2.84 | +0.71 | -9.84 | 3.14 | 30.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | TYGO | Secondary 20 | Watch | 0.36 | +9.34 | -15.58 | 0.47 | 30.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | AREC | Secondary 20 | Watch | 1.05 | -11.02 | -26.57 | 1.16 | 50.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-15 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
