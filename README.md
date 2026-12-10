# MatrixLab

MatrixLab reads a matrix expression from JSON, evaluates it on a hand-written thread pool,
and writes the result back to JSON. It started as assignment 2 in the SPL course at BGU, which
I did with Itay Erenreich. Later I went back to it, fixed the concurrency bugs I could find,
added regression tests and built **Matrix Race**, a small benchmark that shows how much the
parallel version actually gains over a plain serial loop. For small matrices, the answer is
"nothing".

Java 17, Maven, Jackson, JUnit 5.

## Running it

You need JDK 17+ and Maven 3.9+. The first build downloads the dependencies.

```bash
mvn clean verify
java -jar target/matrixlab-1.0.0.jar solve 4 examples/example1.json result.json
java -jar target/matrixlab-1.0.0.jar race 128 4 5 results 42
```

The first command builds the jar and runs the tests. `solve` evaluates `examples/example1.json`
with 4 worker threads. `race` writes `results/matrix-race.html` (plus CSV and JSON); open it in a
browser.

If you just want to see what the report looks like, open `demo-preview/matrix-race.html`. It's a
real run, saved as is.

## Input format

Each node is either a matrix (a list of rows) or an operator with operands:

```json
{
  "operator": "+",
  "operands": [
    {"operator": "*", "operands": [[[1, 2]], [[3], [4]]]},
    [[5]]
  ]
}
```

That's `[1 2] × [3; 4] + [5]`, which gives `{"result": [[16]]}`.

| Operator | Does | Operands |
|---|---|---|
| `+` | element-wise addition | 2 or more, same shape |
| `*` | matrix multiplication | 2 or more, compatible sizes |
| `-` | negation | exactly 1 |
| `T` | transpose | exactly 1 |

`+` and `*` with more than two operands are evaluated left to right, without reordering. Matrices have
to be rectangular, non-empty and contain finite numbers. Bad input gives a non-zero exit code and an
error JSON instead of a half-computed answer. The old course-style command line
(`<workers> <input> <output>`) still works.

## Matrix Race

```
race [size=128] [maxWorkers=4] [repetitions=5] [outputDir=results] [seed=42]
```

It generates one seeded pair of square matrices. Then it multiplies them with a plain triple loop and with
the engine using 1, 2, 4, ... workers. Each mode gets 3 warm-up runs, the order of the modes is shuffled each
round, and the report shows the median time. Every result is checked against the serial one.

Here's the run that's saved in `demo-preview/` (128×128, 4 workers max):

| Mode | Median (ms) |
|---|---:|
| serial loop | 1.65 |
| engine, 1 worker | 4.85 |
| engine, 2 workers | 3.68 |
| engine, 4 workers | 3.68 |

The engine loses. Its time includes validating the input, copying matrices, taking locks and
handing tasks to threads, and at this size that costs more than the arithmetic. That's what I wanted
the report to show honestly. It's one run on one machine, not a proper JMH benchmark, so don't read
too much into the exact numbers.

## How it works

```mermaid
flowchart TD
    A[JSON] --> B[InputParser]
    B --> C[ComputationNode tree]
    C --> D[LinearAlgebraEngine]
    D --> E[TiredExecutor]
    E --> F[TiredThread workers]
    F --> G[SharedMatrix / SharedVector]
```

- **The tree.** `InputParser` turns the JSON into a tree of `ComputationNode`s. The engine finds a node
  whose operands are ready, computes it, and replaces the node with the result, until only the root is left.
- **The pool.** `TiredExecutor` is the custom executor from the assignment. Each worker has a "fatigue"
  score (its total run time times a random weight), and the least tired idle worker gets the next task.
  It's a made-up scheduling rule from the course, not real CPU load. Each worker takes one task at a
  time, and callers block when every worker is busy.
- **One operation, many tasks.** Each row of the output is a separate task. Multiplication takes one
  read-only snapshot of the right-hand matrix and shares it across all row tasks, so the inner loop
  doesn't lock anything.
- **Locks.** Every `SharedVector` has a read/write lock. When two vectors are locked together they're
  always locked in the same order (by id), so two additions going in opposite directions can't deadlock.
  All unlocks happen in `finally`.
- **Failures and shutdown.** If one task throws, the whole operation fails and the error reaches the
  caller. The workers stay usable afterwards. `shutdown()` stops accepting work, finishes what was already
  accepted, and joins the threads. The executor is `AutoCloseable`.

## What I fixed in the second round

The original submission worked on the course examples but had real bugs: n-ary operations weren't
normalized all the way down the tree, a failed task could still produce a "successful" result, two
additions in opposite directions could deadlock, and some ragged or empty matrices were accepted. Each
of these has a regression test now. A few old tests had to change too. One of them expected ragged
matrices to be accepted, and another one could pass without the exception it was testing for.

`mvn test` runs a bit over 50 tests. They cover the original examples, bad input, worker exceptions,
reusing the pool after a failure, shutdown, interrupted callers, lock ordering and the race report.

## Limits

- Inside one expression, operations run one after another, and only the rows of each operation run in
  parallel. Independent branches of the tree aren't scheduled at the same time.
- The engine changes the input tree as it evaluates it. If an expression fails halfway, start again
  with a fresh tree.
- Multiplication is the textbook O(n³) loop. No BLAS, no tiling, no GPU.
- A task that never returns can't be cancelled, and shutdown has no timeout.

## Credits

The original engine was written by Guy Abramovich and Itay Erenreich for SPL at BGU. The second
round of fixes, the tests and Matrix Race were done with help from AI tools. The Java package names
(`spl.lae`, ...) are kept from the assignment.
