# Module 02 — Control Flow

> **Goal:** Learn how programs *make decisions* and *repeat work* — the two mechanisms that turn a list of statements into an algorithm. You will master branching (`if`/`elif`/`else`, `match`), looping (`for`, `while`), the loop-control keywords, and the Pythonic idioms (`enumerate`, `zip`, comprehension-friendly patterns) that separate beginner loops from professional ones.

---

## Why this module exists

A program that runs top to bottom with no decisions and no repetition can only do one fixed thing. **Control flow is where logic lives.** Every algorithm — searching, sorting, training a model epoch by epoch, retrying a failed API call — is built from branches and loops. Writing them *correctly* (right boundary conditions) and *Pythonically* (idioms, not C-style index fiddling) is a daily skill and a constant interview focus.

---

## Learning objectives

By the end you will be able to:

1. Write clear `if`/`elif`/`else` chains and reason about **truthiness**.
2. Use the **conditional (ternary) expression** appropriately.
3. Write `for` loops over any **iterable** and understand what iteration really does.
4. Write `while` loops with correct **termination** conditions.
5. Use `break`, `continue`, and `pass` correctly — and the surprising **`for/while ... else`**.
6. Iterate Pythonically with `range`, `enumerate`, `zip`, `reversed`, `sorted`.
7. Handle **nested loops** and know how to break out cleanly.
8. Use **structural pattern matching** (`match`/`case`, PEP 634) with capture, guards, and destructuring.
9. Understand loop **performance** and why Python loops are slow (→ vectorize later).

---

## Prerequisites

- [Module 00](../00_Python_for_AI_Engineers/) and [Module 01](../01_Python_Fundamentals/) (truthiness, types, the object model).

---

## Concept map

```
                          CONTROL FLOW
                               │
       ┌───────────────────────┼───────────────────────┐
       ▼                       ▼                       ▼
   BRANCHING                LOOPING                PATTERN MATCHING
   ┌──────────┐         ┌──────────────┐          ┌──────────────┐
   │ if       │         │ for (over    │          │ match / case │
   │ elif     │         │   iterables) │          │ literals     │
   │ else     │         │ while        │          │ capture      │
   │ truthy   │         │ break        │          │ guards (if)  │
   │ ternary  │         │ continue     │          │ destructuring│
   │          │         │ pass         │          │ class/mapping│
   │          │         │ loop-else    │          │ patterns     │
   └──────────┘         │ enumerate/zip│          └──────────────┘
                        │ nested loops │
                        └──────────────┘
```

---

## How to work through this module

| Order | File | Focus |
|-------|------|-------|
| 1 | `02_Theory.md` | Branching, loops, iteration protocol, match. |
| 2 | `03_Examples.md` | Type each; predict output. |
| 3 | `04_Internals.md` | How `for` really works (iterators + bytecode). |
| 4 | `05_CommonMistakes.md` | Off-by-one, infinite loops, mutation-during-iteration. |
| 5 | `06_BestPractices.md` | Pythonic looping; when to use `match`. |
| 6 | `07_CheatSheet.md` | Revision. |
| 7 | `09_CodingExercises.md` | Patterns, grids, FizzBuzz-family, LeetCode. |
| 8 | `08_InterviewQuestions.md` | loop-else, match, complexity. |
| 9 | `10_CapstoneProjects.md` | Build the "Text Adventure Engine" capstone. |
| 10 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 02 when you can, without notes:

1. Explain what `for x in obj:` does under the hood (calls `iter()`, then `next()` until `StopIteration`).
2. Rewrite a C-style `for i in range(len(x))` loop into an idiomatic `enumerate`/`zip` form.
3. Explain and use `for ... else` correctly (the `else` runs if no `break`).
4. Write a `match` statement with a capture pattern, a guard, and a destructuring pattern.
5. Fix an off-by-one and an infinite loop by reasoning about boundary/termination conditions.

Tick Module 02 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
