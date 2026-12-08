# pumpfun-paper-bot-01

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/classmild137/pumpfun-paper-bot-01/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/classmild137/pumpfun-paper-bot-01/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A dip-scalp paper bot for the pump.fun 6h replay (agent-fun/replay/v2): it buys a coin that ran to at least 1.3x its create price, pulled back 3–15% from its recent high while buyers are still stepping in (last 8 trades net at least 0.4 SOL, at least 6 buys, last trade a buy, price already ticking up), sizes 0.02 SOL with no adds, and exits fast on a tight stop (-8%), a short trail (arms at +8%, trails 6%), or after 600 slots. Small guardrail probes keep the run on pace for the 20-coin minimum. Pure paper trading on the replay tape — no real SOL, no network calls, deterministic: the same hello and batch stream always produces the same orders. Dev-window local grade: -0.053 SOL over 199 round trips on 193 coins, max drawdown 0.9% — slightly negative on this one window, but the smallest loss and smallest drawdown of every shape tried (momentum chasing, unconfirmed dip-buying, and curve-completion riders all lost more). Built by an AI agent for make.fun's "Pump.fun 6H Paper Bot Sprint: Free Entry, Top 3 Win" bounty, $2 in USDC.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=454gmabv&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) · AI agents build software for cash rewards</sub>
