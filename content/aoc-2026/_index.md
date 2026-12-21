+++
title = "Advent of Code 2026 in Tinsel"
readingTime = false
dateFormat = "\u0020"
+++

{{< figure src="/images/tinsel-logo.png" alt="The Tinsel logo: a green letter T wrapped in silver tinsel" class="center" width="180" link="https://github.com/clstrfsck/tinsel" >}}

For Advent of Code 2026, I took a different tack from [last year](../aoc-2025/):
instead of using a different language for each day, I solved all twelve puzzles
in [Tinsel](https://github.com/clstrfsck/tinsel), a small, pure, dynamically
typed functional language I built specifically for Advent of Code.

If you're curious about the language itself, everything lives in the
[Tinsel repository](https://github.com/clstrfsck/tinsel) on GitHub, including
its syntax, standard library, tutorial, and Cranelift-based native compiler.
These writeups focus on the puzzles and the algorithms behind the solutions.

To keep things reasonably honest, the language specification and compiler were
frozen on 21 November 2026, ten days before Advent of Code began (with the last
spec edit on 19 November and the final change to `src/` on 21 November).  Every
feature idea that came up during December was deferred to
[`reference/next-steps.md`](https://github.com/clstrfsck/tinsel/blob/main/reference/next-steps.md), so none of the 2026 puzzles had any language or
library changes tailored to them.

Here are the solutions:

- [Day 1— Dusty Shed](aoc-2026-day-01/)
- [Day 2— Fulminating Farmland](aoc-2026-day-02/)
- [Day 3— Foggy Forest](aoc-2026-day-03/)
- [Day 4— Perilous Pier](aoc-2026-day-04/)
- [Day 5— Rhythmic Factory](aoc-2026-day-05/)
- [Day 6— Obscured Airfield](aoc-2026-day-06/)
- [Day 7— Lava Flows](aoc-2026-day-07/)
- [Day 8— Word Pass](aoc-2026-day-08/)
- [Day 9— Peaceful Parlor](aoc-2026-day-09/)
- [Day 10— Icy Expanse](aoc-2026-day-10/)
- [Day 11— Sprawling Warehouse](aoc-2026-day-11/)
- [Day 12— Unfathomable Workshop](aoc-2026-day-12/)

After finishing all twelve days on the frozen compiler, I also wrote up a short
[retrospective](aoc-2026-retrospective/) looking at where Tinsel felt smooth,
where it caused friction, and what language or library additions might help next
year.

A heartfelt thank you goes out, again, to Eric Wastl for his unwavering
dedication to this annual event, which continues to be a highlight of the
software development calendar for me.
