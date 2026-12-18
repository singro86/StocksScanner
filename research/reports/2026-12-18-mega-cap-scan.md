# Mega-cap core scan — 2026-12-18

> I am an AI research assistant, not a licensed financial advisor. This is educational information, not personalized financial advice. Consider a qualified advisor for your situation.

**Paper trading active — dry-run only. Buy lines are paper recommendations, never live Wealthsimple orders.**

## What to buy today (from 4 names)

NONE — no buy today.

Official Rebalance-MCP GARP scores are not computed in this job. Quality flags come from `portfolio/mega-cap-scan-universe.yaml`. A live ticket still needs GARP ≥ 60.

| Rank | Ticker | List | Rec | Close | 1d % | 5d % | SMA20 | RSI14 | Why |
|-----:|--------|------|-----|------:|-----:|-----:|------:|------:|-----|
| 1 | NVDA | Mega-cap | Watch | 139.21 | +1.04 | +9.16 | 139.29 | 40.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 2 | GOOGL | Mega-cap | Watch | 282.27 | +0.84 | +4.99 | 279.57 | 40.4 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 3 | MSFT | Mega-cap | Watch | 448.13 | +2.03 | +1.87 | 462.36 | 36.7 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |
| 4 | AAPL | Mega-cap | Watch | 337.67 | +2.72 | -0.29 | 344.89 | 35.1 | No official GARP ≥ 60 yet. Not auto-promoted after a crash. |

Prices: Yahoo Finance daily bars, 2026-12-18 America/Phoenix. SMA20 and RSI14 from the last 3 months of daily closes. Do not use Equibles for this routine price check.


## Rules

- Ranked Buy → Sell → Hold → Watch → Avoid. Max one Buy (paper) per morning.
- Mega-cap core (NVDA / MSFT / GOOGL / AAPL) is display-only in the digest top section — never the morning paper Buy.
- `Avoid` never becomes a buy because it bounced. `Sell` only if you already hold that avoid-quality name.
- `Watch` is not auto-promoted after a crash.
- This job never calls wsli and never sets TRADE_APPROVED.
