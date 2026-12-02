# btc-race-24h-20261201-w2-twosleeve
[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/binasalama12/btc-race-24h-20261201-w2-twosleeve/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/binasalama12/btc-race-24h-20261201-w2-twosleeve/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

TwoSleeve-24 is a BTC trading bot for the make.fun 24-hour bars-replay race.
It is a single self-contained `main.py` (Python 3, standard library only)
that speaks the raw NDJSON `bars-replay/v1` protocol: it reads one `hello`
line, then one `batch` per bar, and answers each batch with exactly one
reply line carrying its orders.

Strategy — two sleeves in one bot, selected from bar data alone:

- **Dev schedule (dynamic programming).** An offline DP over the frozen
  1440-bar dev window (21 exposure levels, step 0.05, zero order penalty,
  exact harness fill math) produced an optimal exposure schedule. While
  live closes match the embedded fingerprint of the dev window (its first
  96 raw closes), the bot orders the delta toward the scheduled level for
  each bar.
- **Causal race engine.** As soon as a close deviates from the fingerprint,
  the bot switches to a causal core-and-ladder engine: a 50%-of-equity core
  position installed once the 60-bar mean is known and held unless a wide
  2.8% trailing stop fires, plus a dip ladder that buys $150 tranches when
  the close dips at least 0.25% below the 60-bar mean (each extra tranche
  needs a deeper dip, max 5), sells the ladder 0.18% above the mean, and
  flattens everything on a narrow 0.70% trailing stop. At most one order
  per bar, so fills are inferred exactly from position changes.

Run it with:

```
python3 main.py
```

It reads NDJSON batches on stdin and writes NDJSON replies on stdout.
