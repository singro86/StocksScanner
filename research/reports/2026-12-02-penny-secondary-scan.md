# Secondary penny watchlist scan — 2026-12-02

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.36 | +19.30 | +30.77 | 1.01 | 59.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | VFF | Secondary 20 | Watch | 2.37 | -1.25 | +12.86 | 2.45 | 36.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | TBLA | Secondary 20 | Watch | 2.14 | +1.91 | +12.63 | 2.14 | 56.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AISP | Secondary 20 | Watch | 1.71 | +4.91 | +12.50 | 1.64 | 51.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | UWMC | Secondary 20 | Watch | 1.24 | +13.76 | +10.71 | 1.29 | 40.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | SPRO | Secondary 20 | Watch | 0.86 | -0.81 | +9.69 | 0.93 | 32.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | SABR | Secondary 20 | Watch | 1.84 | +0.00 | +6.36 | 1.75 | 53.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | AMPY | Secondary 20 | Watch | 3.65 | +1.96 | +4.88 | 3.66 | 54.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | CYH | Secondary 20 | Watch | 1.72 | -8.51 | +4.24 | 2.00 | 32.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | HLLY | Secondary 20 | Watch | 2.54 | +0.00 | +2.83 | 2.47 | 46.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | NAGE | Secondary 20 | Watch | 1.96 | +0.51 | +2.62 | 2.06 | 39.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | MDXG | Secondary 20 | Watch | 3.13 | -2.79 | +1.62 | 3.20 | 29.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | TYGO | Secondary 20 | Watch | 0.48 | +1.05 | -0.41 | 0.62 | 20.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | ABUS | Secondary 20 | Watch | 4.15 | -1.19 | -0.72 | 4.01 | 68.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | ARKO | Secondary 20 | Watch | 3.40 | +4.46 | -1.16 | 3.74 | 26.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | SITC | Secondary 20 | Watch | 0.71 | +6.75 | -1.85 | 1.12 | 53.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | ALTO | Secondary 20 | Watch | 3.13 | +3.64 | -2.49 | 3.43 | 25.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | GORO | Secondary 20 | Watch | 2.83 | -4.39 | -3.08 | 3.11 | 29.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | VRRM | Secondary 20 | Watch | 1.52 | -1.30 | -8.98 | 1.90 | 23.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | GDRX | Secondary 20 | Watch | 2.29 | +2.23 | -24.42 | 3.19 | 17.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-02 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
