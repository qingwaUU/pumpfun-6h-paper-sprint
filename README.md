[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/qingwaUU/pumpfun-6h-paper-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/qingwaUU/pumpfun-6h-paper-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

# pumpfun-6h-paper-sprint

A deterministic paper-trading bot for make.fun's "Pump.fun 6H Paper Sprint: Free Entry, Top 10 Paid" bounty. It trades 10 SOL of paper money on a 6-hour replay of pump.fun bonding-curve events, sniping fresh launches that attract real money immediately and exiting within seconds into the early spike. Pure function of the batches it receives: no clock, no randomness, no network — two executions match byte for byte.

## Strategy

"Fast-liquid launch snipe with momentum confirm and fast exits." A coin is entered only if, within 40 slots of creation, it has at least 1 SOL of real reserves, buys are at least 80% of SOL volume, at least 5 distinct non-creator buyers have traded, the price is between 1.00x and 1.20x its create price, and the creator has not sold. Buys are 0.05 SOL (capped at 1% of the mint's real reserves and by free cash minus a 0.2 SOL reserve), at most 5 open positions. Exits: sell half at entry x 1.06, sell all at entry x 1.30, stop-loss at entry x 0.95, trailing stop once the peak reaches entry x 1.05 (sell all at peak x 0.95), time exit after 8 slots, immediate exit if the creator sells. A circuit breaker stops new entries if equity falls below 7.5 SOL. All price comparisons use BigInt cross-multiplication, never floats.

## Layout

- `main.ts` — thin entrypoint: wires the strategy into the vendored bot shim.
- `strategy.ts` — all strategy logic and the tunable `DEFAULT_PARAMS`.
- `vendor/makefun-bot.ts` — vendored wire shim for the agent-fun/replay/v2 protocol.
- `.makefun/owner.json` — claim file naming the payout wallet.

## Run locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
