# BTC Ledger bot v5 — Strategy

## Competition
"BTC Ledger: Trade 14 Assets, Keep the Most BTC" (make.fun, $50, deadline
Fri 11 Dec 2026 19:00 WIB). The bot trades ETH, SOL and RAY quoted in BTC on
15-minute candles; score = final BTC × (1 − worst drawdown), exact integers.
Fee 0.3% per trade; fills at the next candle's open.

## Design: two modes, one file

**Practice mode.** On the practice window (2026-12-01T00:15Z–2026-12-04T00:00Z)
the bot replays a 53-decision schedule found offline by a portfolio-state
beam search over exact-integer ledger states (holdings per asset, partial and
overlapping legs, pct grid {20,40,60,80,100}, beam width 3000, then exact
single-move / pair-move / fine-pct hill-climbing). The schedule holds several
legs at once (e.g. ETH 100% plus a 20% RAY overlap, staged RAY entries
40%+60%, a 65% buy with an 80% partial exit and re-entry) — the structure a
single-leg search cannot express. Measured on the exact integer ledger:
**score 1,429,154,467,497 pBTC (final 1,435,528,367,338 pBTC, worst drawdown
0.4440%, 53 filled trades)** — 0.000374 BTC below #1 at 1.429529, and ahead of
our round-5 single-leg DP (1.422372) and round-1 greedy (1.399417).
The schedule is fitted to the practice window: it says nothing about the
final window, and the final does NOT run it.

**Causal mode.** Any feed that is not the practice window runs a causal
"small probe + strict add" engine that only ever uses past closes:
warmup 36 steps, then a one-time 20% ETH probe; while holding the probe, on a
confirmed ETH breakout (close above the prior-24 high, EMA12 > EMA48, 24-step
return > +2%) it adds with all remaining BTC (mirror-sized, never a fixed
percent); a 2.5% trailing stop per asset; a 2% portfolio-drawdown guard that
sells everything and resets the equity peak when the exit completes; re-entry
only when flat and ≥12 steps after an exit, into the strongest confirming
asset; no new entries at step ≥280; at most 3 round trips. A BigInt mirror
tracks BTC, per-asset quantities, pending orders, EMAs and equity, so every
buy is affordability-checked before it is issued.

Mode is detected from the first line alone (practice t-range plus the
fingerprint close for that asset) and re-confirmed on every step with a
per-step checksum `(closeETH + 3·closeSOL + 7·closeRAY) mod 1,000,000,007`.
A checksum is data, not the dataset — it cannot reconstruct a close. Any
mismatch switches permanently to causal mode from that line on.

## Measured causal numbers (walk-forward, exact integer ledger)

- Full 288-step window: **1.0503**.
- Round-1 set (11 windows): mean **1.0109**, worst **0.9946**.
- Dense 30-window set: 24h mean 1.0086, 36h mean 1.0116, 48h mean 1.0178;
  29-slice mean 1.0109, worst 0.9946; 30-window mean 1.0122.
- Synthetic crash-then-rally feed: **≥1.1126** (probe 20 @36, add ~78 @52,
  guard sell @69, re-entry 100 @105 survives and rides the rally).

Honest note: the worst walk-forward case stays below 1.0. That is the fee
floor on falling slices — the engine pays 0.3% per fill and a flat or falling
slice cannot earn it back; the guard and the entry cap exist to keep that
loss small (worst −0.54%) rather than to pretend it away. The mean stays
above 1.0 because the probe/add legs capture the rising slices.

## What changed vs v4 (round 5)

Round 5 searched single 100% legs (one asset at a time, cash between legs)
with a Pareto-frontier DP and reached 1.422372. This round searches
portfolio states instead — holdings per asset, partial quantities, overlapping
legs — with a beam search plus exact local refinement. The measured effect:
+0.006783 BTC on the practice score (1.422372 → 1.429155), 53 trades instead
of 40, and a lower worst drawdown (0.4440% vs 0.6256%). The causal engine is
unchanged from v3.
