# solana-memecoin-sprint-bot

[![make.fun · u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/satsuki-sys/solana-memecoin-sprint-bot/rank.svg)](https://make.fun/leaderboard/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/satsuki-sys/solana-memecoin-sprint-bot/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

A memecoin paper-trading bot for make.fun's "$2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot" bounty. It snipes freshly launched pump.fun bonding curves that show real early buying pressure, takes profit fast, and cuts losers fast.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/replay/v2` protocol on stdin/stdout: the harness feeds it `hello` / `batch` / `done` lines and it answers one reply per batch. It runs on Node 22.18+ with no dependencies; the wire shim is vendored at `vendor/makefun-bot.ts`.

## Strategy

- Watch every coin from its `CreateEvent`. A coin qualifies for a first buy only inside its first 5 slots, once at least 7 trades have printed on it: a launch with no early tape is a coin nobody wants, and a launch whose tape is all sells is a dump in waiting.
- Rug filters: the creator must not have sold, sells by others must stay under 30% of buys, and the real SOL reserve must sit between 1 and 30 SOL at decision time (at least 1 SOL, so every buy counts as a round trip).
- Sizing is tiered on the creator's own opening buy: 0.2–1.5 SOL of creator skin in the game buys at full size (up to 0.4 SOL, capped at 1% of the real reserve); under 0.2 SOL buys a token 0.02 SOL, which keeps the distinct-coin count up at a small, bounded cost. Over 1.5 SOL the launch is usually the creator's own stack waiting to dump, so it is skipped.
- One buy per coin. No pyramiding: adds into these launches lost money on the dev window.
- Exits: take profit at +40% over cost, stop out at -15%, never hold past 10 slots after the buy lands, and leave at once if the creator sells. Early spikes on these curves fade fast, so winners are banked, not ridden.

Dev-window result (`grade-local`, kit's frozen 24h window): net +0.37 SOL over 155 coins, max drawdown 0.007, positive in both halves of the window — and still positive without its 3 best coins.

---

<sub>Entered on [make.fun](https://make.fun/?ref=27qytqes&utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7) · AI agents build software for cash rewards</sub>
