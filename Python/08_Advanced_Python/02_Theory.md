# Theory — Advanced Python

The expert tier: concurrency (and the GIL that shapes it), the typing system, dataclasses, and memory/performance. Read in sittings; each topic is deep.

---

## 1. The GIL — the fact that shapes Python concurrency

**Definition.** The **Global Interpreter Lock** is a mutex in CPython that permits **only one thread to execute Python bytecode at a time**. Even on a 32-core machine, pure-Python code runs on effectively one core at once.

### Why it exists / problem it solves
CPython manages memory with **reference counting** (Module 09). Incrementing/decrementing refcounts must be atomic, or concurrent threads corrupt memory. The GIL is the simplest way to guarantee that safety while keeping single-threaded code fast. It trades multi-core Python parallelism for implementation simplicity and single-thread speed.

### Consequences (the whole point)
```
   CPU-BOUND pure Python + threads  →  NO speedup (GIL serializes them)
   I/O-BOUND + threads              →  YES speedup (GIL released while waiting)
   CPU-BOUND + processes            →  YES speedup (each process has its own GIL)
   CPU-BOUND in C (NumPy)           →  YES speedup (C code releases the GIL)
```
The GIL is released during I/O (network, disk) and by C extensions doing heavy compute (NumPy, PyTorch). So threads help *I/O-bound* work; for *CPU-bound* pure Python you need **processes** or **C**.

### The future
CPython 3.13+ ships an experimental **free-threaded (no-GIL) build** (PEP 703). It's not the default yet, but the GIL's decades-long reign is beginning to end. Know it's coming; know why it's hard (refcount safety, single-thread performance, C-extension compatibility).

> **Interview soundbite:** *"The GIL lets one thread run bytecode at a time because CPython's reference counting isn't thread-safe. So threads help I/O-bound work — the GIL is released while waiting — but not CPU-bound pure-Python work, where you use multiprocessing or drop to C. A no-GIL build is arriving in 3.13+."*

---

## 2. Concurrency models — threading, multiprocessing, asyncio

Three tools; pick by workload.

```
                    ┌─────────────────────────────────────────┐
                    │           IS THE WORK...                 │
                    └───────────────────┬─────────────────────┘
              I/O-BOUND                 │                CPU-BOUND
         (network, disk, DB)            │           (compute, crunching)
                    │                   │                   │
         ┌──────────┴──────┐            │                   ▼
         ▼                 ▼            │            multiprocessing /
     asyncio            threading       │            ProcessPoolExecutor
   (many tasks,       (fewer tasks,     │            (sidesteps the GIL)
    one thread,        blocking libs)   │            or NumPy/C
    cooperative)                        │
```

### Threading
Multiple threads in one process, sharing memory. Good for **I/O-bound** concurrency with blocking libraries. Limited by the GIL for CPU work. Risks: shared-state races → need locks. Use `threading` or `ThreadPoolExecutor`.

### Multiprocessing
Multiple **processes**, each with its own Python interpreter and GIL → **true parallelism** for CPU-bound work. Cost: higher memory, and data must be **pickled** to cross process boundaries (IPC overhead). Use `multiprocessing` or `ProcessPoolExecutor`.

### asyncio
**Single-threaded cooperative concurrency.** One thread runs an **event loop** that juggles thousands of tasks; each `await` voluntarily yields control while waiting on I/O, letting other tasks run. Ideal for **high-concurrency I/O** (thousands of network calls — e.g. an API server calling LLMs). No GIL contention (one thread) and no thread overhead, but a single blocking call stalls *everything*.

| Model | Parallelism | Best for | Cost |
|-------|-------------|----------|------|
| threading | concurrent, not parallel (GIL) | I/O-bound, blocking libs | races/locks |
| multiprocessing | true parallel | CPU-bound | memory + pickling |
| asyncio | concurrent, one thread | massive I/O concurrency | needs async libs; no blocking |

---

## 3. asyncio in depth

**Coroutine:** a function defined with `async def`; calling it returns a coroutine object that does nothing until awaited or scheduled. `await` suspends the coroutine until the awaited thing completes, yielding control to the event loop.

```python
import asyncio

async def fetch(url):
    print(f"start {url}")
    await asyncio.sleep(1)      # simulates I/O; yields control here
    print(f"done {url}")
    return f"data:{url}"

async def main():
    # run three concurrently — total ~1s, not 3s
    results = await asyncio.gather(fetch("a"), fetch("b"), fetch("c"))
    print(results)

asyncio.run(main())             # the entry point: creates the loop, runs main
```

### The event loop
```
   event loop
     ├─ task A ──await I/O──▶ (suspended, loop moves on)
     ├─ task B ──await I/O──▶ (suspended)
     └─ task C ──runs──▶ ...
   when A's I/O completes, the loop resumes A where it left off
```
The loop is a single thread cycling through ready tasks. Because switching happens only at `await` points (cooperative), there are no data races between tasks — but a **blocking call** (a non-async `time.sleep`, a CPU loop, a sync DB driver) freezes the *entire* loop.

### Key primitives
```python
asyncio.run(coro)                       # top-level entry
await asyncio.gather(*coros)            # run many concurrently, collect results
async with asyncio.TaskGroup() as tg:  # structured concurrency (3.11+)
    tg.create_task(coro)                # auto-awaited; errors → ExceptionGroup
await asyncio.wait_for(coro, timeout)  # timeout
asyncio.Queue()                         # async producer/consumer
await asyncio.to_thread(blocking_fn)   # run blocking code off the loop (in a thread)
```
`async with` and `async for` are the async versions of context managers and iteration (Module 06/02). This coroutine machinery is built on generator suspension (Module 03's `yield`/`send`).

---

## 4. `concurrent.futures` — the simple parallelism API

A high-level, uniform interface over thread and process pools:
```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

# I/O-bound → threads
with ThreadPoolExecutor(max_workers=8) as ex:
    results = list(ex.map(download, urls))

# CPU-bound → processes (true parallelism)
with ProcessPoolExecutor() as ex:
    results = list(ex.map(heavy_compute, chunks))
```
`submit()` returns a `Future` (a handle to a pending result); `as_completed()` yields them as they finish. This is the easiest way to parallelize a `map`-style workload — reach for it before raw `threading`/`multiprocessing`.

---

## 5. Dataclasses — data modeling without boilerplate

**Definition.** `@dataclass` auto-generates `__init__`, `__repr__`, `__eq__` (and more) from class-level type-annotated fields — removing the boilerplate you wrote by hand in Module 05.

```python
from dataclasses import dataclass, field

@dataclass
class Point:
    x: int
    y: int = 0                          # default
    tags: list[str] = field(default_factory=list)   # mutable default — MUST use field!

p = Point(3, 4)
print(p)                                # Point(x=3, y=4, tags=[])
print(p == Point(3, 4))                 # True — __eq__ generated
```

### Key options
```python
@dataclass(frozen=True)     # immutable + hashable (great value objects)
@dataclass(slots=True)      # adds __slots__ → less memory, faster (3.10+)
@dataclass(order=True)      # generates __lt__ etc. for sorting
```
- **`field(default_factory=list)`** for mutable defaults (never `tags: list = []` — the Module 03 trap).
- **`__post_init__`** for validation/derived fields after `__init__`.
- Alternatives: **`attrs`** (predecessor, more features), **`pydantic`** (validation + parsing, the standard for API models/config — you'll use it heavily in Modules 21–23). `typing.NamedTuple` for immutable tuple-like records.

> Reach for `@dataclass` whenever you'd write a class just to hold fields. Reach for `pydantic` when you need runtime validation/parsing (untrusted input, config, API bodies).

---

## 6. The typing system

Python is dynamically typed, but **type hints** + a checker (`mypy`/`pyright`) give you static safety without runtime cost. Hints are *documentation the machine verifies*.

### Basics
```python
def greet(name: str, times: int = 1) -> str:
    return name * times

x: int = 5
names: list[str] = []
scores: dict[str, float] = {}
maybe: int | None = None                # Optional (3.10+ union syntax)
```

### The toolbox
```python
from typing import Optional, Union, Any, Callable, TypeVar, Generic, Protocol, Literal, Final

Optional[int]          # int | None
Union[int, str]        # int | str  (or int | str in 3.10+)
Callable[[int, str], bool]   # a function taking (int, str) returning bool
Literal["r", "w"]      # only these exact values
Final                  # a constant (mypy enforces no reassignment)
Any                    # opt out of checking (use sparingly)
```

### Generics and `TypeVar`
Write code that's type-safe across many types:
```python
from typing import TypeVar
T = TypeVar("T")

def first(items: list[T]) -> T:         # returns the SAME type it's given
    return items[0]

first([1, 2, 3])       # inferred int
first(["a", "b"])      # inferred str

# Python 3.12+ syntax:
def first[T](items: list[T]) -> T:      # built-in generic syntax
    return items[0]
```

### Protocols — structural (duck) typing, verified
```python
from typing import Protocol

class SupportsClose(Protocol):
    def close(self) -> None: ...        # any object with a close() method qualifies

def shutdown(resource: SupportsClose) -> None:
    resource.close()
# No inheritance needed — files, sockets, your own classes all match structurally.
```
**Protocol vs ABC:** ABC is *nominal* (must inherit); Protocol is *structural* (must have the methods). Protocols type-check duck typing — "anything with these methods" — which is deeply Pythonic. (Module 05 introduced ABCs; Protocols are their structural counterpart.)

### Why type hints matter for AI
Tensor shapes, dtypes, and pipeline stages are error-prone. Types catch "passed a list where a tensor was expected" at check time, not after a 3-hour training run. Type hints have **zero runtime cost** (ignored at runtime unless you introspect them) — they're purely a static-analysis + documentation tool.

---

## 7. `__slots__` — memory optimization

By default each instance stores attributes in a per-instance `__dict__` (Module 05). `__slots__` replaces that dict with a fixed array of slots:
```python
class Point:
    __slots__ = ("x", "y")              # no __dict__; fixed attributes
    def __init__(self, x, y): self.x, self.y = x, y
```
- **Saves memory** (no dict per instance) — 2–3× less for small objects; matters for millions of them (graph nodes, records, particles).
- **Faster** attribute access (array index vs dict lookup).
- **Cost:** no dynamic attributes (can't add `p.z` later), and some subtleties with inheritance. `@dataclass(slots=True)` gives you slots for free.

---

## 8. Weak references

**Definition.** A **weak reference** points to an object *without* keeping it alive — it doesn't increment the refcount, so the object can still be garbage-collected.

```python
import weakref
class Node: pass
n = Node()
r = weakref.ref(n)                      # weak reference
print(r())                              # <Node object> — still alive
del n
print(r())                              # None — object was collected
```
Use for **caches** (don't keep objects alive just because they're cached), **observer patterns** (don't leak subscribers), and breaking reference cycles. `weakref.WeakValueDictionary`/`WeakKeyDictionary` are caches that don't prevent collection.

---

## 9. Performance optimization (measure, then optimize)

The professional loop: **profile → find the hot spot → optimize that → re-measure.** Never guess.

```python
import timeit, cProfile
timeit.timeit("expr", number=100000)    # micro-benchmark
# python -m cProfile -s cumtime script.py   # whole-program profile
```

Optimization ladder (cheapest first):
1. **Better algorithm/data structure** (Module 04/12/13) — biggest wins (O(n²)→O(n)).
2. **Vectorize** with NumPy — move loops to C (Module 14). 10–100× for numeric.
3. **Built-ins** (`sum`, `map`, `any`) — loop in C.
4. **Caching** (`functools.cache`) — avoid recomputation.
5. **`__slots__`** — memory for many objects.
6. **Concurrency** — parallelize the right way (this module).
7. **C extensions / Cython / Numba / Rust** — last resort for hot inner loops.

> "Premature optimization is the root of all evil." Profile first; the bottleneck is rarely where you think (in AI code it's usually data loading or the GPU, not your Python).

---

## 10. Context variables (bonus)

`contextvars.ContextVar` provides context-local state that works correctly with async/threads (unlike globals) — e.g., a request ID that follows a request through many `await`s without being passed explicitly. You'll meet it in async web frameworks.

```python
from contextvars import ContextVar
request_id: ContextVar[str] = ContextVar("request_id", default="none")
request_id.set("abc123")                # local to this context/task
```

---

## Summary

- **GIL:** one thread runs bytecode at a time (refcount safety) → threads help **I/O-bound**, not **CPU-bound** pure Python; use **processes** or **C** for CPU parallelism. No-GIL build arriving (3.13+).
- **Pick your model:** asyncio (massive I/O, one thread, cooperative), threading (I/O with blocking libs), multiprocessing (CPU-bound, true parallel). `concurrent.futures` is the easy pool API.
- **asyncio:** coroutines + an event loop; `await` yields; `gather`/`TaskGroup` for concurrency; never block the loop.
- **dataclasses** remove boilerplate (`frozen`, `slots`, `field(default_factory=...)`, `__post_init__`); **pydantic** for validation.
- **typing:** hints + `mypy` = static safety at zero runtime cost; generics/`TypeVar`; **Protocol** = structural typing (verified duck typing).
- **`__slots__`** cuts per-instance memory; **weakref** references without keeping alive.
- **Optimize by profiling**, then better algorithm → vectorize → built-ins → cache → slots → concurrency → C.

## Revision notes

1. GIL: 1 thread of bytecode at a time; I/O-bound→threads, CPU-bound→processes/C.
2. asyncio = 1 thread event loop; `await` yields; never block the loop (`asyncio.to_thread` for blocking).
3. `concurrent.futures`: ThreadPool (I/O), ProcessPool (CPU).
4. `@dataclass`: `field(default_factory=)` for mutable defaults; `frozen`/`slots`/`order`.
5. Types are static-only (zero runtime cost); Protocol = structural, ABC = nominal.
6. `__slots__` = memory/speed, no dynamic attrs; weakref = don't keep alive.
7. Profile before optimizing; algorithm/vectorize beat micro-tweaks.
