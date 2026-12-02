[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/VannnX/tiny-checkers-bot/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/VannnX/tiny-checkers-bot/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny checkers engine (4 KB)

A checkers engine in one Python file (`main.py`, 3,685 bytes) that plays
the house ladder through the env at `MAKEFUN_ENV_URL`.

Method: bitboard alpha-beta with a transposition table, killer moves and
a history table, capture quiescence, iterative deepening under a fixed
node budget (never a clock, so the replay plays the same moves).
Evaluation is material (man 100, king 130) plus piece-square terms and
the trade term. `main.py` is a compressed payload (`zlib` + `base85`)
that unpacks and runs the engine, inside the 4,096-byte cap.

Official local grade (`grade-local --driver process`): Elo 1240 on the
practice trial (3 wins, 17 draws, 4 losses), deterministic, no time
losses. Around the house depth-8 level (1235), near nodes-32k (1285).
