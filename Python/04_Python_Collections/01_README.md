# Module 04 — Python Collections

> **Goal:** Master Python's built-in containers — `list`, `tuple`, `set`, `frozenset`, `dict` — not just their APIs but their **internal data structures** (dynamic arrays, hash tables) and the **time complexity** of every operation. Then master the `collections` module (`deque`, `Counter`, `defaultdict`, `OrderedDict`, `ChainMap`, `namedtuple`) and the specialist tools `heapq`, `bisect`, and `array`. Choosing the right container is the difference between an O(n²) solution and an O(n) one — the single most common source of "why is my code slow?" and a constant interview theme.

---

## Why this module exists

90% of real Python code is moving data through containers. If you reach for a `list` when you need a `set`, membership tests go from O(1) to O(n) and your program crawls. If you build a frequency table by hand instead of using `Counter`, you write more code and more bugs. Interviewers at every top company probe container complexity ("how would you make this O(n)?"). This module makes the right container *obvious* and the wrong one *painful to justify*.

---

## Learning objectives

By the end you will be able to:

1. Explain how a **`list` is a dynamic array** (contiguous pointers, over-allocation, amortized O(1) append).
2. Explain how **`dict` and `set` are hash tables** (hashing, collisions, open addressing, the compact dict, insertion order).
3. State the **time and space complexity** of every common operation on every container.
4. Choose the **right container** for a task by complexity and semantics.
5. Use **comprehensions** (list/dict/set/generator) fluently and know when *not* to.
6. Use every `collections` type: **`deque`, `Counter`, `defaultdict`, `OrderedDict`, `ChainMap`, `namedtuple`**.
7. Use **`heapq`** for priority queues and **`bisect`** for sorted-list operations.
8. Know when the `array` module (or NumPy) beats a `list` for numeric data.
9. Reason about **hashability** and why mutable objects can't be keys/elements.

---

## Prerequisites

- [Module 01](../01_Python_Fundamentals/) (mutability, hashability, identity), [Module 02](../02_Control_Flow/) (iteration), [Module 03](../03_Functions/) (comprehensions build on generators).

---

## Concept map

```
                            PYTHON COLLECTIONS
                                   │
        ┌──────────────┬───────────┼────────────┬──────────────┐
        ▼              ▼           ▼            ▼              ▼
   SEQUENCES       HASH-BASED   COMPREHENSIONS collections   SPECIALIST
                                              MODULE          TOOLS
   ┌──────────┐   ┌──────────┐  ┌──────────┐ ┌──────────┐  ┌──────────┐
   │ list     │   │ dict     │  │ list     │ │ deque    │  │ heapq    │
   │ (dynamic │   │ (hash    │  │ set      │ │ Counter  │  │ (priority│
   │  array)  │   │  table,  │  │ dict     │ │defaultdict│ │  queue)  │
   │ tuple    │   │  compact)│  │ generator│ │OrderedDict│ │ bisect   │
   │(immutable)│  │ set      │  │          │ │ ChainMap │  │ (sorted) │
   │          │   │ frozenset│  │          │ │namedtuple│  │ array    │
   └──────────┘   └──────────┘  └──────────┘ └──────────┘  └──────────┘
```

---

## How to work through this module (numbered = study order)

| Order | File | Focus |
|-------|------|-------|
| 1 | `01_README.md` | This overview. |
| 2 | `02_Theory.md` | Containers + when to use each; complexity. |
| 3 | `03_Examples.md` | Type each; build with every container. |
| 4 | `04_Internals.md` | Dynamic arrays & hash tables in CPython. |
| 5 | `05_CommonMistakes.md` | Wrong container, mutation traps, default dict pitfalls. |
| 6 | `06_BestPractices.md` | Choosing containers; comprehension style. |
| 7 | `07_CheatSheet.md` | The complexity table — memorize it. |
| 8 | `08_InterviewQuestions.md` | Complexity & container-choice questions. |
| 9 | `09_CodingExercises.md` | Counter/dict/heap/bisect + LeetCode. |
| 10 | `10_CapstoneProjects.md` | Build the "In-Memory Database" capstone. |
| 11 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 04 when you can, without notes:

1. Recite the complexity of `list.append`, `list.insert(0,...)`, `x in list`, `x in set`, `dict[key]`, `deque.appendleft`.
2. Explain why `dict`/`set` lookups are O(1) and what breaks that (bad hashes → O(n)).
3. Solve "count frequencies" with `Counter` and "group items" with `defaultdict(list)` instantly.
4. Explain amortized O(1) list append via over-allocation.
5. Pick `deque` vs `list`, `set` vs `list`, `heapq` vs `sorted` for a given problem and justify by complexity.

Tick Module 04 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
