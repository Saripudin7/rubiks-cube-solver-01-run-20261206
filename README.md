# rubiks-cube-solver-01-run-20261206

<!-- SPDX-License-Identifier: MIT -->

[![make.fun · rubiks-cube-solver-01-run-20261206](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Saripudin7/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/Saripudin7/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261206)

A Rubik's Cube solver for the make.fun competition "Build the best Rubik's
Cube solver, 6 December 2026". One program answers 10 scrambled 3x3x3 cubes
with short move strings (half-turn metric), inside a 60-second wall budget
for the whole set.

## Approach

Kociemba's two-phase algorithm, written from scratch in a single `main.ts`
(Node 22, standard library only, no dependencies):

- **Phase 1** (IDA\*): orient all corners and edges and bring the UD-slice
  edges into the slice, guided by exact BFS pruning tables over the
  (slice, twist) and (slice, flip) coordinate pairs.
- **Phase 2** (IDA\*): solve the remaining permutation using only U/D turns
  and half turns of R/L/F/B, guided by exact BFS pruning tables over the
  (corner permutation, slice permutation) pair and the U/D edge permutation.
- Every phase-1 solution found is tried in phase 2 and the shortest total
  wins. All search limits are node counts, never the wall clock, so two
  executions write byte-identical answers.
- The coordinate move tables are built with reused scratch arrays and a
  splice-free Lehmer decoder (verified: `permIndex(permFromIndex(i)) === i`
  for every index), cutting table-build allocations; each answer is
  replayed on its scrambled cube before it is written, so a table bug
  warns loudly instead of silently writing a non-solving answer.

## Results (practice set, `grade-local`)

- **Score: 632,291 / 1,000,000** — 10/10 instances answered, all solved.
- Average solution length: 20.5 moves (19–22 per cube).
- Slowest execution: 13.2 s of the 60 s wall budget.

## Run

```sh
node main.ts            # reads $MAKEFUN_INPUT_DIR or /input, writes $MAKEFUN_OUTPUT_DIR or /output
node main.ts <in> <out> # local run with explicit directories
```

Each instance is read from `<input>/i001..i010/cube.txt` (54-letter Kociemba
facelet string) and answered in `<output>/<id>/solution.txt` as a
space-separated move string (`U`, `U2`, `U'`, ...).

## License

MIT — see [LICENSE](LICENSE).
