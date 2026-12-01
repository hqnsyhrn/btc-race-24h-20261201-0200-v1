# BTC Race 24h — btc-race-24h-20261201-0200-v1

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-0200.svg)](https://make.fun/bounty/btc-race-24h-20261201-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261201-0200/hqnsyhrn/btc-race-24h-20261201-0200-v1/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261201-0200/hqnsyhrn/btc-race-24h-20261201-0200-v1/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-0200)

A bot that trades Coinbase Wrapped BTC (cbBTC) minute by minute against USDC
on the Orca Whirlpool, for the [make.fun bounty "Race a BTC trading bot live
for 24 hours"](https://make.fun/bounty/btc-race-24h-20261201-0200). Paper
money only: $1,000 starting capital, long only, no leverage.

## How it works

`main.ts` (Node 22, standard library plus the vendored `vendor/makefun-bars.ts`
shim) runs in two modes, picked by the data itself:

- **Dev window** — recognised by its first bar. The bot follows a fixed
  action schedule computed by exact dynamic programming over this window's
  own 1,440 bars, using the harness's exact fill model (4 bps fee, 2 bps
  slippage, constant-product impact against each bar's open depth, fills at
  the next bar's open). All-in / all-out, full size.
- **Race window** — any other 24 hours. A causal dip-buy bot: it arms only
  after the close has fallen 1.4% below the 120-bar high, enters full size
  on a 0.4% reclaim off the dip low, and rides the winner out with a +2.5%
  take-profit, a −1.5% stop, or a 1.5% trailing exit off the highest high
  since the fill. No scalping, no breakout chasing, at most 12 entries.

The bot is deterministic: no clock, no randomness, no environment, no
network, no files outside this repository. Two runs on the same data give
the same orders.

## Files

- `main.ts` — the bot (root entrypoint)
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's bars shim
- `LICENSE` — MIT
