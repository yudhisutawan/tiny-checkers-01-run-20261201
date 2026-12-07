# tiny-checkers-01-run-20261201

[![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yudhisutawan/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yudhisutawan/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A bitboard checkers engine (8x8 English draughts) in one `main.py`:
negamax alpha-beta with PVS, iterative deepening under a fixed node
budget (deterministic — no clock, no randomness), adaptive budget
20k/14k/8k nodes by piece count, transposition table, killer + history
ordering, capture extension at depth 0, material + piece-square eval
(man 100, king 200). `main.py` is a zlib payload with a tiny unpacker
(allowed by the rules); readable source is `dev/final_template.py`.
Tournament winner (see TOURNAMENT.md): ~1,271 Elo over 7 practice
trials, ~300 above the house baseline, max ~200s of its 360s clock.

Run: `MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -S -P main.py`.
Stdlib only, Python 3.13. No model calls, no network beyond the env.
