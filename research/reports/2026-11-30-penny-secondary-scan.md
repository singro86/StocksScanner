# Secondary penny watchlist scan — 2026-11-30

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 20 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/penny-secondary-watchlist.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | AREC | Secondary 20 | Watch | 1.14 | +21.54 | +25.97 | 0.99 | 48.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | VFF | Secondary 20 | Watch | 2.40 | +1.27 | +19.40 | 2.46 | 32.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | SPRO | Secondary 20 | Watch | 0.87 | +2.85 | +16.85 | 0.94 | 28.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | CYH | Secondary 20 | Watch | 1.88 | +1.07 | +16.05 | 2.02 | 34.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 5 | AISP | Secondary 20 | Watch | 1.63 | +8.67 | +13.19 | 1.66 | 43.8 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 6 | TBLA | Secondary 20 | Watch | 2.10 | +4.48 | +12.90 | 2.21 | 47.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 7 | SABR | Secondary 20 | Watch | 1.84 | +3.37 | +12.20 | 1.75 | 52.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 8 | HLLY | Secondary 20 | Watch | 2.54 | +0.79 | +10.92 | 2.48 | 46.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 9 | NAGE | Secondary 20 | Watch | 1.95 | -1.51 | +5.98 | 2.08 | 34.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 10 | MDXG | Secondary 20 | Watch | 3.22 | +1.90 | +5.57 | 3.21 | 40.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 11 | ABUS | Secondary 20 | Watch | 4.20 | -1.18 | +4.48 | 4.01 | 75.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 12 | SITC | Secondary 20 | Watch | 0.67 | +6.79 | +1.49 | 1.27 | 49.2 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 13 | ARKO | Secondary 20 | Watch | 3.25 | -4.54 | +1.40 | 3.76 | 22.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 14 | GORO | Secondary 20 | Watch | 2.96 | -2.63 | +1.37 | 3.11 | 36.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 15 | ALTO | Secondary 20 | Watch | 3.02 | +0.67 | +1.34 | 3.45 | 21.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 16 | UWMC | Secondary 20 | Watch | 1.09 | -7.63 | -1.80 | 1.31 | 20.0 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 17 | AMPY | Secondary 20 | Watch | 3.58 | +1.42 | -3.24 | 3.67 | 60.3 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 18 | VRRM | Secondary 20 | Watch | 1.54 | -10.46 | -3.75 | 1.96 | 21.9 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 19 | TYGO | Secondary 20 | Watch | 0.47 | -7.41 | -12.20 | 0.64 | 16.5 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 20 | GDRX | Secondary 20 | Watch | 2.24 | -6.67 | -23.29 | 3.25 | 14.6 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-11-30 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
