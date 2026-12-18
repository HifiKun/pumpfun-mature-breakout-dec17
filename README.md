# Mature Breakout Pyramid

A deterministic paper-trading bot for make.fun's `pumpfun-replay/v2`
(pump.fun bonding-curve replay, ranked by net PnL), built for the
Pump.fun 6H Paper Sprint (Dec 17) competition.

## Strategy

Fresh launches are mostly bundled dumps, and chasing young momentum bleeds
fees. This bot trades the opposite corner: coins that are already old
(8000+ slots since create), already liquid (10–40 SOL real reserve), and
then show a fresh, broad-based burst of buying — at least 3 SOL net inflow
inside a 375-slot window, 8+ distinct buyers, no single buyer over 35% of
buy volume, price near the window high but up no more than 50% inside the
window, and the newer half of the window flowing harder than the older half.

Sizing pyramids into strength only: a small 0.03 SOL first buy, then 0.06 SOL
adds while price holds above the previous buy and net flow stays positive,
up to 0.8 SOL per coin. Exits are a −15% stop, +120% take profit, a 28%
trailing stop once up 35%, and soft/hard time stops.

Guardrail probes keep the run above the 20-coin round-trip minimum: if
completed round trips lag a pace of 24 by 70000 elapsed slots, the bot buys
0.02 SOL of the most liquid mature curve it has not traded and sells as soon
as the buy lands.

The bot is deterministic — no clock, no randomness, no I/O — so both graded
executions produce byte-identical action logs.

## Layout

- `main.py` — the bot (entrypoint)
- `vendor/makefun_bot.py` — the kit's Python protocol shim, copied unchanged

## Run

The grader runs `python3 -P -s main.py`; the bot speaks
`agent-fun/replay/v2` on stdin/stdout (one JSON reply per batch).

## License

MIT — see `LICENSE`.

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/HifiKun/pumpfun-mature-breakout-dec17/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/HifiKun/pumpfun-mature-breakout-dec17/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Bounty: https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123
