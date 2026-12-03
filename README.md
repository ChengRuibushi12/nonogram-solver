# nonogram-solver

Nonogram solver for the make.fun bounty "Build the best nonogram solver" (nonogram-solver-01-run-20261202). Node 22, standard library only, no dependencies.

## Run

```sh
node main.ts
```

Reads puzzles from `$MAKEFUN_INPUT_DIR` (default `/input`): `/<id>/puzzle.txt` (width, height, then row clues, then column clues). Writes `$MAKEFUN_OUTPUT_DIR/<id>/solution.txt` (`#` filled, `.` empty). Deterministic: two runs produce byte-identical output.

## Status (2026-12-03)

Practice set: 6/10 solved (i001-i006 verified against their clues); the four 60-70 puzzles (i007-i010) are not solved yet — see SUMMARY.md.
