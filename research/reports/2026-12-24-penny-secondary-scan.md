# Secondary penny watchlist scan — 2026-12-24

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.79 | +6.55 | +35.61 | 1.37 | 52.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | GORO | Secondary 20 | Watch | 3.14 | +6.08 | +17.16 | 2.86 | 52.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | VRRM | Secondary 20 | Watch | 1.66 | +3.11 | +12.93 | 1.48 | 74.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | MDXG | Secondary 20 | Watch | 3.37 | -3.71 | +10.13 | 3.01 | 63.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | GDRX | Secondary 20 | Watch | 2.15 | +1.42 | +9.14 | 2.10 | 48.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | AISP | Secondary 20 | Watch | 1.91 | +1.06 | +8.52 | 1.78 | 52.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | HLLY | Secondary 20 | Watch | 2.45 | -0.41 | +7.93 | 2.43 | 43.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | AMPY | Secondary 20 | Watch | 3.44 | -1.43 | +4.56 | 3.39 | 54.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | ARKO | Secondary 20 | Watch | 3.34 | -2.05 | +4.38 | 3.34 | 43.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | SITC | Secondary 20 | Watch | 0.77 | -0.39 | +2.20 | 0.72 | 72.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | TBLA | Secondary 20 | Watch | 1.97 | +4.23 | +2.07 | 1.96 | 49.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | CYH | Secondary 20 | Watch | 1.37 | -4.20 | +0.00 | 1.41 | 46.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | NAGE | Secondary 20 | Watch | 1.89 | +1.61 | -1.56 | 1.94 | 40.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | SABR | Secondary 20 | Watch | 1.63 | -0.61 | -2.40 | 1.76 | 37.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | UWMC | Secondary 20 | Watch | 1.00 | +2.04 | -2.91 | 1.08 | 33.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | ABUS | Secondary 20 | Watch | 3.95 | +0.25 | -2.95 | 4.16 | 24.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | SPRO | Secondary 20 | Watch | 0.89 | -1.94 | -5.79 | 0.94 | 36.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | ALTO | Secondary 20 | Watch | 2.71 | +0.37 | -7.51 | 2.97 | 25.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | VFF | Secondary 20 | Watch | 2.18 | +3.32 | -7.63 | 2.29 | 34.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | TYGO | Secondary 20 | Watch | 0.42 | +8.76 | -8.66 | 0.43 | 48.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-24 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
