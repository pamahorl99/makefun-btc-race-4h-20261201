# makefun-btc-race-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/pamahorl99/makefun-btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/pamahorl99/makefun-btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

BandTrader: a stay-invested mean-reversion band bot for BTC on 1-minute bars. It enters in ten $100 slices, then sells one ~$100 slice whenever the close stretches 10 bps above the 20-bar mean (capping sell-cash at $300) and buys slices back 15 bps below the mean or on a 12-bar timer. A pace rule forces a small alternating trade after 15 quiet bars so the trade count stays healthy in flat windows. All arithmetic is exact integer (BigInt) math. On the kit's 1,440-bar dev window it grades +$9.79 net with 197 trades and 3.0% max drawdown.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=04y4052n&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
