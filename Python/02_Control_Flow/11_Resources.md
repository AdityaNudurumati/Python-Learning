# Resources — Control Flow

Curated, high-signal. Primary sources first.

---

## Official documentation

- **Control flow tools (Tutorial §4)** — https://docs.python.org/3/tutorial/controlflow.html — `if`, `for`, `range`, `break`/`continue`/`else`, `match`. Read this first.
- **`match` statement tutorial (§4.6)** — https://docs.python.org/3/tutorial/controlflow.html#match-statements — the official intro to pattern matching.
- **Compound statements reference** — https://docs.python.org/3/reference/compound_stmts.html — the authoritative grammar for `if`/`while`/`for`/`match`.
- **Iterator protocol** — https://docs.python.org/3/library/stdtypes.html#iterator-types and https://docs.python.org/3/glossary.html#term-iterator — iterable vs iterator.
- **Built-in functions** — https://docs.python.org/3/library/functions.html — `range`, `enumerate`, `zip`, `reversed`, `sorted`, `iter`, `next`, `any`, `all`, `map`, `filter`.
- **`itertools`** — https://docs.python.org/3/library/itertools.html — the toolbox for advanced looping (`count`, `cycle`, `chain`, `groupby`, `product`, `combinations`). Deep dive in Module 03/04.

## PEPs (the design docs)

- **PEP 634 — Structural Pattern Matching: Specification** — https://peps.python.org/pep-0634/
- **PEP 636 — Pattern Matching Tutorial** — https://peps.python.org/pep-0636/ — the most readable `match` guide anywhere.
- **PEP 3136** — (rejected) labeled break/continue — read to understand *why* Python uses functions/return instead.
- **PEP 572 — the walrus operator `:=`** — https://peps.python.org/pep-0572/ — assignment expressions in conditions/comprehensions.

## Books

- **"Fluent Python" (2nd ed.), Ramalho** — Ch. 17 (iterators, generators) explains the protocol behind `for` beautifully; Ch. on pattern matching covers `match` in depth.
- **"Python Distilled", Beazley** — crisp coverage of control flow and iteration.
- **"Effective Python", Slatkin** — items on `enumerate`, `zip`, avoiding `else` after loops when it confuses, and comprehension over loops.

## Talks & videos

- **Raymond Hettinger — "Transforming Code into Beautiful, Idiomatic Python"** (PyCon 2013) — the canonical talk on Pythonic looping (`enumerate`, `zip`, `for/else`, dict dispatch). *Watch this for this module.*
- **PyCon pattern-matching talks (2021+)** — search "structural pattern matching Python" for post-3.10 walkthroughs.

## Interactive practice

- **Python Tutor** — https://pythontutor.com/ — step through loops and watch the iterator advance; great for off-by-one debugging.
- **LeetCode "Top Interview 150"** — most early problems are pure control-flow drills.
- **Exercism (Python track)** — loop/conditional exercises with mentor feedback.
- **Advent of Code** — https://adventofcode.com/ — outstanding loop/parsing practice; start with early days of any year.

---

## Suggested reading order for THIS module

1. Official **Tutorial §4** (control flow) end to end.
2. This module's `02_Theory.md`, then reproduce the `for/else` prime example in **Python Tutor**.
3. **PEP 636** (pattern matching tutorial) — the friendliest `match` explanation.
4. Watch **Hettinger's "Idiomatic Python"** talk.
5. Read this module's `04_Internals.md` and run the `dis` snippets to *see* `FOR_ITER`.
6. Practice on **LeetCode Top 150** early problems + a few **Advent of Code** days.

> **The highest-leverage resources here:** Hettinger's idiomatic-Python talk (for *how to loop like a pro*) and PEP 636 (for `match`). Together they cover the two things interviewers most want to see: Pythonic iteration and modern pattern matching.
