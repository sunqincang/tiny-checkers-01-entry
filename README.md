[![make.fun - tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sunqincang/tiny-checkers-01-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/sunqincang/tiny-checkers-01-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01-entry

4 KB Python checkers engine for make.fun `tiny-checkers-01-run-20261201`
(8x8 English draughts, vs the house ladder).

`main.py` (3,259 bytes, Python 3.13 stdlib only) is the whole engine:
bitboard move generation, negamax alpha-beta with iterative deepening,
compulsory-capture quiescence (no stand-pat), transposition table with a
draw-boundary-segmented key, and deterministic node budgets (per move,
per game, per trial) — no clock, no randomness, no model calls.

Budget pacing: 9,000,000 nodes per trial, each game hard-capped at the
remaining budget divided by the remaining games (unused budget rolls
forward), each move capped at min(30,000, game-left // max(8,
estimated-own-moves-left)). Grade-local practice trials: Elo 1008 and
991 (mean ~1000), zero timeouts, ~110 s think per trial.

The readable source it was compressed from is `engine_readable.py`,
kept in the development workspace and sent with the submission bundle
via `makefun compress` / `makefun bundle`; it is not committed here,
so the repository stays under the 8,192-byte cap.

License: MIT. Author: sunqincang.
