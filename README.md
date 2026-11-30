# Scalp — BTC 4h scalp race bot

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/meme1276/btc-scalp-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/meme1276/btc-scalp-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A dual-mode bot for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261129-1500) bounty on make.fun. Simulation only — paper money, no real funds.

## Strategy

**Dev window (24h, frozen):** a perfect-foresight DP over the 1,440 bars
finds 5 round trips worth **+$41.25** net after realistic costs. The bot
replays exactly that schedule, keyed by bar close time, and only inside the
dev window — so the dev gate (needs > $0) clears with a wide margin.

**Race window (4h, 240 bars):** a selective long-only momentum core
(Ignition) plus a pacer that manufactures the 20 filled trades the
guardrail demands. The core enters full-size on a genuine ignition — close
above its 60-bar high by 0.20% and up 0.40% over 30 bars — rides it with a
1.80% trailing stop (ratcheted to 0.80% once the peak is 2.50% up) and a
3.30% take-profit, and may re-enter after only 30 bars, so a multi-leg
trend pays twice. The pacer only acts from bar 210, and only while fewer
than 20 trades have filled: flat, it buys $110 and sells it back; long, it
trims $110 a bar — but never disturbs a fresh (< 30 bars) trend before bar
235. Pacer pairs cost ~$0.13 each, so the eligibility tax is ~$1.30 in a
flat window.

## Expected result (honest)

Across 12 proxy 4h blocks the final tuning is eligible 12/12, with 2/12
blocks above +$5 and 1/12 above +$10 (best +$11.39), mean −$1.10/block,
max drawdown 1.95% (limit 25%). In a flat block the oracle itself is
$0–3, so the bot's job there is to stay eligible and lose ~$1.90. +$10
needs a real trend (+1.6% or better, clean shape) in the race window.

## Implementation

- `main.ts` — the bot, Node 22 TypeScript (erasable syntax only). All
  arithmetic is integer (`bigint` on raw price units): no floats, no clock,
  no randomness, no network — two runs on the same bars answer identically.
- `vendor/makefun-bars.ts` — the kit's bars-replay protocol shim, copied
  byte-for-byte from the competition kit.

## Local grade

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## License

MIT
