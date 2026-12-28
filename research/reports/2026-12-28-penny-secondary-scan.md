# Secondary penny watchlist scan — 2026-12-28

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 2.09 | +16.76 | +65.87 | 1.43 | 70.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | GORO | Secondary 20 | Watch | 3.16 | +0.64 | +16.18 | 2.86 | 58.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | MDXG | Secondary 20 | Watch | 3.34 | -0.89 | +14.38 | 3.02 | 62.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | VRRM | Secondary 20 | Watch | 1.68 | +1.21 | +5.00 | 1.48 | 76.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | HLLY | Secondary 20 | Watch | 2.44 | -0.41 | +4.72 | 2.42 | 46.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | TBLA | Secondary 20 | Watch | 1.98 | +0.51 | +4.21 | 1.96 | 50.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | SITC | Secondary 20 | Watch | 0.77 | -1.09 | +3.33 | 0.72 | 78.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | GDRX | Secondary 20 | Watch | 2.08 | -3.26 | +2.46 | 2.09 | 48.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | ARKO | Secondary 20 | Watch | 3.42 | +2.40 | +1.48 | 3.34 | 47.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | AMPY | Secondary 20 | Watch | 3.40 | -1.16 | +1.19 | 3.38 | 52.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | NAGE | Secondary 20 | Watch | 1.86 | -1.59 | +1.09 | 1.94 | 39.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | CYH | Secondary 20 | Watch | 1.33 | -2.92 | -1.48 | 1.38 | 55.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | SPRO | Secondary 20 | Watch | 0.87 | -1.58 | -1.91 | 0.94 | 38.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | VFF | Secondary 20 | Watch | 2.13 | -2.29 | -2.74 | 2.28 | 34.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | UWMC | Secondary 20 | Watch | 1.02 | +2.00 | -2.86 | 1.07 | 43.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | AISP | Secondary 20 | Watch | 1.81 | -5.24 | -3.72 | 1.80 | 53.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | SABR | Secondary 20 | Watch | 1.62 | -0.61 | -6.36 | 1.75 | 39.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | ABUS | Secondary 20 | Watch | 3.85 | -2.66 | -6.90 | 4.13 | 22.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | ALTO | Secondary 20 | Watch | 2.75 | +1.29 | -8.19 | 2.96 | 28.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | TYGO | Secondary 20 | Watch | 0.43 | +2.84 | -11.25 | 0.42 | 50.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-28 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
