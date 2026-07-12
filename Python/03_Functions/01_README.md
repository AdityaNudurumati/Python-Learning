# Module 03 — Functions

> **Goal:** Master the function — Python's primary unit of abstraction and reuse — all the way from "how do I pass arguments" to closures, decorators, generators, and functional programming. Functions in Python are **first-class objects**, and that single fact unlocks decorators, callbacks, higher-order functions, and most of the elegant patterns you'll use in AI code (think PyTorch hooks, LangChain tools, FastAPI route decorators).

---

## Why this module exists

Everything you build is made of functions. But most beginners use only 20% of what Python functions offer. The other 80% — `*args`/`**kwargs`, closures, decorators, generators — is exactly what appears in real codebases and interviews. A decorator wraps every FastAPI route; a generator streams a billion-row dataset without loading it into RAM; a closure captures configuration; `functools.reduce`/`map`/`filter` express transformations declaratively. This module takes you from *calling* functions to *engineering* with them.

---

## Learning objectives

By the end you will be able to:

1. Define functions and distinguish **parameters vs arguments**.
2. Use **positional, keyword, default, `*args`, `**kwargs`, keyword-only, and positional-only** parameters correctly.
3. Explain why functions are **first-class objects** and use them as values.
4. Write and reason about **`lambda`** expressions and when *not* to use them.
5. Understand and build **closures** (and the cell/free-variable mechanism).
6. Write **decorators** (with `functools.wraps`), including parametrized and stacked decorators.
7. Use **recursion** correctly, know the recursion limit, and when to prefer iteration.
8. Build **generators** with `yield`, understand lazy evaluation, and the **iterator protocol**.
9. Use **higher-order functions** (`map`, `filter`, `reduce`, `sorted(key=...)`) and functional idioms.
10. Reason about **scope in functions** (LEGB, `nonlocal`) — the foundation of closures.

---

## Prerequisites

- [Module 01](../01_Python_Fundamentals/) (objects, scope/LEGB, mutability) and [Module 02](../02_Control_Flow/) (the iterator protocol — generators build on it).

---

## Concept map

```
                              FUNCTIONS
                                  │
     ┌──────────────┬────────────┼─────────────┬──────────────┐
     ▼              ▼            ▼             ▼              ▼
   BASICS        ARGUMENTS   FIRST-CLASS    CLOSURES &     LAZY /
                             & FUNCTIONAL   DECORATORS     GENERATORS
  ┌─────────┐  ┌──────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
  │ def     │  │positional│ │funcs as   │ │closures   │ │yield      │
  │ return  │  │keyword   │ │values     │ │free vars  │ │generators │
  │ params  │  │default   │ │lambda     │ │cells      │ │gen exprs  │
  │ docstr  │  │*args     │ │map/filter │ │nonlocal   │ │iterators  │
  │ scope   │  │**kwargs  │ │reduce     │ │decorators │ │lazy eval  │
  │         │  │kw-only / │ │sorted key │ │@wraps     │ │yield from │
  │         │  │pos-only  │ │HOFs       │ │parametric │ │send/close │
  └─────────┘  └──────────┘ └───────────┘ └───────────┘ └───────────┘
```

---

## How to work through this module

| Order | File | Focus |
|-------|------|-------|
| 1 | `02_Theory.md` | Read fully — closures/decorators/generators are dense. |
| 2 | `03_Examples.md` | Type each; build a real decorator and generator. |
| 3 | `04_Internals.md` | Cells, code objects, frames, generator state machine. |
| 4 | `05_CommonMistakes.md` | Mutable defaults, late binding, `@wraps`, exhausted generators. |
| 5 | `06_BestPractices.md` | Signatures, when lambda/decorator/generator. |
| 6 | `07_CheatSheet.md` | Revision. |
| 7 | `09_CodingExercises.md` | Decorators, generators, recursion, LeetCode. |
| 8 | `08_InterviewQuestions.md` | Closures, decorators, generators — heavily tested. |
| 9 | `10_CapstoneProjects.md` | Build the "Mini Web Framework" capstone. |
| 10 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 03 when you can, without notes:

1. Write a decorator that logs a function's name, arguments, and runtime, using `functools.wraps`.
2. Explain the mutable-default-argument and late-binding-closure traps and fix both.
3. Write a generator that streams a large file line by line and explain why it's memory-efficient.
4. Explain what a closure is and inspect its `__closure__` cells.
5. Rewrite an imperative transform as `map`/`filter`/comprehension and discuss readability.

Tick Module 03 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
