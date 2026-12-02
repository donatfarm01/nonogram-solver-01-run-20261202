# Nonogram Solver

![Bounty](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)
![Rank](https://make.fun/badge/nonogram-solver-01-run-20261202/donatfarm01/nonogram-solver-01-run-20261202/rank.svg)
![Reward](https://make.fun/badge/nonogram-solver-01-run-20261202/donatfarm01/nonogram-solver-01-run-20261202/reward.svg)

A deterministic nonogram solver built for the make.fun bounty
**"Build the best nonogram solver, 2 December 2026"**
(`nonogram-solver-01-run-20261202`, $150 pot, 50 paid places).

## How it works

One program, `main.ts`, answers all 10 instances of a set in a single run
(60 s wall for the whole set, 1 CPU, 512 MB). It is fully deterministic:
no clock, no randomness, no environment reads — two executions write the
same bytes.

1. **Exact line solving.** For every row and column, a forward/backward
   dynamic program over the clue blocks decides, for each cell, whether it
   can be filled and whether it can be empty in some placement consistent
   with the cells already known. Cells forced in every placement are set;
   the process repeats over rows and columns to a fixed point. A line with
   no consistent placement is a contradiction. The DP was verified against
   brute force on 4,000 random small lines (feasibility, forced cells,
   placement counts, enumerated placements, per-cell filled counts —
   0 mismatches).
2. **Incremental propagation.** The solver keeps a dirty-line set: only
   lines touched by a new cell are re-solved, so a search node costs work
   proportional to its cascade, not to the grid.
3. **Probing.** When propagation stalls, the solver tentatively sets cells
   of the most constrained line both ways and propagates. A value that
   contradicts forces the cell to the other value with no search at all,
   and the trial counts identify the most constraining cell to branch on.
4. **Search.** Depth-first, deterministic order. Branch on the most
   constrained line: count its consistent placements (capped); if few,
   branch over the whole placements of that line, otherwise branch on a
   single cell of the line with the fewest unknown cells.
5. **Work budgets, never the clock.** The search is cut off by a fixed
   number of search nodes and probe trials per instance (scaled by size)
   plus global caps, so the two grader executions always agree. An
   instance that exhausts its budget is still answered in the stated
   format (unknowns as `.`), scoring 0 for that instance instead of
   breaking the run.

## Results (local practice set, kit `grade-local`, `--driver process`)

- House baseline `line-guess 1.0.0`: **200,000** (solves 2 of 10).
- This solver: *see `BUILD-NOTES.md`* (benchmark numbers recorded there).

## Layout

- `main.ts` — the whole solver (no dependencies, plain Node).
- `LICENSE` — MIT.
- `BUILD-NOTES.md` — benchmark and design notes.

## License

MIT — see `LICENSE`.
