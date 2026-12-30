# Secondary penny watchlist scan — 2026-12-30

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | MDXG | Secondary 20 | Watch | 3.47 | +2.06 | +18.84 | 3.05 | 65.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | AREC | Secondary 20 | Watch | 1.80 | -0.55 | +15.38 | 1.48 | 61.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | ARKO | Secondary 20 | Watch | 3.40 | -1.45 | +5.92 | 3.35 | 50.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | VFF | Secondary 20 | Watch | 2.14 | -1.38 | +3.88 | 2.25 | 41.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | VRRM | Secondary 20 | Watch | 1.64 | +0.00 | +1.24 | 1.49 | 71.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | NAGE | Secondary 20 | Watch | 1.86 | +1.09 | +0.00 | 1.93 | 38.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | AMPY | Secondary 20 | Watch | 3.44 | -0.58 | -1.43 | 3.37 | 56.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | CYH | Secondary 20 | Watch | 1.36 | -1.45 | -2.16 | 1.34 | 69.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | TBLA | Secondary 20 | Watch | 1.89 | -3.08 | -2.58 | 1.94 | 45.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | GORO | Secondary 20 | Watch | 2.87 | -4.01 | -2.71 | 2.87 | 48.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | UWMC | Secondary 20 | Watch | 1.01 | -1.94 | -2.88 | 1.06 | 44.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | GDRX | Secondary 20 | Watch | 2.02 | +0.50 | -3.81 | 2.06 | 50.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | AISP | Secondary 20 | Watch | 1.81 | +1.69 | -4.23 | 1.81 | 47.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | ALTO | Secondary 20 | Watch | 2.69 | -4.27 | -5.61 | 2.93 | 29.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | HLLY | Secondary 20 | Watch | 2.31 | -5.71 | -5.71 | 2.41 | 37.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | SABR | Secondary 20 | Watch | 1.59 | -0.93 | -9.38 | 1.73 | 37.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | TYGO | Secondary 20 | Watch | 0.40 | -9.46 | -9.46 | 0.42 | 50.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | SPRO | Secondary 20 | Watch | 0.84 | -3.85 | -9.93 | 0.94 | 27.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | ABUS | Secondary 20 | Watch | 3.08 | -2.22 | -24.88 | 4.03 | 12.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | SITC | Secondary 20 | Watch | 0.43 | -45.64 | -43.15 | 0.72 | 21.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-30 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
