# Erlang Sudoku Solver

[![Erlang CI](https://github.com/easammons-ce/erlang-sudoku-solver/actions/workflows/ci.yml/badge.svg)](https://github.com/easammons-ce/erlang-sudoku-solver/actions/workflows/ci.yml)

A dependency-free 9×9 Sudoku solver written in Erlang. It models the board as
immutable nested lists and uses recursive depth-first search with backtracking
to find the first solution.

![Erlang Sudoku solver example session](docs/images/solver-session.svg)

## Features

- Solves standard 9×9 boards in which `0` represents an empty cell.
- Checks every candidate against its row, column, and 3×3 box.
- Returns either `{solved, Board}` or `no_solution`.
- Provides helpers to locate empty cells and print a board.
- Includes a ready-to-run example puzzle.

## Algorithm

`solve/1` follows a straightforward backtracking process:

1. `find_empty/1` scans rows from top to bottom and columns from left to right
   for the first `0`.
2. `try_numbers/4` considers the candidates `1` through `9` in ascending order.
3. `valid/4` rejects a candidate already present in the target row, column, or
   3×3 box.
4. `set_cell/4` creates a new board with the candidate inserted; the original
   board is never mutated.
5. The solver recurses. A dead end returns `no_solution` and causes the caller
   to try the next candidate.
6. When no empty cell remains, the solver returns `{solved, Board}`.

```mermaid
flowchart TD
    A[Board] --> B{Empty cell?}
    B -->|No| C[Return solved board]
    B -->|Yes| D[Try candidates 1 through 9]
    D --> E{Valid in row, column, and box?}
    E -->|No| D
    E -->|Yes| F[Create updated immutable board]
    F --> A
    A -->|Dead end| D
```

With `E` empty cells, naive backtracking has a worst-case search space on the
order of `9^E`. Constraint checks reduce that space, but the solver does not
use advanced selection or propagation heuristics.

## Public API

| Function | Result |
| --- | --- |
| `sudoku:solve(Board)` | `{solved, SolvedBoard}` or `no_solution` |
| `sudoku:find_empty(Board)` | First `{Row, Column}` containing `0`, or `none` |
| `sudoku:empty_cells(Board)` | List of all `{Row, Column}` positions containing `0` |
| `sudoku:print_board(Board)` | Prints one row per line and returns `ok` |

Rows and columns use one-based indices.

## Project layout

~~~text
.
├── .github/workflows/ci.yml
├── src/
│   └── sudoku.erl
├── examples/
│   └── sudoku_boards.erl
├── archive/
│   └── learning-exercises/
│       ├── fibonacci.erl
│       └── hello.erl
├── LICENSE
└── README.md
~~~

`examples/sudoku_boards.erl` is an Erlang shell script containing the example
board assignment; it is not a compilable module. The archived files are early
learning exercises and are not part of the solver build.

## Requirements

- Erlang/OTP 26 or later
- `erl` and `erlc` available on your `PATH`

The solver uses only the Erlang standard library.

## Build

Run the commands from the repository root. On Linux or macOS:

~~~console
mkdir -p ebin
erlc -o ebin src/sudoku.erl
~~~

In PowerShell:

~~~powershell
New-Item -ItemType Directory -Force ebin | Out-Null
erlc -o ebin src/sudoku.erl
~~~

The compiled `sudoku.beam` file is written to `ebin/`.

## Run the example

Start an Erlang shell with the compiled module on its code path:

~~~console
erl -pa ebin
~~~

Load the example board, solve it, and print the result:

~~~erlang
1> {ok, Board} = file:script("examples/sudoku_boards.erl"),
1> {solved, Solved} = sudoku:solve(Board),
1> sudoku:print_board(Solved).
[5,3,4,6,7,8,9,1,2]
[6,7,2,1,9,5,3,4,8]
[1,9,8,3,4,2,5,6,7]
[8,5,9,7,6,1,4,2,3]
[4,2,6,8,5,3,7,9,1]
[7,1,3,9,2,4,8,5,6]
[9,6,1,5,3,7,2,8,4]
[2,8,7,4,1,9,6,3,5]
[3,4,5,2,8,6,1,7,9]
ok
~~~

Exit the shell with `q().`. The same example can run non-interactively:

~~~console
erl -noshell -pa ebin -eval '{ok, Board} = file:script("examples/sudoku_boards.erl"), {solved, Solved} = sudoku:solve(Board), sudoku:print_board(Solved), halt().'
~~~

## Continuous integration

GitHub Actions compiles `src/sudoku.erl` with warnings treated as errors, then
runs an inline smoke test. The smoke test loads the checked-in example, calls
the existing solver, and matches its result against the expected solved board;
it does not add or generate a separate Erlang test module.

## Current limitations

- Input is assumed to be a well-formed 9×9 list of lists containing integers
  from `0` through `9`; malformed dimensions or values are not validated and
  may cause an exception or meaningless result.
- Existing clues are not validated before search. In particular, a full board
  with duplicate values contains no `0` and is returned as solved.
- The solver returns only the first solution and does not detect whether a
  puzzle has multiple solutions.
- The first-empty-cell strategy and lack of constraint propagation can make
  difficult or underconstrained puzzles slow.
- There is no puzzle generator, difficulty rating, persistence layer, or
  command-line argument interface.

## License

This project is available under the [MIT License](LICENSE).
