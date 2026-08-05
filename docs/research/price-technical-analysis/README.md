# Price technical analysis — captured chart data

Structured observations from 6M daily charts (MACD 5/10 + moving-average envelope),
stored in [`data.json`](./data.json). Each instrument entry records the quote at
capture time, 6M range, support/resistance zones, momentum read, market structure,
and breakout/breakdown scenarios.

## Instruments

| Symbol | Captured (UTC) | Last | 6M change |
| --- | --- | --- | --- |
| BTC/NZD | 2026-08-05 23:26 | 109,870.35 | −7.80% |
| NZD/USD | 2026-08-05 23:30 | 0.5886 | −0.87% |

## Summary reads

**BTC/NZD** — post-breakdown base between ~105–107k support and ~114–116k
resistance after the May 2026 peak near 139k. MACD flat near zero; range
continuation is the base case, with ~116k (break up, target 120k) and ~105k
(break down, target 100k) as the decision levels.

**NZD/USD** — 6M drift lower (0.607 high → 0.563 July low) now in a recovery leg,
pressing the 0.589–0.592 resistance band with green, expanding MACD histogram.
A close above ~0.592 opens 0.597–0.60; failure here rotates back to 0.578–0.58,
and a close below ~0.578 retargets the 0.563–0.568 double-bottom.

**Cross-pair note** — BTC/NZD is NZD-quoted, so these two charts interact: NZD/USD
strength mechanically pressures BTC/NZD even when BTC/USD is flat. Implied
BTC/USD at capture: ~64,670 USD.

> Zones, not exact lines. Chart-derived observations only — not financial advice.
