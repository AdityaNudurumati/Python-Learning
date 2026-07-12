# Module 08 — Advanced Python

> **Goal:** Master the features that separate intermediate from expert Python: **concurrency** (threads, processes, `asyncio`, the GIL), **the modern typing system** (`typing`, `Protocol`, generics, dataclasses), and **performance & memory** tools (`__slots__`, weak references, profiling). These are exactly the topics that dominate senior interviews and that you *need* for real AI systems — async API servers calling LLMs, parallel data loaders feeding a GPU, typed pipelines that catch bugs before they cost a training run.

---

## Why this module exists

By now you can write correct Python. This module makes it *fast*, *concurrent*, *type-safe*, and *memory-efficient* — the properties production systems demand. The GIL is the most-asked Python interview question; asyncio powers modern web/LLM backends; type hints + `mypy` catch bugs at scale; dataclasses remove boilerplate. Understanding when to use threads vs processes vs async — and *why* — is a defining senior skill.

---

## Learning objectives

By the end you will be able to:

1. Explain the **GIL** precisely and its consequences for parallelism.
2. Choose correctly between **threading, multiprocessing, and asyncio** for a task.
3. Write **`async`/`await`** code and understand the event loop, tasks, and `gather`.
4. Use **`concurrent.futures`** (Thread/Process pools) for simple parallelism.
5. Use **`dataclasses`** (and know `attrs`/`pydantic`) to model data without boilerplate.
6. Use the **`typing`** system: generics, `TypeVar`, `Optional`, `Union`/`|`, `Callable`, `Protocol`.
7. Explain **structural typing** (`Protocol`) vs nominal (ABC).
8. Use **`__slots__`**, **weak references**, and understand their memory impact.
9. **Profile** and **optimize** Python code methodically (not by guessing).
10. Use **coroutines**, **context variables**, and structured concurrency (`TaskGroup`).

---

## Prerequisites

- [Module 03](../03_Functions/) (generators/coroutines underlie async), [Module 05](../05_Object_Oriented_Programming/) (classes, descriptors — dataclasses/typing build on them), [Module 06](../06_Exception_Handling/) (context managers, exception groups).

---

## Concept map

```
                          ADVANCED PYTHON
                                │
      ┌───────────────┬─────────┼──────────┬──────────────────┐
      ▼               ▼         ▼          ▼                  ▼
   CONCURRENCY     THE GIL   TYPING &    MEMORY &           MODELING
   MODELS                    GENERICS    PERFORMANCE        DATA
  ┌──────────┐  ┌─────────┐  ┌────────┐ ┌───────────┐    ┌────────────┐
  │threading │  │one thread│ │type    │ │__slots__  │    │dataclasses │
  │multiproc │  │  runs    │ │hints   │ │weakref    │    │(frozen,    │
  │asyncio   │  │  bytecode│ │TypeVar │ │profiling  │    │ slots,     │
  │concurrent│  │  at once │ │Generic │ │cProfile   │    │ post_init) │
  │.futures  │  │why: refct│ │Protocol│ │memory     │    │attrs/      │
  │coroutines│  │no-GIL3.13│ │Optional│ │optimize   │    │pydantic    │
  └──────────┘  └─────────┘  └────────┘ └───────────┘    └────────────┘
```

---

## How to work through this module (numbered = study order)

| Order | File | Focus |
|-------|------|-------|
| 1 | `01_README.md` | This overview. |
| 2 | `02_Theory.md` | Concurrency, GIL, typing, dataclasses, memory. |
| 3 | `03_Examples.md` | Type each; run async + parallel code. |
| 4 | `04_Internals.md` | GIL mechanics, event loop, `__slots__`, refcounts. |
| 5 | `05_CommonMistakes.md` | Blocking the loop, GIL misuse, mutable dataclass defaults. |
| 6 | `06_BestPractices.md` | When each concurrency model; typing discipline. |
| 7 | `07_CheatSheet.md` | async/typing/dataclass reference. |
| 8 | `08_InterviewQuestions.md` | GIL, async, typing — heavily tested. |
| 9 | `09_CodingExercises.md` | Async scrapers, parallel pipelines, typed code. |
| 10 | `10_CapstoneProjects.md` | Build the "Async Job Queue" capstone. |
| 11 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 08 when you can, without notes:

1. Explain the GIL and correctly pick threads/processes/async for CPU-bound vs I/O-bound work.
2. Write an async function that fetches many URLs concurrently with `asyncio.gather`.
3. Parallelize a CPU-bound task with `ProcessPoolExecutor` and explain the speedup.
4. Define a `@dataclass` (frozen, slotted) and a `Protocol`, and type a generic function.
5. Profile a slow function and optimize it based on the data.

Tick Module 08 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
