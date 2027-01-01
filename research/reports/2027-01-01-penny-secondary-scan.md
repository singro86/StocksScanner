# Secondary penny watchlist scan — 2027-01-01

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | TYGO | Secondary 20 | Watch | 0.42 | +4.48 | +8.25 | 0.42 | 53.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | ALTO | Secondary 20 | Watch | 2.75 | +2.23 | +1.85 | 2.91 | 39.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | GORO | Secondary 20 | Watch | 3.00 | +4.53 | +1.35 | 2.88 | 58.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AREC | Secondary 20 | Watch | 1.70 | -5.56 | +1.19 | 1.49 | 59.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | TBLA | Secondary 20 | Watch | 1.91 | +1.06 | +1.06 | 1.92 | 50.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | AMPY | Secondary 20 | Watch | 3.50 | +1.74 | +0.29 | 3.37 | 52.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | NAGE | Secondary 20 | Watch | 1.84 | -1.07 | -1.07 | 1.91 | 42.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | MDXG | Secondary 20 | Watch | 3.42 | -1.44 | -2.29 | 3.06 | 66.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | ARKO | Secondary 20 | Watch | 3.33 | -2.06 | -2.35 | 3.35 | 54.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | VRRM | Secondary 20 | Watch | 1.57 | -4.27 | -2.48 | 1.50 | 63.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | VFF | Secondary 20 | Watch | 2.06 | -3.97 | -2.61 | 2.24 | 39.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | GDRX | Secondary 20 | Watch | 2.03 | +0.49 | -4.25 | 2.04 | 56.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | SABR | Secondary 20 | Watch | 1.57 | -1.57 | -4.27 | 1.71 | 40.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | UWMC | Secondary 20 | Watch | 0.93 | -7.72 | -4.90 | 1.04 | 38.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | SPRO | Secondary 20 | Watch | 0.86 | +1.90 | -5.41 | 0.93 | 36.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | HLLY | Secondary 20 | Watch | 2.32 | +0.43 | -5.69 | 2.40 | 47.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | AISP | Secondary 20 | Watch | 1.74 | -3.87 | -7.94 | 1.80 | 47.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | CYH | Secondary 20 | Watch | 1.30 | -4.41 | -9.09 | 1.32 | 50.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | ABUS | Secondary 20 | Watch | 3.16 | +2.60 | -19.80 | 3.97 | 17.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | SITC | Secondary 20 | Watch | 0.42 | -2.00 | -45.91 | 0.70 | 19.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2027-01-01 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
