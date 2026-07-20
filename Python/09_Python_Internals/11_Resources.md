# Resources — Python Internals

Curated, high-signal. This module rewards going to the source — literally.

---

## The CPython source (go read it)

- **CPython on GitHub** — https://github.com/python/cpython — the interpreter itself. Key files:
  - `Python/ceval.c` — the evaluation loop (the PVM). The heart of execution.
  - `Objects/object.c`, `Objects/listobject.c`, `Objects/dictobject.c`, `Objects/longobject.c` — object implementations; read the top comments.
  - `Objects/obmalloc.c` — pymalloc (arenas/pools/blocks).
  - `Modules/gcmodule.c` — the cyclic garbage collector.
  - `Include/object.h`, `Include/cpython/object.h` — the `PyObject`/`PyTypeObject` structs.
  - `Python/compile.c`, `Python/symtable.c` — compiler + symbol table.
  - `Lib/importlib/_bootstrap.py` — the import system.
- **Python Developer's Guide** — https://devguide.python.org/ — how CPython is organized, built, and developed. Read "Exploring CPython's Internals."
- **CPython internals docs** — https://docs.python.org/3/c-api/ — the C-API reference (`Py_INCREF`, object protocol).

## Official documentation

- **`gc` module** — https://docs.python.org/3/library/gc.html — the garbage collector interface.
- **`sys` module** — https://docs.python.org/3/library/sys.html — `getrefcount`, `getsizeof`, `intern`, `getrecursionlimit`.
- **`dis` module** — https://docs.python.org/3/library/dis.html — every opcode documented.
- **`tracemalloc`** — https://docs.python.org/3/library/tracemalloc.html — allocation tracking / leak finding.
- **`weakref`** — https://docs.python.org/3/library/weakref.html.
- **`symtable`** — https://docs.python.org/3/library/symtable.html.
- **Data model** — https://docs.python.org/3/reference/datamodel.html — object semantics.

## PEPs

- **PEP 659 — Specializing Adaptive Interpreter** — https://peps.python.org/pep-0659/ (3.11+ speedups).
- **PEP 703 — Making the GIL Optional** — https://peps.python.org/pep-0703/ (free-threaded build).
- **PEP 683 — Immortal Objects** — https://peps.python.org/pep-0683/ (part of no-GIL).
- **PEP 442 — Safe object finalization** — cycles with `__del__`.
- **PEP 3121 / 489** — module/extension internals.

## Books

- **"CPython Internals", Anthony Shaw** — *the* book for this module: a guided tour of the CPython source (compiler, eval loop, memory, GC, objects). If you buy one book, buy this.
- **"Fluent Python" (2nd ed.), Ramalho** — Ch. 6 (object references, mutability, GC), and the data-model chapters.
- **"High Performance Python", Gorelick & Ozsvald** — memory layout, `__slots__`, profiling — the practical side of internals.
- **"Inside the Python Virtual Machine", Obi Ike-Nwosu** (free online) — a focused VM/bytecode walkthrough.

## Talks & videos

- **Anthony Shaw — CPython internals talks** — the compiler, the eval loop, memory, visually.
- **Larry Hastings — "Python's Infamous GIL"** and **"Removing Python's GIL: The Gilectomy"** — deep GIL history and the removal attempt.
- **Sam Gross — free-threaded Python talks** — the person behind PEP 703, explaining no-GIL.
- **Brandon Rhodes — "The Dictionary Even Mightier"** / **"All Your Ducks In A Row"** — object/memory layout beautifully.
- **David Beazley — "Understanding the Python GIL"** — refcount → GIL, live.
- **"Memory Management in Python"** (various PyCon) — refcounting + GC + pymalloc explained.

## Tools to explore

- **`python -X importtime script.py`** — see import costs.
- **`PYTHONMALLOC=debug`** — allocator debugging (detects corruption).
- **`sys.settrace` / `dis(adaptive=True)`** — observe execution.
- **`objgraph`, `pympler`, `memory_profiler`, `py-spy`** — third-party memory/CPU profilers.
- **`tracemalloc`** — the built-in leak finder (use it in the exercises).

---

## Suggested reading order for THIS module

1. This module's `02_Theory.md` + `04_Internals.md` (all of it) — run every snippet in `03_Examples.md`.
2. Watch **David Beazley's GIL talk** (refcount → GIL) and a **Brandon Rhodes** object-layout talk.
3. Read **"CPython Internals" (Anthony Shaw)** — at least the memory/GC and eval-loop chapters.
4. Open `Include/object.h` and `Python/ceval.c` on GitHub — read the top comments; find `LOAD_FAST`/`BINARY_OP`.
5. Read the **`gc`** and **`tracemalloc`** docs; do the leak-hunting exercises.
6. Skim **PEP 659** (adaptive interpreter) and **PEP 703** (no-GIL) for where CPython is going.

> **Highest-leverage:** **"CPython Internals" by Anthony Shaw** (the guided source tour) + **Beazley's GIL talk** + actually opening `ceval.c` and `object.h`. Reading the real interpreter, even a little, converts abstract knowledge into the unbluffable understanding senior interviews probe for.
