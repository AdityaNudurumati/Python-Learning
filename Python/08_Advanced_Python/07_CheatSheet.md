# Cheat Sheet — Advanced Python

---

## The GIL (know cold)
> One thread runs Python bytecode at a time (CPython) because reference counting must be atomic. Released on I/O and by C extensions. No-GIL build experimental in 3.13+.

| Workload | Tool | Parallel? |
|----------|------|-----------|
| I/O-bound, massive | asyncio | concurrent (1 thread) |
| I/O-bound, blocking libs | ThreadPoolExecutor | concurrent |
| CPU-bound | ProcessPoolExecutor / NumPy | true parallel |

## concurrent.futures
```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed
with ThreadPoolExecutor(max_workers=8) as ex:      # I/O
    results = list(ex.map(fn, items))
with ProcessPoolExecutor() as ex:                   # CPU (needs __main__ guard)
    results = list(ex.map(fn, items))
futs = [ex.submit(fn, x) for x in xs]
for f in as_completed(futs): f.result()
```

## asyncio
```python
import asyncio
async def fetch(u):
    await asyncio.sleep(1)          # yields to loop
    return u

async def main():
    r = await asyncio.gather(fetch("a"), fetch("b"))   # concurrent
    async with asyncio.TaskGroup() as tg:              # structured (3.11+)
        t = tg.create_task(fetch("c"))
    await asyncio.wait_for(fetch("d"), timeout=5)
    await asyncio.to_thread(blocking_fn)               # offload blocking

asyncio.run(main())                 # entry point
```
- `async def` → coroutine (does nothing until awaited).
- NEVER block the loop (`time.sleep`, sync HTTP, CPU loops).
- `async with` / `async for` for async CM / iteration.

## Threading (I/O) with a lock
```python
from threading import Thread, Lock
lock = Lock()
with lock:                          # protect shared state
    shared += 1
import queue; q = queue.Queue()     # prefer message passing
```

## Dataclasses
```python
from dataclasses import dataclass, field, replace
@dataclass(frozen=True, slots=True, order=True)
class Point:
    x: int
    y: int = 0
    tags: list = field(default_factory=list)   # mutable default → factory!
    def __post_init__(self): ...               # validation
replace(p, x=9)                     # new instance with a changed field
```
- `frozen` = immutable+hashable, `slots` = memory, `order` = comparisons.
- Validation/parsing untrusted data → **pydantic**.

## Typing
```python
from typing import Optional, Union, Callable, TypeVar, Generic, Protocol, Literal, Final, Any
x: int = 5
items: list[str] = []
d: dict[str, float] = {}
val: int | None = None              # Optional (3.10+)
fn: Callable[[int, str], bool]
mode: Literal["r", "w"]

T = TypeVar("T")
def first(xs: list[T]) -> T: return xs[0]      # generic
def first[T](xs: list[T]) -> T: ...            # 3.12+ syntax

class Readable(Protocol):           # STRUCTURAL typing (duck)
    def read(self) -> str: ...
```
- Types are static-only (mypy/pyright); zero runtime cost.
- Protocol = structural ("has the methods"); ABC = nominal ("inherits").

## __slots__ (memory)
```python
class P:
    __slots__ = ("x", "y")          # no __dict__; fixed attrs; no dynamic/weakref
# @dataclass(slots=True) does this for you
```

## Weak references
```python
import weakref
r = weakref.ref(obj); r()           # obj or None if collected
weakref.WeakValueDictionary()       # cache that doesn't keep values alive
# lists/ints/tuples don't support weakref
```

## Profiling / optimization
```python
import timeit, cProfile
timeit.timeit(fn, number=1000)
cProfile.run("fn()")
# python -m cProfile -s cumtime script.py
```
**Ladder:** algorithm → vectorize (NumPy) → built-ins → cache → __slots__ → concurrency → C/Cython/Numba/Rust.

## Context variables
```python
from contextvars import ContextVar
ctx: ContextVar[str] = ContextVar("ctx", default="x")
ctx.set("v"); ctx.get()             # async/thread-safe local state
```

## Gotchas
- threads ≠ CPU speedup (GIL) → processes/NumPy.
- forgot `await` → coroutine never runs.
- blocking call in async → freezes loop.
- dataclass mutable default → `field(default_factory=)`.
- multiprocessing → `if __name__=="__main__"`, picklable args.
- `__slots__` → no new attrs, no weakref by default.
- types not enforced at runtime.

## 30-second interview answer — "threads vs processes vs async"
> "It depends on the workload. For CPU-bound work, threads don't help because the GIL lets only one thread run bytecode at a time, so I use multiprocessing — each process has its own interpreter and GIL — or push the math into NumPy/C which releases the GIL. For I/O-bound work, threads help because the GIL is released while waiting, and for massive I/O concurrency I use asyncio: a single-threaded event loop that juggles thousands of tasks, each yielding at `await`. The one rule with asyncio is never block the loop — offload blocking calls with `asyncio.to_thread`."
