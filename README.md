# Rubik's Cube solver — make.fun entry (v4)

Competition: `rubiks-cube-solver-01-run-20261206` — build the best Rubik's Cube
solver. One program (`main.ts`, Node 22, built-ins only) answers all 10 cubes
of a set in one run.

## How it works

Kociemba two-phase solver (cubejs 1.3.2, MIT — see NOTICE), improved over the
house baseline (which stops at its first ≤ 22-move solution) in four ways:

1. **Stronger phase-1 pruning** — an extra combined (flip, twist) table,
   built at runtime by deterministic BFS (both orientations are 0 in the
   phase-1 subgroup, so it is a valid lower bound on phase-1 distance).
2. **All 24 whole-cube orientations** — the two-phase search is
   axis-dependent, so every orientation is tried (first solution) and the
   best one is searched deeply.
3. **Inverse cube** — the inverse cube has the same optimal length but a
   different search behaviour; it is solved deeply and its solution is
   inverted back.
4. **Reversed DFS move order on the best two orientations** — the deep
   search is repeated with the move iteration order reversed. The two-phase
   search is budget-limited and order-dependent, so a second traversal
   reaches different branches before the node budget runs out; the per-cube
   best of both orders is kept.

Every candidate solution is verified against the original cube before it is
accepted. Search is budgeted by node count only — never by the wall clock —
so two executions write byte-identical outputs.

## v4 change vs v2

The v2 entry scored 723,545 on the 29 November practice set but its final
scoring run timed out past the 60 s wall on the grader's slower CPU
(~37.7 s locally, ~55 s under load). v4 halves all four deep-search node
budgets (`DEEP_IDENTITY` 15M → 7.5M, `DEEP_ORIENT` 12M → 6M,
`DEEP_INVERSE` 12M → 6M, `DEEP_ORIENT_REV` 6M → 3M per orientation),
trading ~1–3% of score for ~45% less runtime and ~3× margin under the
60 s limit.

## Measured results (practice sets, kit scorer)

| | Score (new set, 6 Dec) | Score (old set, 29 Nov) | Solution lengths (new set) |
|---|---|---|---|
| House baseline (two-phase 1.0.0, first ≤ 22) | — | 564,967 | 21, 22, 22, 22, 22, 22, 22, 22, 22, 21 |
| v2 (full deep budgets) | 707,854 | 723,545 | 19, 20, 18, 20, 19, 20, 20, 19, 19, 16 |
| **This entry (v4, deep budgets halved)** | **702,992** | **703,962** | **19, 20, 20, 20, 19, 20, 20, 18, 19, 16** |

- Runtime: ~21 s for the whole set on this VM (limit 60 s), single run;
  v2 took ~38–55 s on the same machine
- Determinism: three runs produce byte-identical outputs (verified)
- Entry size: ~32 KB total (limit 1 MiB)
- All 10 instances answered in format (`passed: 1`) on both practice sets

## Files

- `main.ts` — the solver (single file, no dependencies)
- `LICENSE` — MIT
- `NOTICE` — cubejs upstream attribution
