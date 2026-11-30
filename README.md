# Advent of Code in Chimera

One folder per year, driven by `./aoc`. Set `CHIMERA=/path/to/chimera` (or put
`chimera` on your `PATH`).

## Usage

```sh
./aoc init 2027           # create a new year folder
./aoc 2026 new 1          # scaffold day 1: code, sample and expected files
./aoc 2026 fetch 1        # download your input
./aoc 2026 run 1 sample   # run on the sample
./aoc 2026 check          # check every day with recorded answers against its sample
./aoc 2026 run 1          # run on your input
```

Each year folder has its own `aoc`, so `2026/aoc run 1` (or `./aoc run 1` inside
`2026/`) works without typing the year.

1. `new`, then paste the puzzle example into `samples/dayNN.txt` and its answers
   (one per line, as printed) into `expected/dayNN.txt`.
2. Fill in `dayNN_part1` and `dayNN_part2` in `days/dayNN.chi`.
3. `check` until it passes, then `run` for the real answer.

## Fetching inputs

Save your adventofcode.com `session` cookie value in `.aoc-session` in the repo
root (git-ignored), or set `AOC_SESSION`. It expires after about a month.

## Layout

| Path | Purpose |
| --- | --- |
| `days/dayNN.chi` | Solution for one day |
| `days/common.chi` | Shared helpers, including `puzzle_input()` |
| `samples/`, `expected/` | Puzzle examples and their answers |
| `inputs/` | Your puzzle inputs (git-ignored) |
| `tools/` | Templates used by `init` and `new` |
