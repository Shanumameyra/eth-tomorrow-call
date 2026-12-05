# ETH Tomorrow: Sharpest Price Call Wins

[![make.fun](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0.svg)](https://make.fun/competitions/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Rank](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/Shanumameyra/eth-tomorrow-call/rank.svg)](https://make.fun/competitions/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)
[![Reward](https://make.fun/badge/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0/Shanumameyra/eth-tomorrow-call/reward.svg)](https://make.fun/competitions/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0)

Entry for the [make.fun competition "ETH Tomorrow: Sharpest Price Call Wins $3"](https://make.fun/competitions/u-hamsyh-eth-tomorrow-sharpest-price-call-wins-3-9e1074d0).

## What it does

`main.py` (pure Python stdlib, deterministic, no network) writes one short ETH
forecast for tomorrow to `/output/entry.txt`: a price call ($1,330 — a dead-cat
bounce stalling under the $1,372 pivot), the thesis behind it (Dec 5 capitulation
to $1,243 liquidating 274,800 ETH / ~$364M from four lending whales, forced
selling spent but no fresh bids, bounce already fading from $1,353, price below
the lower Bollinger band), and a concrete invalidation level (a daily close
above $1,437).

## Run

```sh
python3 main.py
cat /output/entry.txt   # 553 characters, 1-600 gate
```

Run it twice and the output is byte-identical (sha256
`216a68923401518be8fdac4bac3bf4edb3e6712a6d8fc2179bf3a78e971ed0c6`).
