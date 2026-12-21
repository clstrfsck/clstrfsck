+++
title = "Advent of Code 2026 Retrospective— Tinsel Friction and Future Ideas"
date = 2026-12-18T05:00:00+00:00
weight = 2600
+++

Because [Tinsel](https://github.com/clstrfsck/tinsel) was frozen on 21 November
2026 before Advent of Code began, solving all twelve puzzles without touching
the compiler or standard library turned out to be a great stress test of the
language design.

Overall, I'm really happy with how well Tinsel fit the 2026 problem set: all
twelve of my solutions together came in at 253 lines, and half the year landed
between 6 and 18 lines with almost no boilerplate.  At the same time, a few
puzzles pushed directly against gaps in the frozen language and library.  Here
are my notes on the friction points I hit, along with concrete ideas for
addressing them in a future round of language work.

## Where Tinsel felt smooth

Before focusing on the rough edges, it's worth noting what worked effortlessly
across the 2026 puzzles:

- **Parsing was never an issue on any day, and was particularly clean on
  several:** No regular expression or dedicated parser function needed all
  month.  Simple inputs were one-liners (`input.ints`, `input.grid.where('#')`,
  `input.blocks.map(.grid)`), while structured inputs mapped straight onto
  string patterns:
  - On [Day 5](../aoc-2026-day-05/), [Day 7](../aoc-2026-day-07/), and
    [Day 11](../aoc-2026-day-11/), parsing and dispatch fused directly
    into pattern-matching function clauses (`press(v, "*{a:int}")`,
    `place("{dx:int},{dy:int} from {of}")`, `step(acc, "{op} if acc < {y:int}")`),
    without inventing any intermediate AST or enum types.
  - On [Day 8](../aoc-2026-day-08/), multiline triple-quoted pattern
    destructuring let me mirror the input layout verbatim.
  - On [Day 12](../aoc-2026-day-12/),
    `for ["Room \"{name:char}\":", layout, plan] in input.blocks.chunks(3)`
    turned a multi-block room schematic into a map of `(layout, plan)` grids in
    two lines.
- **First-class 2D vectors and grids** made geometric code on
  [Day 3](../aoc-2026-day-03/), [Day 7](../aoc-2026-day-07/),
  [Day 9](../aoc-2026-day-09/), [Day 10](../aoc-2026-day-10/), and
  [Day 12](../aoc-2026-day-12/) read almost like algebra (`cw(b - a)`,
  `2 * p + d`, `(at(a) + at(b)) / 2`, `(mid, mid) + side * mid`).
- **Automatic memoisation and arbitrary-precision integers** kept
  [Day 7](../aoc-2026-day-07/) concise and overflow-free: Part 1's recursive
  evaluation needed no manual cache management, and Part 2's fraction-free
  elimination could let its coefficients grow without any overflow worries.
- **Built-in `rangeset` and `iterate`** turned otherwise tricky interval and
  fixed-count iteration problems ([Day 5](../aoc-2026-day-05/),
  [Day 11](../aoc-2026-day-11/), [Day 12](../aoc-2026-day-12/)) into short
  declarative pipelines.

## Friction points and ideas for next time

### 1. Linear algebra beyond small integer systems (Days 6 and 7)

This was easily the biggest source of friction and, frankly, annoyance that I
ran into in 2026.

- On [Day 6](../aoc-2026-day-06/), `solve(rows, rhs)` only returns exact integer
  solutions.  Because the 45°-skewed BFS distance basis has determinant 2, the
  affine coefficients are half-integers, so I had to manually multiply by `2`
  before calling `solve` and divide by `2` afterward.
- On [Day 7](../aoc-2026-day-07/), the gap bit much harder: 29 of my 41 lines
  (`equation`, `bump`, `eliminate`, `step`, `without`) are a hand-rolled sparse,
  fraction-free Gaussian eliminator.  `solve` expects a dense, square, full-rank
  integer matrix, whereas Day 7 gave me a large sparse system full of irrelevant
  equations, midpoint `1/2` fractions, a 2D vector right-hand side, and only a
  single unknown (`X`) that actually mattered.

**What I'd change:**

- Add first-class exact **rationals** (`rat`, which I already noted as a
  possible non-breaking addition in
  [`SPEC.md`](https://github.com/clstrfsck/tinsel/blob/main/SPEC.md)), or let `solve` return rationals
  when exact integer solutions do not exist.
- Add a **sparse linear solver** accepting equations as `({var: coeff}, rhs)`
  pairs (with scalar or tuple `rhs`), optionally solving for a specific target
  variable so unrelated equations and over/under-constrained components can be
  ignored automatically.  With that in place, my Day 7 Part 2 would collapse
  from ~30 lines down to a few lines of equation parsing plus one solver call.

### 2. No heuristic / A\* support in built-in search (Day 10)

`bfs`, `bfs_from`, and `dijkstra` are built into the standard library, but
`astar` is not.  On [Day 10](../aoc-2026-day-10/) Part 2, pruning the joint multi-robot
broadcast state space forced me to encode A\* inside `dijkstra` using
Johnson-style potential reweighting:

```tinsel
furthest(start) + dijkstra(start, next, goal: furthest(_) == 0).0
  where
    next(robots) = [(moved, 1 + furthest(moved) - here) ...]
```

While I enjoyed the mathematical trick, this workaround has two real drawbacks:
it is much harder to derive and read than standard A\*, and it only works when
the heuristic is *consistent* (a merely admissible heuristic can produce
negative reweighted edge costs, which `dijkstra` rejects).

**What I'd change:**

Add a dedicated `astar` builtin alongside `bfs` and `dijkstra`:

```tinsel
astar(start, next, furthest, goal: furthest(_) == 0).0
```

I did consider an optional `heuristic:` parameter on `dijkstra`, which would
make upgrading a slow Dijkstra call a one-argument edit.  A separate `astar`
feels like the cleaner fit for Tinsel, though, for the same reason I already
separated `bfs_from` from `bfs`: `dijkstra(start, next)` without `goal:` returns
a full distance map where a heuristic has no meaning, whereas `astar` genuinely
requires both a goal and a heuristic.  It is also immediately discoverable in
`tinsel doc`, keeps edge costs at their natural weight (`1`), and works cleanly
with any admissible heuristic.

### 3. Short-circuiting folds with accumulated state (Day 4)

On [Day 4](../aoc-2026-day-04/), checking whether a candidate period `p` fits
all known positions took 7 lines of manual tail recursion (`loop` with a 3-arm
`match`) inside a 15-line file:

```tinsel
fits(p) = loop(known, {})
  where
    loop([], _) = true
    loop([(i, c), ..rest], seen) = match seen.get(i % p)
      none => loop(rest, seen.set(i % p, c))
      d when d == c => loop(rest, seen)
      _ => false
```

A purely declarative alternative like `known.group_by(.0 % p, .1).values.all(...)`
processes the entire barcode before failing on an early conflict, which was far
too slow for Part 2.  Because `fold` always consumes the entire sequence,
needing an early exit with carried state forced me to drop down to explicit
recursion.

**What I'd change:**

- Add a short-circuiting fold such as `try_fold(init, f)` (stopping early when
  `f` returns `none`, returning the final accumulator or `none`), or a lazy
  `scan` paired with `.all(...)` / `.first(...)`.
- For the common "no conflicting values per key" case specifically, a small
  helper or lazy grouping check would let `fits(p)` stay one line without giving
  up early exit.

### 4. Constraint propagation and optional-value ergonomics (Day 9)

[Day 9](../aoc-2026-day-09/) was my longest solution of the year at 54 lines,
and three small frictions compounded there:

- **Implicit `none`-filtering via pattern failure:** Writing
  `let f: bool = fact(p, d)`, `let rest: bool = if ... else none`, and
  `let [a, b] = ...` inside comprehensions relies on a failed `let` pattern
  silently skipping the iteration.  It is terse once you remember the rule, but
  even reading my own code back, it is easier to misread than an explicit
  filter.
- **No-truthiness verbosity on optional booleans:** Because `known.get(...)`
  returns `bool | none` and I intentionally left implicit truthiness out of
  Tinsel, my predicates ended up spelling out `== true` and `== false`
  repeatedly (`vs.count(_ == true)`, `known.get(edge(p, d)) == true`).
- **Whole-board recomputation in `fixpoint`:** Every iteration of `deduce`
  re-scans all `damaged` tiles, and every iteration of `close_off` recomputes
  `components` across the entire board from scratch.  For larger constraint
  propagation grids, lacking an incremental worklist costs both clarity and
  runtime.

**What I'd change:**

- Keep Tinsel's no-truthiness rule (it catches real bugs), but add an explicit
  `filter_map` / `keep_some` helper (or `some(x)` pattern) so skipping `none`
  reads intentionally rather than relying on type-annotation failure.
- Look into an incremental propagation primitive (e.g. a worklist-driven
  fixpoint where learning a new fact only re-checks affected neighbours) for
  grid CSP puzzles, or a faster incremental union-find (`joins` is already on my
  list in
  [`reference/next-steps.md`](https://github.com/clstrfsck/tinsel/blob/main/reference/next-steps.md)).

### 5. `rangeset` arithmetic and half-bounded clipping (Day 11)

`rangeset` turned [Day 11](../aoc-2026-day-11/) Part 2 (134 trillion valid
inputs) into a 21-line solution, so the friction here is pure polish.  Still,
every transformation had me unpacking `.ranges`, transforming endpoints
manually, and re-wrapping `rangeset(...)`:

```tinsel
undo(s, "acc = acc + {x:int}") = rangeset(s.ranges.map(r => r.min - x..r.max - x))
undo(s, "acc = {x:int} - acc") = rangeset(s.ranges.map(r => x - r.max..x - r.min))

holds(s, '<', y) = rangeset(s.ranges.map(r => r.min..min(r.max, y - 1)))
holds(s, '>', y) = rangeset(s.ranges.map(r => max(r.min, y + 1)..r.max))
```

Because `rangeset` forbids unbounded ranges, I couldn't express clipping by
`acc < y` or `acc > y` as an intersection with a half-open range.

**What I'd change:**

- Support affine arithmetic directly on `rangeset` (`s + k`, `s - k`, `k - s`,
  or `s.shift(k)` / `s.reflect(k)`).
- Add half-bounded clipping methods such as `s.below(y)` / `s.above(y)` (or
  support intersecting a `rangeset` with half-bounded ranges like `s & (..<y)`
  and `s & (y..)`).

### 6. Small graph and list-building conveniences (Days 6 and 12)

Two minor patterns stood out as slightly noisier than the code around them:

- **Undirected adjacency maps ([Day 6](../aoc-2026-day-06/)):** Turning an
  undirected edge list into an adjacency map meant manually emitting both
  directions (`for (x, y) in [(a, b), (b, a)]`) and piping into
  `.group_by(.0, .1)`.
- **Optional list elements ([Day 12](../aoc-2026-day-12/)):** Conditionally
  appending a single transition in `next` meant wrapping it in a singleton list:
  `++ (if p + side in layout then [((p + side, -side), 1)] else [])`.

**What I'd change:**

- Add a small `undirected(edges)` (or `adj(edges, directed: false)`) helper for
  building adjacency maps.
- Consider allowing a guard on list-literal elements or a concise helper so
  single conditional transitions don't need `++ (if ... then [x] else [])`.

## My priority order for next year

Based strictly on what 2026 actually demanded, two additions would pay for
themselves immediately:

1. **A built-in `astar` search function**, which gets rid of the
   potential-reweighting gymnastics I used on Day 10 and rounds out the classic
   `bfs` / `dijkstra` / `astar` trio for Advent of Code.
2. **Rationals and a sparse linear `solve`**, which would eliminate the largest
   block of hand-rolled algorithmic boilerplate in my entire 2026 set (Day 7)
   and remove the determinant-scaling hack on Day 6.

Everything else (`rangeset` helpers, `try_fold`, explicit `none` filtering, and
small graph helpers) is quality-of-life polish on top of a core that already
proved very productive under December conditions.
