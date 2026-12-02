[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/laoanbest-coder/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/laoanbest-coder/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers — a 4 KB Python checkers engine

An 8x8 English draughts (OpenSpiel dialect) engine in a single `main.py`
(2,949 bytes): 64-bit bitboards, alpha-beta search with a transposition
table, capture quiescence, move ordering (TT / captures / crowning /
killers / history), and a material + piece-square evaluation. It plays a
whole make.fun trial through the env at `MAKEFUN_ENV_URL` (`/game`,
`/move`), searching to a fixed node budget (20,000 nodes/move) — never a
clock — so a replayed trial plays the same moves.

`main.py` is the packed form of the engine, produced by the kit's
`makefun compress` from a fresh post-opening build; the readable source
it unpacks to is identical in behaviour. No model calls, no file reads,
no network beyond the env, no unseeded randomness.

## Local results (kit practice trials, kit scorer)

- trial-0: Elo **1175** (5W / 18D / 1L), our think 248.6s of the 360s clock
- determinism replay check: 1,204 our-moves replayed, 0 mismatches; see STATUS.md

## Layout

- `main.py` — the whole engine (≤ 4,096 bytes)
- `LICENSE` — MIT
- `.makefun/owner.json` — entry claim (wallet)
