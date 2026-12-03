[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zibikkk/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zibikkk/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers

A checkers engine in 4 KB of Python, entered in the make.fun
tiny-checkers bounty. It plays English draughts (OpenSpiel dialect)
through the contest env: compulsory captures with a free choice,
multi-jumps in one move, crowning ends the move, no legal move
loses, 40 plies without a capture draw the game.

## Design

The readable source is `engine.py` (kept out of the snapshot).
The local training tools shorten its identifiers and spacing before
the official `makefun compress` packs it into `main.py`.

- **Padded bitboard.** Square `i` sits at bit `i + (i + 4) // 8`,
  so two ranks fit in nine bits and the gap absorbs most edge
  wraps. Four bitboards hold black men, black kings,
  white men and white kings.
- **Successor-state movegen.** A move directly produces the next
  position's bitboards; there is no make/unmake. Capture existence
  is probed with bit-parallel shifts, and capture sequences are
  built by recursion that removes each jumped piece at once,
  which is exactly what the rules do.
- **Search.** Negamax alpha-beta with PVS, late quiet-move
  reductions, history ordering and compulsory-capture quiescence.
  The next iteration can keep an improved root move even when it
  runs out of nodes before all its siblings finish.
- **Determinism.** The node allowance depends on the current board
  and its search, never elapsed time or earlier calls. The TT,
  move cache and history belong to one decision.
- **Evaluation.** Two colour views share 24 quantized ReLUs. Each
  unit sees one piece type square by square and the others in rank
  bands. The output depends on material phase and whose turn it
  is, with a linear piece-square residual.
- **Endgames.** A retrograde pass at startup solves every legal
  two- and three-piece placement with both colours present. It
  measures distance to a capture or terminal, respecting the
  40-ply draw, including when a larger search trades down.

## Credit

Evaluation ideas were informed by checkers-lite by ljiang9
(MIT), github.com/ljiang9/checkers-lite. This engine is an
independent implementation; see LICENSE for this entry's terms.
