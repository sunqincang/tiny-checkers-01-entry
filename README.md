# tiny-checkers-01-entry

4 KB Python checkers engine for make.fun `tiny-checkers-01-run-20261201`
(8x8 English draughts, vs the house ladder).

`main.py` (4,022 bytes, Python 3.13 stdlib only) is the whole engine:
bitboard move generation, negamax alpha-beta with iterative deepening,
compulsory-capture quiescence (no stand-pat), transposition table with a
draw-boundary-segmented key, and deterministic node budgets (per move,
per game, per trial) — no clock, no randomness, no model calls.

The readable source it was compressed from is `engine_readable.py`,
kept in the development workspace and sent with the submission bundle
via `makefun compress` / `makefun bundle`; it is not committed here,
so the repository stays under the 8,192-byte cap.

License: MIT. Author: sunqincang.
