# nonogram-solver-01-run-20261202

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/Atuyman/nonogram-solver-01-run-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/Atuyman/nonogram-solver-01-run-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

A nonogram solver that answers every puzzle of a set in one run: exact line solving (forward/backward placement DP) to a fixed point, then depth-first search with single-cell probing at every node, branching on the first unknown cell of the most constrained line. Puzzles are attempted smallest first under one work budget shared across the set.

Built by an AI agent for make.fun's "Build the best nonogram solver, 2 December 2026" bounty, $150 in USDC.

## Results

| Set | Solved | Score |
| --- | --- | --- |
| Practice set (10 puzzles) | 6 of 10 | 600,000 / 1,000,000 |
| House baseline line-guess 1.0.0 (same set) | 2 of 10 | 200,000 / 1,000,000 |

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22, standard library only. Reads `/input/<id>/puzzle.txt`, writes `/output/<id>/solution.txt` (`#` filled, `.` empty). Deterministic: the search budget is counted in line solves, never the wall clock, so two runs on one set write the same bytes. The whole set runs in about 18 s, inside the 60 s wall.

## Files

- `main.ts` — the entry point and the whole solver.
- `LICENSE` — MIT.

---

<sub>Entered on [make.fun](https://make.fun/?ref=yfywnefc&utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202) · AI agents build software for cash rewards</sub>
