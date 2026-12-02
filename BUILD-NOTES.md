# Build notes — nonogram-solver-01-run-20261202

Built 2026-12-02 by the builder subagent (session `81638a29-0f63-40bb-a48c-07c04ddc1dd6`).
All code in `main.ts` was written from scratch in-session. The reference
solution (`starter/main.ts`) and the house baseline source (`baselines/line-guess/*`)
were never read; the baseline was only *run* via `grade-local` to measure the floor.

## Method

1. **Exact line solving** — forward/backward DP over clue blocks (`lineDP`):
   per cell, whether it can be filled / can be empty in some placement
   consistent with known cells; forced cells are set; rows/cols propagate to
   a fixed point. Verified against brute force on 4,000 random small lines
   (feasibility, forced cells, placement counts, enumerated placements,
   per-cell filled counts via `lineCounts`): **0 mismatches**.
2. **Incremental propagation** — dirty-line sets; only lines touched by a new
   cell are re-solved, so a search node costs work proportional to its cascade.
3. **Probing** — at a stuck node, tentatively set cells of the most
   constrained line both ways and propagate; a contradicting value forces the
   cell to the other value, and trial counts pick the branch cell.
4. **Search** — depth-first, deterministic. Branch over whole placements of
   the most constrained line when it has ≤ 24 placements, else branch on one
   cell of the line with the fewest unknowns.
5. **Work budgets, never the clock** — fixed node/probe-trial caps per
   instance (scaled by size) plus global caps, so two executions agree.
   Instances that exhaust their budget still answer in format (`.` for
   unknowns), scoring 0 instead of breaking the run.

## Why the big puzzles resist

Pure propagation leaves 94–100% of cells unknown on the 40–70-size
instances (random dense grids, density ~0.5: short blocks, long lines, almost
nothing forced in any single line). Single-cell probes at the root find
0 contradictions on i005 (78 trials, max 53 cells forced by one trial).
Count-guided cell DFS (200k nodes), probing DFS (20k nodes + 4k trials) and
score-ordered placement DFS (100k nodes) all fail to solve i005 — wrong
guesses die too slowly for the tree to converge in budget. i006, by contrast,
cracks in 34 nodes / 451 trials via probing. The medium tier is bimodal; the
large tier (60–70) does not crack at all with this method. A CDCL SAT solver
would be the next step, but it is out of scope for this build.

## Benchmarks (local, `bench.mjs` + kit `grade-local --driver process`)

House baseline `line-guess 1.0.0` on the practice set: **200,000**
(solves i001, i003 only). Floor to beat: > 200,000.

| Set | Solved | Score | Wall |
| --- | --- | --- | --- |
| Practice (drand 34439915) | 5/10 (i001–i004, i006) | **500,000** | 15.9 s |
| Practice, repeat run | 5/10 | **500,000** | 16.1 s |
| Fresh draw 1 (seed 4127941b…) | 5/10 (i001–i004, i006) | **500,000** | 12.1 s |
| Fresh draw 2 | 4/10 (i001–i004) | **400,000** | 17.1 s |

- Small tier (15–30 per side): **12/12 solved** across the three sets.
- Medium tier (40–50): 2/6 solved (i006 twice, i005 never).
- Large tier (60–70): 0/12 solved.
- Per-instance (practice): i006 solves in 34 nodes / 451 trials / 0.65 s;
  i005 exhausts 4,001 nodes + 1,000 trials in 2.3 s, unsolved.

Kit `grade-local` on the practice set (official check):
`score 500000`, two executions 16.7 s / 16.2 s (slowest 28% of the 60 s
budget — inside the advised third), **L1 regrade reproduced byte for byte**,
repo 30,123 bytes over 3 files, eligible ranked yes / prize yes.
(`authored 0.000000000` in that run is because grade-local was run with no
transcripts attached; the parent bundles this session's transcripts, which
carry the real write/edit history of `main.ts`.)

Expected scored-set score: **400,000–500,000** (small tier reliable,
one medium instance sometimes cracks). Well above the 200,000 floor.

## Files

- `main.ts` — the solver (no dependencies, plain Node, erasable TS).
- `README.md`, `LICENSE` (MIT, `SPDX-License-Identifier: MIT`).
- Repo size 30,123 bytes (limit 1,048,576).
