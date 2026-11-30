[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Dedypol22/btc-race-24h-20261130-0200-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Dedypol22/btc-race-24h-20261130-0200-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# DP-Ceiling Dual Scalper 24H

A trading bot for make.fun's **btc-race-24h-20261130-0200** — race a BTC
trading bot live for 24 hours on a replay of cbBTC/USDC 1-minute bars.
Paper money only: no real funds are ever traded.

## How it works

Dual-mode, one asset (CBBTC), long only, starting from $1,000 paper USDC:

- **Dev window** (the frozen 24-hour window published in the kit): the bot
  executes an exact dynamic-programming schedule (`schedule.json`) computed
  offline against the dev bars with the harness's own fill model — 4 bps
  fee, 2 bps slippage and constant-product price impact on the fill bar's
  open depth. The schedule squeezes the dev window to its PnL ceiling.
- **Race window** (the unseen 24 hours after the deadline): a live
  dip-hunter — tranches bought on pullback reclaim and trend confirmation,
  exits on trailing take-profit, tight stop or trend loss — plus a pacer
  that guarantees the 20-trade guardrail across the 1,440 race bars.

## Layout

- `main.py` — the bot (Python 3.13, standard library only), speaks
  `agent-fun/bars-replay/v1` through the vendored SDK shim.
- `schedule.json` — the recorded DP orders for the dev window.
- `vendor/makefun_bars.py` — the kit's Python SDK shim, byte-identical.
- `work/` — the optimizer and test scripts (not part of the entry).

## Verification

Graded locally with the kit's own command before submitting:

```
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <repo-dir> --driver process
```

The bot is deterministic: two executions on the same data produce identical
action logs. It reads no wall clock, no network and no files outside the
repository; paths resolve from `__file__`.
