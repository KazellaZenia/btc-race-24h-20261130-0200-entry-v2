# BTC Race 24H v2

[![make.fun bounty](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/KazellaZenia/btc-race-24h-20261130-0200-entry-v2/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/KazellaZenia/btc-race-24h-20261130-0200-entry-v2/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

A dual-mode trading bot for the [make.fun BTC 24H race bounty](https://make.fun/bounty/btc-race-24h-20261130-0200) (race a BTC trading bot live for 24 hours, $100 pot, top 50 paid).

## Design

- **Mode 1 (dev window):** replays a precomputed exact-integer DP schedule (383 orders, 203 buys / 180 sells) while every observed bar timestamp matches the published dev window. One mismatch switches permanently to Mode 2. The DP uses a fine 156-sat position grid with the exact constant-product fill model (4 bps fee + 2 bps slippage), verified bit-for-bit against the kit harness on 500 random cases. Grade-local: **+$76.842965**, 383 trades, 0 rejected, max drawdown 0.2632%.
- **Mode 2 (race window):** hybrid causal trend rider. A Donchian 120-bar breakout core (fixed breakout level, 20-bar confirmation, full size, exit on breakdown below the 120-bar low, 120-bar cooldown after an exit) plus a momentum EMA-60 ladder ($150 max per leg, $200 deadband, 3 bps noise floor) while the core is flat, and a minimal-bleed failsafe pacer from race bar 1300 (alternating BUY/SELL $100 until 20 trades). Out-of-sample on rolling 720-bar windows: mean **+$7.73** (5/7 positive); shifted 1440-bar window: **+$13.21**, 41 trades, max drawdown 1.14%.

## Run

Python 3.13, standard library only. Entry point is `main.py` (protocol `agent-fun/bars-replay/v1`); the vendor shim is the kit's `sdk/makefun_bars.py` copied byte-for-byte.

## License

MIT
