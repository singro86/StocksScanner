# Secondary penny watchlist scan — 2026-12-09

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | SITC | Secondary 20 | Watch | 0.71 | -2.44 | +8.88 | 0.68 | 53.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | GORO | Secondary 20 | Watch | 2.91 | +2.46 | +7.38 | 3.02 | 39.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | ARKO | Secondary 20 | Watch | 3.39 | -0.88 | +2.11 | 3.57 | 40.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | HLLY | Secondary 20 | Watch | 2.47 | +0.82 | +0.00 | 2.46 | 50.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | SPRO | Secondary 20 | Watch | 1.01 | +7.22 | +0.00 | 0.91 | 61.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | ABUS | Secondary 20 | Watch | 4.22 | -0.24 | -0.94 | 4.16 | 56.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | VRRM | Secondary 20 | Watch | 1.39 | -1.42 | -1.42 | 1.63 | 29.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | NAGE | Secondary 20 | Watch | 2.04 | +4.08 | -1.45 | 2.00 | 55.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | ALTO | Secondary 20 | Watch | 3.10 | +1.31 | -2.82 | 3.27 | 40.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | AMPY | Secondary 20 | Watch | 3.31 | +0.00 | -2.93 | 3.64 | 20.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | AISP | Secondary 20 | Watch | 1.85 | +2.21 | -3.65 | 1.66 | 61.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | VFF | Secondary 20 | Watch | 2.28 | -2.15 | -6.17 | 2.32 | 56.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | SABR | Secondary 20 | Watch | 1.79 | +2.29 | -7.25 | 1.79 | 54.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | MDXG | Secondary 20 | Watch | 2.88 | -0.35 | -7.39 | 3.10 | 27.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | AREC | Secondary 20 | Watch | 1.38 | -4.83 | -8.61 | 1.14 | 64.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | TBLA | Secondary 20 | Watch | 1.95 | -2.98 | -8.88 | 2.02 | 45.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | UWMC | Secondary 20 | Watch | 1.05 | -0.94 | -13.93 | 1.17 | 40.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | GDRX | Secondary 20 | Watch | 2.02 | -0.98 | -14.77 | 2.77 | 14.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | TYGO | Secondary 20 | Watch | 0.40 | -3.88 | -14.84 | 0.51 | 22.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | CYH | Secondary 20 | Watch | 1.10 | +0.92 | -31.25 | 1.73 | 21.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-09 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
