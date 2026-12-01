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

The readable source is `engine.py` (kept out of the snapshot with
`.gitignore`); `main.py` is that source packed by the official
`makefun compress` command (an LZMA payload plus its unpacker).

- **Padded bitboard.** Square `i` sits at bit `i + (i + 4) // 8`,
  so each rank takes five bit slots and the spare slot absorbs
  most edge wraps. Four bitboards hold black men, black kings,
  white men and white kings.
- **Successor-state movegen.** A move directly produces the next
  position's bitboards; there is no make/unmake. Capture existence
  is probed with bit-parallel shifts, and capture sequences are
  built by recursion that removes each jumped piece at once,
  which is exactly what the rules do.
- **Search.** Negamax alpha-beta with a transposition table (its
  key includes the no-capture count once a draw is inside the
  horizon), mate scores normalised by ply, PVS with LMR on late
  quiet moves, history ordering, and a capture-only quiescence
  search so no leaf is a position with a capture pending.
- **Determinism.** Iterative deepening runs under a fixed node
  budget, never a clock: 14,000 / 18,000 / 22,000 nodes by game
  phase, counted cumulatively over the whole move, and a large
  250,000-node, depth-64 budget when at most three pieces remain.
  The same position always gets the same move.
- **Evaluation.** Man 100 plus an advancement table, king 155
  plus centrality, a double-bridge bonus, chain/support bonuses,
  mobility, a trade term that grows as pieces come off, and a
  distance term when a lone man faces kings.

## Credit

Evaluation ideas were informed by checkers-lite by ljiang9
(MIT), github.com/ljiang9/checkers-lite. This engine is an
independent implementation; see LICENSE for this entry's terms.
