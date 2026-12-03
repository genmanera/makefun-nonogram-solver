# Nonogram solver — make.fun nonogram-solver-01-run-20261202

An exact, deterministic nonogram solver in a single `main.ts` (Node 22, no
dependencies, plain JavaScript).

## How it works

1. **Line solving** — forward/backward dynamic programming over each line's
   blocks: the cells every consistent placement agrees on are forced; no
   consistent placement at all is a contradiction.
2. **Propagation** — line solving over rows and columns to a fixed point,
   with dirty-line tracking.
3. **Probing** — after propagation, every unknown cell is tried filled and
   empty; a value that contradicts is ruled out, and cells both trials agree
   on are set. Repeats until a full pass moves nothing.
4. **Search** — depth-first search; at each node settle by probing, then
   branch on the first unknown cell of the line (row or column) with the
   fewest unknown cells, filled first.

All work is budgeted in line solves, never the clock, so two runs write the
same bytes. Budgets: 5,000 line solves a small puzzle, 150,000 a medium one,
40,000 a big 60-70 one, 400,000 for the whole set of 10 — far inside the
60 s wall on one CPU.

## Local run

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Practice score

6 of 10 practice instances solved (i001–i006), 600,000 of 1,000,000; the
house baseline line-guess 1.0.0 scores 200,000 on the same set.
