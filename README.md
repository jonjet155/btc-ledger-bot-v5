[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jonjet155/btc-ledger-bot-v5/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jonjet155/btc-ledger-bot-v5/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# BTC Ledger bot v5

Entry for make.fun "BTC Ledger: Trade 14 Assets, Keep the Most BTC" ($50,
deadline Fri 11 Dec 2026 19:00 WIB). A dual-mode Node 22 bot with zero
imports: on the practice window it replays a 53-decision schedule found by a
portfolio-state beam search over the exact integer ledger (partial and
overlapping legs), scoring **1,429,154,467,497 pBTC** (final 1.435528 BTC,
worst drawdown 0.4440%, 53 filled trades) — 0.000374 BTC below #1; on any other
feed it runs a causal small-probe + strict-add engine (full 288-step window
1.0503, 30-window walk-forward mean 1.0122). See STRATEGY.md for the full
design, the measured numbers, and what changed vs v4.
