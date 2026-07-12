# Module 06 — Exception Handling

> **Goal:** Learn to write code that fails *safely and clearly* — detecting errors, responding appropriately, and always releasing resources. Master `try/except/else/finally`, the exception hierarchy, custom exceptions, exception chaining, the **EAFP** philosophy, and **context managers** (`with`). Robust error handling is what separates a script that crashes cryptically from production software that degrades gracefully and logs actionably — a core review criterion at every top company.

---

## Why this module exists

Every real program meets the unexpected: a missing file, a bad API response, a malformed input, a dropped connection. Code that ignores this is fragile; code that handles it thoughtfully is *reliable*. Exceptions are Python's mechanism for separating the "happy path" from error handling, and context managers guarantee cleanup even when things go wrong. In ML/AI systems — long training runs, flaky network calls to model APIs, huge files — getting this right is the difference between a job that recovers and one that silently corrupts data at 3 a.m.

---

## Learning objectives

By the end you will be able to:

1. Explain what an **exception** is and read the **exception hierarchy**.
2. Use `try` / `except` / `else` / `finally` correctly, including catching *specific* exceptions.
3. **Raise** and **re-raise** exceptions, and use **exception chaining** (`raise ... from ...`).
4. Define and use **custom exception** classes with a sensible hierarchy.
5. Choose between **EAFP** ("ask forgiveness") and **LBYL** ("look before you leap") — and know why Python prefers EAFP.
6. **Log** exceptions with tracebacks instead of swallowing them.
7. Use **assertions** correctly (and know why they're *not* error handling).
8. Write and use **context managers** — class-based (`__enter__`/`__exit__`) and `@contextmanager`.
9. Guarantee **resource cleanup** (files, locks, connections) with `with`.
10. Understand **exception groups** and `except*` (PEP 654, 3.11+) for concurrent errors.

---

## Prerequisites

- [Module 03](../03_Functions/) (functions, generators — `@contextmanager` uses them), [Module 05](../05_Object_Oriented_Programming/) (exceptions and context managers are classes).

---

## Concept map

```
                        EXCEPTION HANDLING
                               │
      ┌────────────────┬───────┼────────────┬─────────────────┐
      ▼                ▼       ▼            ▼                 ▼
   THE MODEL      CATCHING   RAISING     CUSTOM            RESOURCE
                             & CHAINING  EXCEPTIONS        MANAGEMENT
  ┌───────────┐  ┌────────┐ ┌─────────┐ ┌───────────┐   ┌────────────┐
  │exception  │  │try     │ │raise    │ │class MyErr│   │with stmt   │
  │hierarchy  │  │except  │ │raise    │ │(Exception)│   │__enter__/  │
  │EAFP vs    │  │else    │ │  from   │ │hierarchy  │   │ __exit__   │
  │  LBYL     │  │finally │ │re-raise │ │for a lib  │   │contextlib  │
  │traceback  │  │specific│ │         │ │           │   │@contextmgr │
  │           │  │ excepts│ │         │ │           │   │cleanup     │
  └───────────┘  └────────┘ └─────────┘ └───────────┘   └────────────┘
                                          + assertions, logging, except* groups
```

---

## How to work through this module (numbered = study order)

| Order | File | Focus |
|-------|------|-------|
| 1 | `01_README.md` | This overview. |
| 2 | `02_Theory.md` | Model, try/except/else/finally, custom, context managers. |
| 3 | `03_Examples.md` | Type each; write real handlers + context managers. |
| 4 | `04_Internals.md` | Traceback objects, exception propagation, `with` desugaring. |
| 5 | `05_CommonMistakes.md` | Bare except, swallowing, resource leaks. |
| 6 | `06_BestPractices.md` | Specific exceptions, fail loud, cleanup. |
| 7 | `07_CheatSheet.md` | Syntax + hierarchy reference. |
| 8 | `08_InterviewQuestions.md` | EAFP, chaining, context managers. |
| 9 | `09_CodingExercises.md` | Robust functions + context managers. |
| 10 | `10_CapstoneProjects.md` | Build the "Resilient Pipeline" capstone. |
| 11 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 06 when you can, without notes:

1. Write a `try/except/else/finally` that catches *specific* exceptions and always cleans up.
2. Define a small custom exception hierarchy for a library.
3. Explain EAFP vs LBYL and why Python favors EAFP, with an example.
4. Write both a class-based and a `@contextmanager` context manager.
5. Explain exception chaining and when to use `raise ... from ...`.

Tick Module 06 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
