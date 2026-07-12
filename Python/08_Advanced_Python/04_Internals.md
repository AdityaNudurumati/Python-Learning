# Internals — Advanced Python

The machinery under concurrency and the memory optimizations: how the GIL is scheduled, how the event loop runs coroutines, and how `__slots__`/weakrefs change the object layout.

---

## 1. How the GIL is actually scheduled

The GIL isn't held forever by one thread — CPython periodically **releases and reacquires** it so threads take turns:
- A running thread holds the GIL while executing bytecode.
- Every ~5 ms (the "switch interval", `sys.getswitchinterval()`), it's asked to drop the GIL so another waiting thread can run.
- **Blocking I/O calls release the GIL** for their whole duration (that's why I/O-bound threading works).
- **C extensions** can release the GIL around long computations (`Py_BEGIN_ALLOW_THREADS`) — NumPy/PyTorch do this, so their heavy math runs truly parallel.

```python
import sys
print(sys.getswitchinterval())      # 0.005 (seconds) by default
```

```
   Thread A holds GIL ──runs bytecode──▶ (5ms) drop GIL ──▶ Thread B acquires
        │                                                        │
        └──────────── only ONE runs bytecode at a time ──────────┘
```
So threads *interleave* (concurrency) but never *run bytecode simultaneously* (no parallelism). For CPU work this is pure overhead; for I/O the waiting thread has released the GIL, so others make real progress.

---

## 2. Why the GIL exists: refcounting is not thread-safe

Every object has a reference count (Module 09). `x = y` and `del x` do `Py_INCREF`/`Py_DECREF`. Without a lock, two threads incrementing/decrementing the same object's count concurrently could interleave and corrupt it (lost updates → premature free → crash, or leak). The GIL makes refcount updates atomic *for free*. The alternative — fine-grained locking on every object — was historically slower for single-threaded code, which is most Python. That trade-off is exactly what the **free-threaded build (PEP 703)** revisits with biased reference counting and per-object locks.

---

## 3. The event loop and coroutines under the hood

A coroutine is built on **generator suspension** (Module 03). `await` is conceptually `yield` that hands a value (a `Future`/awaitable) to the event loop and pauses the coroutine's frame.

```
   loop.run_forever():
     while tasks:
        task = pop_ready_task()
        try:
            future = task.send(None)      # run coroutine until next `await`
        except StopIteration as e:
            task.result = e.value          # coroutine finished
        else:
            future.add_done_callback(         # when the awaited I/O completes,
                lambda f: schedule(task))     # reschedule this task
```
- The loop runs each task until it `await`s something not-yet-ready.
- The coroutine's **frame is suspended** (locals + instruction pointer saved), exactly like a paused generator (`gi_frame`, Module 03 Internals).
- When the awaited I/O completes (the OS notifies via `select`/`epoll`/`kqueue`/IOCP), the loop resumes the task.

```python
async def f(): ...
c = f()
print(c.send)          # coroutines have .send/.throw/.close like generators
```
This is why a **blocking call freezes everything**: it never yields back to the loop, so no other task can run. And why `asyncio` scales to thousands of connections on one thread — each idle task costs only a suspended frame, not an OS thread.

---

## 4. `asyncio.to_thread` and running blocking code

`await asyncio.to_thread(fn, *args)` runs `fn` in a `ThreadPoolExecutor` and awaits the result — the blocking call happens off the loop (in a thread that releases the GIL during I/O), keeping the loop responsive. For CPU-bound work, use a `ProcessPoolExecutor` via `loop.run_in_executor`.

---

## 5. `__slots__` changes the instance memory layout

Normally:
```
   instance ──▶ __dict__ (a hash table)  ──▶ {'x': ptr, 'y': ptr}
```
With `__slots__ = ("x", "y")`:
```
   instance ──▶ [slot0: ptr][slot1: ptr]   ← fixed array, no dict, no __weakref__
```
```python
import sys
class Plain:
    def __init__(self): self.x = 1; self.y = 2
class Slot:
    __slots__ = ("x", "y")
    def __init__(self): self.x = 1; self.y = 2

p = Plain()
print(sys.getsizeof(p), sys.getsizeof(p.__dict__))   # object + separate dict
s = Slot()
print(sys.getsizeof(s))                               # just the object, smaller
# print(s.__dict__)   # AttributeError — no __dict__
```
- Attributes become **descriptors** (Module 05) on the class backed by fixed C-level slots → array indexing, not dict lookup.
- No `__dict__` (can't add attributes) and **no `__weakref__`** by default (can't take weak refs) — add `"__weakref__"` to `__slots__` if you need them.
- Savings are large in aggregate: millions of small objects can drop from GBs to hundreds of MBs.

---

## 6. Weak references and the object model

A weak reference stores a pointer that the GC knows *not* to count. Objects that support weakrefs have a `__weakref__` slot; the weakref system keeps a list of weak refs per object and clears them (calling optional callbacks) when the object is finalized.

```python
import weakref, sys
class N:
    pass
n = N()
r = weakref.ref(n, lambda ref: print("collected!"))  # callback on death
del n     # prints "collected!" — the callback fires when the object is finalized
```
Not all objects support weakrefs (e.g., plain `list`, `tuple`, `int` don't — no `__weakref__` slot). This is why weakref-based caches use `WeakValueDictionary` for *your* objects, which do support it.

---

## 7. Pickling and the process boundary

`multiprocessing`/`ProcessPoolExecutor` send arguments and results **by pickling** them (serializing to bytes) across the process boundary. Consequences:
- Arguments and return values must be **picklable** (no lambdas, no open files, no local closures — a common `PicklingError`).
- Large data has real **serialization + copy cost** (sometimes shared memory or memory-mapping is better).
- On Windows (and default on macOS), processes **spawn** (fresh interpreter) rather than fork — which is why the **`if __name__ == "__main__":` guard is required** (Module 07) to avoid re-running the parent's top-level code in each child.

---

## 8. Dataclass generation

`@dataclass` inspects the class's `__annotations__` and *generates source* for `__init__`/`__repr__`/`__eq__` (etc.) at class-creation time, then compiles and attaches them. It's metaprogramming (Module 05) via a class decorator — no runtime magic per instance, so dataclasses are as fast as hand-written classes. `slots=True` rebuilds the class with `__slots__`; `frozen=True` overrides `__setattr__` to raise and generates `__hash__`.

```python
from dataclasses import dataclass, fields
@dataclass
class P:
    x: int
    y: int
print([f.name for f in fields(P)])     # ['x', 'y'] — introspectable metadata
```

---

## 9. Type hints are (mostly) runtime no-ops

Annotations are stored in `__annotations__` but **not enforced** at runtime — `mypy`/`pyright` check them statically. So types cost nothing at runtime unless you introspect them (as `dataclasses`, `pydantic`, and `typing.get_type_hints` do).

```python
def f(x: int) -> str: ...
print(f.__annotations__)     # {'x': <class 'int'>, 'return': <class 'str'>}
f("not an int")               # runs fine at runtime — mypy catches it, Python doesn't
```
`from __future__ import annotations` (and PEP 563) makes annotations lazy strings, avoiding import-time evaluation cost — relevant for heavy typing in large codebases.

---

## Summary

- The GIL is **released every ~5ms** and during **I/O**/C-extension compute; threads interleave but never run bytecode in parallel. It exists because **refcounting isn't thread-safe**; the no-GIL build revisits this.
- **Coroutines** are suspended generator frames; the **event loop** resumes them when awaited I/O completes (via OS `epoll`/etc.). A blocking call freezes the loop.
- `asyncio.to_thread`/executors run blocking/CPU work off the loop.
- **`__slots__`** replaces `__dict__` with fixed C slots (descriptors) → less memory, faster access, no dynamic attrs / no weakref by default.
- **Weak refs** need a `__weakref__` slot; they don't count toward liveness and can fire callbacks on finalization.
- **Processes pickle** data across the boundary (picklable-only; copy cost; spawn needs the `__main__` guard).
- **Dataclasses** generate methods at class-creation (metaprogramming); **type hints** are static-only, stored in `__annotations__`, not enforced at runtime.

## Revision notes

1. GIL switch interval ~5ms; released on I/O and by C extensions.
2. GIL ⇐ refcounting must be atomic; no-GIL build = per-object locking.
3. Coroutine = suspended frame; loop resumes on I/O completion; don't block it.
4. `__slots__` = fixed slots (descriptors), no `__dict__`/`__weakref__` by default.
5. weakref needs `__weakref__`; lists/ints/tuples don't support it.
6. multiprocessing pickles args/results; needs `__main__` guard (spawn).
7. type hints in `__annotations__`, not runtime-enforced; mypy checks statically.
