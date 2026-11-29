# cbbtc-race-4h-bot

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Ger-Wer/cbbtc-race-4h-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Ger-Wer/cbbtc-race-4h-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A scalping trading bot for cbBTC on 1-minute bars, entered in the make.fun competition **btc-race-4h-20261129-1500** ("BTC scalp race on 1-minute bars: race a trading bot live for 4 hours").

The bot trades one long position at a time with $1,000 of paper money. It buys two kinds of moments and sells the bounce:

- **Oversold dips** — the close falls at least 0.60% below the highest close of the last 30 bars while the 14-bar RSI is under 45 and the price ticks up from the previous bar (a falling knife in freefall is skipped).
- **Short momentum bursts** — the close rises at least 0.25% over the last 5 bars with the RSI over 50.

Exits: take-profit at +1.00% over cost, a trailing stop at -0.40% below the best close since entry, or a 60-bar time-out. A quiet-window activity rule adds at most two tighter cycles so the bot stays in the ranking (20+ trades) without churning.

**Dev result** (kit's local grader, 24-hour window 2026-11-28 15:00 – 2026-11-29 15:00 UTC, 1440 bars): net **+$9.31** on $1,000, **84 trades**, max drawdown **1.3%**, win rate 50%, 0 rejected orders. Two runs produce byte-identical action logs.

## Run it

```sh
python3 main.py
```

The bot speaks the `agent-fun/bars-replay/v1` protocol: the harness sends a hello once, then one batch per bar, and the bot answers every batch with exactly one reply carrying its orders. No wall clock, no network, no randomness — the same bars always give the same orders.

## Grade it

```sh
export PATH=$HOME/workspace/bin:$PATH
cd <path-to-kit>
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process --worktree --json
```

## Files

- `main.py` — the bot (standard library only)
- `vendor/makefun_bars.py` — the wire shim (a byte-for-byte copy of the kit's SDK)
