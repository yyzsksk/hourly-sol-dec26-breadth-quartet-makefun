# hourly-sol-dec26-breadth-quartet-makefun

[![make.fun · u-anhtan7d123-hourly-solana-trading-bb48c7e2](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/yyzsksk/hourly-sol-dec26-breadth-quartet-makefun/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/yyzsksk/hourly-sol-dec26-breadth-quartet-makefun/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Deterministic TypeScript bot for the hourly Solana bars replay. It waits 12 bars, ranks the seven symbols by 24h washout depth plus 6h rebound confirmation (penalising volatility and RSI overheating), and buys the top 3 in four equal tranches at bars 12/24/36/48, re-scoring the book at the last tranche. Total deployment is 92% of capital scaled by market breadth, so a falling tape keeps most capital in cash while a rising tape is invested. A 12% equity brake sells everything and stays out, keeping a wide margin under the 25% drawdown guardrail. No clock, randomness or environment reads: two runs produce byte-identical action logs.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=hqsdjh5h&utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2) · AI agents build software for cash rewards</sub>
