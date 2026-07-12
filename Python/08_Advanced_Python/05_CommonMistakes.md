# Common Mistakes — Advanced Python

What it looks like, why, and the fix.

---

## 1. Using threads for CPU-bound work

```python
from threading import Thread
threads = [Thread(target=heavy_compute) for _ in range(8)]   # ❌ no speedup (GIL)
```
**Why:** the GIL serializes Python bytecode; threads don't run CPU code in parallel.
**Fix:** use `ProcessPoolExecutor`/`multiprocessing` for CPU-bound work, or push the math into NumPy/C (which releases the GIL).

---

## 2. Blocking the event loop

```python
import asyncio, time, requests
async def handler():
    time.sleep(2)              # ❌ freezes the ENTIRE loop
    data = requests.get(url)   # ❌ sync HTTP also blocks everything
```
**Why:** asyncio is single-threaded; a blocking call never yields, so no other task runs.
**Fix:** use async equivalents (`await asyncio.sleep`, `aiohttp`/`httpx` async client), or offload blocking calls with `await asyncio.to_thread(fn)`.

---

## 3. Forgetting to await a coroutine

```python
async def fetch(): ...
fetch()                        # ❌ creates a coroutine, never runs it (RuntimeWarning)
```
**Why:** calling an `async def` returns a coroutine object; it does nothing until awaited/scheduled.
**Fix:** `await fetch()` (inside async), or `asyncio.run(fetch())` at the top level, or `asyncio.create_task(fetch())`.

---

## 4. Mutable default in a dataclass

```python
from dataclasses import dataclass
@dataclass
class C:
    items: list = []           # ❌ ValueError at class definition
```
**Why:** dataclasses forbid mutable defaults (they'd be shared — the Module 03 trap).
**Fix:** `items: list = field(default_factory=list)`.

---

## 5. Missing `if __name__ == "__main__":` with multiprocessing

```python
from multiprocessing import Pool
pool = Pool()                  # ❌ on Windows/macOS spawn → recursively re-runs, crashes
```
**Why:** spawned child processes re-import the main module; without the guard, they re-execute the pool creation → infinite spawn / error.
**Fix:** wrap the entry point in `if __name__ == "__main__":`.

---

## 6. Passing unpicklable args to a process pool

```python
with ProcessPoolExecutor() as ex:
    ex.submit(lambda x: x*2, 5)    # ❌ PicklingError — can't pickle a lambda
```
**Why:** args/results cross the process boundary via pickle; lambdas, closures, open files aren't picklable.
**Fix:** use module-level (named) functions and picklable data.

---

## 7. Shared mutable state across threads without a lock

```python
counter = 0
def inc():
    global counter
    for _ in range(100000): counter += 1   # ❌ race — counter += 1 isn't atomic
```
**Why:** `counter += 1` is read-modify-write; threads interleave and lose updates (even with the GIL, the GIL can switch between the read and the write).
**Fix:** use a `threading.Lock`, or `queue.Queue`, or atomic structures. Better: avoid shared mutable state (pass data via queues).

---

## 8. Expecting `__slots__` to allow dynamic attributes

```python
class P:
    __slots__ = ("x",)
p = P(); p.x = 1
p.y = 2                        # ❌ AttributeError
```
**Fix:** list all attributes in `__slots__`, or don't use slots if you need dynamic attributes. Add `"__dict__"` to slots to re-enable (defeats the memory win).

---

## 9. Weak reference to an unsupported type

```python
import weakref
weakref.ref([1, 2, 3])         # ❌ TypeError — lists don't support weak refs
```
**Fix:** weakref only works on objects with a `__weakref__` slot (most custom classes do; built-in containers/ints don't). Wrap in your own class if needed.

---

## 10. `Any` everywhere (defeats typing)

```python
def process(data: Any) -> Any:   # ❌ no checking at all
    ...
```
**Why:** `Any` opts out of type checking entirely.
**Fix:** use specific types, generics (`TypeVar`), or `Protocol`. Reserve `Any` for genuinely dynamic boundaries.

---

## 11. Optimizing without profiling

Rewriting code you *think* is slow.
**Why:** the bottleneck is usually elsewhere (data loading, I/O, the GPU). You waste effort and add complexity.
**Fix:** `cProfile`/`timeit` first; optimize the actual hot spot; re-measure.

---

## 12. `time.sleep` inside async code

```python
async def poll():
    while True:
        check()
        time.sleep(5)          # ❌ blocks the loop for 5s each iteration
```
**Fix:** `await asyncio.sleep(5)`.

---

## 13. Creating too many processes/threads

```python
with ProcessPoolExecutor(max_workers=1000) as ex:   # ❌ oversubscription
    ...
```
**Why:** more workers than cores (CPU) causes context-switch thrash; thousands of processes exhaust memory.
**Fix:** default `ProcessPoolExecutor` to ~`os.cpu_count()`; size thread pools to the I/O concurrency you need, not more.

---

## 14. Mutating a frozen dataclass

```python
@dataclass(frozen=True)
class P: x: int
p = P(1); p.x = 2              # ❌ FrozenInstanceError
```
**Fix:** create a new instance (`dataclasses.replace(p, x=2)`) — frozen means immutable by design.

---

## Debugging checklist

1. Threads gave no CPU speedup? → GIL; use processes/NumPy.
2. Async app hangs/freezes? → a blocking call in the loop; use async libs or `to_thread`.
3. `coroutine was never awaited` warning? → you forgot `await`.
4. `PicklingError` in a process pool? → unpicklable args (lambda/closure).
5. Multiprocessing spawns infinitely / crashes on Windows? → missing `__main__` guard.
6. Race/lost updates in threads? → shared mutable state without a lock.
7. `AttributeError` after adding an attr? → `__slots__` restricts to listed names.
8. Optimization made no difference? → you optimized the wrong thing; profile.

## Root cause

Advanced-Python bugs cluster around **the GIL** (wrong concurrency model), **the event loop** (blocking it / not awaiting), **the process boundary** (pickling / `__main__`), and **typing/dataclass mechanics** (mutable defaults, `Any`, frozen). Internalize "I/O→async/threads, CPU→processes/C, never block the loop, profile before optimizing" and most of these vanish.
