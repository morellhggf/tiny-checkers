# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/morellhggf/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/morellhggf/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (8x8 English draughts) engine in under 4 KB of Python: bitboard move generation, alpha-beta search with a transposition table, killer ordering and capture quiescence, an incremental material/piece-square evaluation, and a fixed node budget per move (never a clock), so every game replays move for move. It plays a whole gauntlet trial through the env at MAKEFUN_ENV_URL.

## Design notes

The readable source (`main_src.py`, packed into `main.py` by `makefun compress`) keeps the whole board in three 32-bit bitboards (black, white, kings) over the 32 dark squares. Evaluation is maintained incrementally as moves are made and unmade: material, piece-square terms and a king-mobility term update in O(1) per move, so the search spends its nodes on search rather than scoring. Captures are generated first and are forced, as the rules require; quiescence extends capture sequences only. The node budget scales with the piece count (5,000 / 7,500 / 12,000 nodes), which keeps the worst-case move well inside the per-move limit at any game phase.

## Run it

```sh
MAKEFUN_ENV_URL=<env origin> python3 main.py
```

---
<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
