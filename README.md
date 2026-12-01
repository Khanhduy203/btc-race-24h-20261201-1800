# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Khanhduy203/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Khanhduy203/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A slow-momentum cbBTC trading bot for make.fun's "Race a BTC trading bot live for 24 hours" bounty ($100 in USDC). It trades Coinbase Wrapped BTC against USDC, long only, on one-minute bars.

**Strategy.** One-minute noise dominates this market (7.25 bps standard deviation per bar; 60-minute returns show almost no autocorrelation), so the bot trades rarely: it buys with full cash when the close is at least 50 bps above the close 60 bars ago, rides the move with a wide 200 bps trailing stop, stands aside 120 bars after any exit, and flattens at bar 1350. A $50 probe buy at bar 1320 guarantees a trade on a day with no momentum setup at all. No take-profit — winners run until the trend turns. Measured with a simulator replaying the harness fill model on the dev window plus four earlier 24h race windows: net PnL +$31.5 on dev (2 trades, max drawdown 194 bps), positive on 4 of 5 windows, worst window −$14.7. See `main.ts` for the full design notes.

## Run it

```sh
node main.ts
```

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards
