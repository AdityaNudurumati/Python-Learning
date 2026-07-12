# Resources — Advanced Python

Curated, high-signal. Primary sources first.

---

## Official documentation

- **`asyncio`** — https://docs.python.org/3/library/asyncio.html — the event loop, coroutines, tasks, `gather`, `TaskGroup`, queues. Start with "Coroutines and Tasks."
- **`threading`** — https://docs.python.org/3/library/threading.html — threads, locks, events.
- **`multiprocessing`** — https://docs.python.org/3/library/multiprocessing.html — processes, pools, queues, shared memory.
- **`concurrent.futures`** — https://docs.python.org/3/library/concurrent.futures.html — Thread/Process pool executors.
- **`typing`** — https://docs.python.org/3/library/typing.html — the full type system; generics, Protocol, TypeVar.
- **`dataclasses`** — https://docs.python.org/3/library/dataclasses.html — fields, options, `__post_init__`.
- **`weakref`** — https://docs.python.org/3/library/weakref.html.
- **`contextvars`** — https://docs.python.org/3/library/contextvars.html.
- **`cProfile` / `timeit`** — https://docs.python.org/3/library/profile.html, https://docs.python.org/3/library/timeit.html.
- **The GIL (glossary)** — https://docs.python.org/3/glossary.html#term-global-interpreter-lock.

## PEPs

- **PEP 703 — Making the GIL Optional (free-threaded)** — https://peps.python.org/pep-0703/. The future of Python concurrency.
- **PEP 492 — `async`/`await`** — https://peps.python.org/pep-0492/.
- **PEP 3156 — asyncio** — the original design.
- **PEP 654 — Exception Groups / `except*`** — https://peps.python.org/pep-0654/ (used with TaskGroup).
- **PEP 557 — Data Classes** — https://peps.python.org/pep-0557/.
- **PEP 484 / 544 / 585 / 604 / 612 / 695** — the typing evolution (hints, Protocols, built-in generics, `X | Y`, ParamSpec, type-parameter syntax).

## Books

- **"Fluent Python" (2nd ed.), Ramalho** — Part V (concurrency: `concurrent.futures`, asyncio) and the typing/dataclass chapters. The best single reference for this module.
- **"Using Asyncio in Python", Caleb Hattingh** — a focused, practical asyncio book.
- **"High Performance Python" (2nd ed.), Gorelick & Ozsvald** — profiling, memory, concurrency, C extensions. Essential for the optimization half.
- **"Robust Python", Viafore** — the typing/dataclasses discipline for maintainable code.
- **"Effective Python", Slatkin** — items on concurrency, `concurrent.futures`, dataclasses, and type hints.

## Talks & videos

- **David Beazley — "Understanding the Python GIL"** (PyCon 2010) — the definitive GIL talk. *Watch this.*
- **David Beazley — "Python Concurrency From the Ground Up"** (PyCon 2015) — builds threads/async from scratch live. *Also essential.*
- **David Beazley — "Die Threads" / "Build Your Own Async"** — coroutines and event loops demystified.
- **Łukasz Langa — asyncio talks** — practical async patterns from a core dev.
- **Raymond Hettinger — "Thinking about Concurrency"** — clear mental models for locks/queues.
- **"Faster CPython" & no-GIL updates** — track the free-threaded build's progress.

## Practice

- **Build the async job queue** (capstone) — nothing teaches asyncio like it.
- **`mypy --strict`** on a real project — find where your types are loose.
- **Profile a real script** with `cProfile` + `snakeviz` (a visual profiler).
- **Exercism / async tutorials** — small, focused async exercises.

---

## Suggested reading order for THIS module

1. Watch **Beazley's "Understanding the Python GIL"** — grounds everything.
2. This module's `02_Theory.md` + `04_Internals.md`.
3. Official **asyncio "Coroutines and Tasks"** docs, then write the fetch exercise.
4. Watch **Beazley's "Python Concurrency From the Ground Up."**
5. **Fluent Python** Part V (concurrency) + the dataclass/typing chapters.
6. Read the **`typing`** and **`dataclasses`** docs while doing the exercises; run `mypy --strict`.
7. **High Performance Python** for the profiling/optimization workflow.

> **Highest-leverage:** Beazley's two concurrency talks (the GIL and building async from scratch) — they make the single most-asked Python interview topic *intuitive*. Pair them with hands-on `asyncio` + `mypy --strict` and you'll operate at senior level on concurrency and typing.
