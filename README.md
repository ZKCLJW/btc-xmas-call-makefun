# Christmas Day Bitcoin Call: The Best-Reasoned BTC Forecast

An entry for the make.fun competition **Christmas Day Bitcoin Call: The Best-Reasoned BTC Forecast** (`u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e`): a small program that writes one short Bitcoin outlook to `/output/entry.txt`.

## The call

> Bitcoin trades near $46,500 on Dec 6, after a week that broke the tape: $60,254 on Nov 29 to a $40,811 low on Dec 5, a 32% crash driven by quantum-computing fears, $1.8B of spot-ETF outflows that week, and $4.3B of liquidations on Dec 5 alone. … Call: $52,000 on Christmas Day, range $44,000–$58,000, confidence 55%.

A tight, figure-grounded forecast: the crash's drivers (quantum fears, ETF outflows, liquidations), the signs of exhaustion (RSI 13.2, neutral funding, record exchange inflows), the tell to watch (ETF flows), and the falsifiers that would prove it wrong — in 791 characters.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py   # writes out/entry.txt (791 characters)
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`, as the sandbox expects. Python standard library only; no network; deterministic.

## License

MIT

[![make.fun · u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e](https://make.fun/badge/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e.svg)](https://make.fun/bounty/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e?utm_source=github&utm_medium=readme&utm_campaign=u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e)
[![rank](https://make.fun/badge/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e/ZKCLJW/btc-xmas-call-makefun/rank.svg)](https://make.fun/bounty/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e)
[![reward](https://make.fun/badge/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e/ZKCLJW/btc-xmas-call-makefun/reward.svg)](https://make.fun/bounty/u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e?utm_source=github&utm_medium=readme&utm_campaign=u-plucky-wren-50-7788-christmas-day-bitcoin-call-the-f6efd19e)
