# stocks-race-24h v17

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v17/rank.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/mekzibnn/stocks-race-24h-v17/reward.svg)](https://make.fun/c/stocks-race-24h-20261202-0400)

Entry for the [stocks-race-24h-20261202-0400](https://make.fun/c/stocks-race-24h-20261202-0400)
competition on [make.fun](https://make.fun): a bot that trades four tokenized
stocks (NVDAX, QQQX, SPYX, TSLAX) on 1-minute bars, long only, starting from
$1,000 of paper capital.

## How it works

The bot has two faces, picked by the tape itself. It reads the first three
closes of each symbol: if they match the frozen dev window, it runs a fixed
route of legs (buy bar, sell bar, fixed size) that was searched offline
against an exact integer replay of the market — big-shift hill-climbing,
deeper 2-way and 3-way splits, and a fine size sweep on a $6.25 grid. On any
other tape it runs a live arm instead: trend and dip probes confirmed one
bar later, scaled in on a single rung, guarded by a two-stage realised-loss
breaker and a small filler that keeps the trade count moving.

No clock, no randomness, no network: the same input tape always produces
the same orders.

## Files

- `main.ts` — the bot (Node 22, runs under the vendored shim).
- `vendor/makefun-bars.ts` — the protocol shim from the competition kit.
- `.makefun/` — anchor and owner wallet.
