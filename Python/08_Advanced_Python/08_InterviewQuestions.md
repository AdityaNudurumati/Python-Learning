# Interview Questions — Advanced Python

🟢 easy · 🟡 medium · 🔴 hard. **The GIL and async are among the most-asked senior Python questions.**

---

## The GIL & concurrency

**🟡 Q1. What is the GIL and why does it exist?**
> The Global Interpreter Lock is a mutex that lets only one thread execute Python bytecode at a time in CPython. It exists because CPython's memory management (reference counting) isn't thread-safe; the GIL makes refcount updates atomic simply and keeps single-threaded code fast.

**🟡 Q2. How does the GIL affect threading?**
> Threads can't run Python bytecode in parallel, so CPU-bound multithreaded code gets no speedup (often slower, from switching overhead). But the GIL is released during I/O and by C extensions, so I/O-bound threading *does* speed up — threads make progress while others wait.

**🟢 Q3. Threads vs processes vs asyncio — when each?**
> I/O-bound with massive concurrency → asyncio (one thread, event loop). I/O-bound with blocking libraries → threads. CPU-bound → processes (own GIL each) or NumPy/C. `concurrent.futures` gives a uniform pool API for the first three.

**🟡 Q4. How do you achieve true parallelism in Python?**
> Multiprocessing (each process has its own interpreter and GIL), or C extensions that release the GIL (NumPy, PyTorch) for the heavy compute. Threads alone can't, due to the GIL.

**🟢 Q5. What is a coroutine?**
> A function defined with `async def`. Calling it returns a coroutine object that runs no code until awaited or scheduled on an event loop. `await` suspends it (yielding to the loop) until the awaited operation completes.

**🟡 Q6. How does the asyncio event loop work?**
> A single thread runs a loop that cycles through ready tasks, running each until it `await`s something not ready, then suspending it and moving on. When the awaited I/O completes (via OS mechanisms like epoll), the loop resumes the task. It's cooperative — switches happen only at `await` points.

**🟡 Q7. Why must you never block the event loop?**
> asyncio is single-threaded; a blocking call (sync I/O, `time.sleep`, a CPU loop) never yields back, so every other task is frozen for its duration. Use async libraries, or offload with `asyncio.to_thread`/an executor.

**🟡 Q8. `asyncio.gather` vs `TaskGroup`?**
> `gather` runs coroutines concurrently and returns their results (or exceptions with `return_exceptions=True`). `TaskGroup` (3.11+) provides structured concurrency: it awaits all created tasks, cancels siblings on failure, and raises an `ExceptionGroup` — safer for managing task lifetimes.

**🔴 Q9. Why is `counter += 1` not thread-safe even with the GIL?**
> `+=` is read-modify-write — three bytecode ops. The GIL can switch threads *between* those ops, so two threads can read the same value, both increment, and one update is lost. You need a lock (or an atomic structure) for shared-state mutation.

**🔴 Q10. What is the no-GIL build?**
> CPython 3.13+ ships an experimental free-threaded build (PEP 703) that removes the GIL, enabling true multi-core threading. It uses techniques like biased reference counting and per-object locks. It's not default yet (single-thread performance and C-extension compatibility are the challenges).

---

## Typing & dataclasses

**🟢 Q11. Do type hints affect runtime behavior?**
> No — they're stored in `__annotations__` but not enforced at runtime; static checkers (mypy/pyright) verify them. Zero runtime cost unless you introspect them (as dataclasses/pydantic do).

**🟡 Q12. `Protocol` vs `ABC`?**
> ABC is nominal — a class must inherit and implement abstract methods. Protocol is structural — any class with the required methods qualifies, no inheritance needed. Protocols type-check duck typing; use them for "anything with these methods."

**🟡 Q13. What does `@dataclass` generate, and what's the mutable-default rule?**
> It auto-generates `__init__`, `__repr__`, `__eq__` (and more) from annotated fields. Mutable defaults must use `field(default_factory=list)` — a bare `items: list = []` raises at class definition (dataclasses guard against the shared-default trap).

**🟡 Q14. `@dataclass(frozen=True, slots=True)` — what do those do?**
> `frozen=True` makes instances immutable (raises on attribute set) and hashable — good for value objects. `slots=True` adds `__slots__`, removing the per-instance dict for less memory and faster attribute access.

**🟡 Q15. dataclass vs NamedTuple vs pydantic?**
> `dataclass` — mutable-or-frozen records, no runtime validation. `NamedTuple` — immutable, tuple-like, lightweight. `pydantic` — runtime validation/parsing/coercion (API bodies, config, LLM outputs). Choose pydantic when data is untrusted and must be validated.

**🟡 Q16. What is a `TypeVar` / generic for?**
> To write functions/classes that are type-safe across many types while preserving the relationship. `def first(xs: list[T]) -> T` says "returns the same type the list holds," so the checker infers the right return type.

---

## Memory & performance

**🟡 Q17. What does `__slots__` do and its trade-offs?**
> Replaces the per-instance `__dict__` with fixed slots → less memory (2–3× for small objects) and faster attribute access. Trade-offs: no dynamic attributes, no weak references by default, and some inheritance subtleties. Worth it for millions of small objects.

**🟡 Q18. What is a weak reference and when do you use it?**
> A reference that doesn't keep an object alive (doesn't increment the refcount). Used for caches, observer patterns, and breaking cycles — so referencing an object doesn't prevent its garbage collection. `WeakValueDictionary` is a cache that evicts dead objects.

**🟡 Q19. How do you approach optimizing slow Python?**
> Profile first (`cProfile`/`timeit`) to find the actual bottleneck, then climb the ladder: better algorithm/data structure → vectorize with NumPy → built-ins → caching → `__slots__` → concurrency → C. Never optimize by guessing.

**🟡 Q20. Why is `multiprocessing` slower to start / limited by data size?**
> Processes don't share memory; arguments and results are pickled and copied across the process boundary (IPC), which has serialization cost and requires picklable objects. Spawning also has startup overhead. It's worth it only when compute dwarfs the transfer cost.

---

## Coding

**🟡 Q21. Fetch many URLs concurrently with asyncio.**
```python
import asyncio, httpx
async def fetch(client, url):
    r = await client.get(url)
    return r.status_code
async def main(urls):
    async with httpx.AsyncClient() as client:
        return await asyncio.gather(*(fetch(client, u) for u in urls))
```

**🟡 Q22. Parallelize a CPU-bound function.**
```python
from concurrent.futures import ProcessPoolExecutor
def heavy(x): return sum(i*i for i in range(x))
if __name__ == "__main__":
    with ProcessPoolExecutor() as ex:
        print(list(ex.map(heavy, [10**6]*8)))
```

**🟡 Q23. Define a frozen slotted dataclass with validation.**
```python
from dataclasses import dataclass
@dataclass(frozen=True, slots=True)
class Money:
    amount: int
    currency: str
    def __post_init__(self):
        if self.amount < 0:
            raise ValueError("amount must be non-negative")
```

---

## Rapid-fire

| Q | A |
|---|---|
| GIL lets how many threads run bytecode | one |
| CPU-bound parallelism | processes / C |
| I/O-bound concurrency | threads / asyncio |
| coroutine runs when | awaited/scheduled |
| never do in async | block the loop |
| offload blocking in async | `asyncio.to_thread` |
| structured concurrency | `TaskGroup` (3.11+) |
| dataclass mutable default | `field(default_factory=)` |
| structural typing | `Protocol` |
| immutable dataclass | `frozen=True` |
| memory for many objects | `__slots__` |
| reference w/o keeping alive | weakref |
| optimize first step | profile |
| types enforced at runtime? | no |

---

## Practice protocol
Drill Q1, Q2, Q3 (GIL + model choice), Q5–Q7 (asyncio), Q11–Q13 (typing/dataclasses). Be able to *write* Q21 (async fetch), Q22 (process pool), and Q23 (dataclass) from scratch. The GIL question and "threads vs processes vs async" appear in nearly every senior Python interview.
