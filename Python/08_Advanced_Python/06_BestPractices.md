# Best Practices — Advanced Python

How to use concurrency, typing, and performance tools like a senior. Theme: **match the tool to the workload, type for safety, and measure before optimizing.**

---

## 1. Pick the concurrency model by workload

```
   I/O-bound, high concurrency (thousands)  → asyncio
   I/O-bound, blocking libraries / moderate → ThreadPoolExecutor
   CPU-bound                                 → ProcessPoolExecutor / multiprocessing / NumPy
```
Say it out loud before you code: *"Is this I/O-bound or CPU-bound?"* The answer dictates the tool. When in doubt for simple `map`-style parallelism, start with `concurrent.futures`.

## 2. Never block the event loop

In async code, every operation that waits must be awaitable. Use async libraries (`httpx`, `aiohttp`, `asyncpg`, `aiofiles`). For unavoidable blocking/CPU work, offload with `await asyncio.to_thread(fn)` (I/O) or a process executor (CPU). One blocking call stalls every task.

## 3. Prefer high-level concurrency APIs

Reach for `concurrent.futures` and `asyncio.gather`/`TaskGroup` over raw `Thread`/`Process`/manual loop management. Use `asyncio.TaskGroup` (3.11+) for structured concurrency — it awaits all tasks and aggregates errors into an `ExceptionGroup`, preventing orphaned tasks.

## 4. Avoid shared mutable state; communicate via queues

Shared state across threads/processes needs locks and invites races. Prefer message passing: `queue.Queue` (threads), `multiprocessing.Queue`/`asyncio.Queue`. "Don't communicate by sharing memory; share memory by communicating."

## 5. Type-hint public APIs and run a checker in CI

Annotate function signatures and dataclass fields; run `mypy`/`pyright` in CI so type errors fail the build. Types are documentation the machine verifies — invaluable at scale and in AI code where shapes/dtypes matter. Start with function boundaries; you don't need to annotate every local.

## 6. Use `Protocol` for duck-typed interfaces, ABC for hierarchies

`Protocol` (structural) types "anything with these methods" without forcing inheritance — the Pythonic way to type duck typing. Use ABCs when you want an explicit hierarchy with shared implementation. Prefer Protocols for flexible interfaces (e.g., "any object with `.read()`").

## 7. Use dataclasses (or pydantic) for data models

`@dataclass` for internal data holders (add `slots=True` for memory, `frozen=True` for value objects). **`pydantic`** when you need runtime validation/parsing (API request bodies, config from untrusted sources, LLM structured outputs). Always `field(default_factory=...)` for mutable defaults.

## 8. Use `__slots__` for many small objects

If you'll create millions of instances (nodes, records, events), add `__slots__` (or `@dataclass(slots=True)`) to cut memory 2–3× and speed attribute access. Don't bother for a handful of objects — it costs flexibility (no dynamic attrs).

## 9. Profile before optimizing; optimize the hot path only

`cProfile` the program, find the function eating the time, optimize *that*. Then re-measure. In AI pipelines the bottleneck is usually data loading or the GPU, not your Python — so parallelize the data loader, don't micro-tune a rarely-called function.

## 10. Climb the optimization ladder in order

Algorithm/data structure → vectorize (NumPy) → built-ins → caching (`functools.cache`) → `__slots__` → concurrency → C/Cython/Numba/Rust. Cheaper, higher-impact changes first. A better algorithm beats every micro-optimization.

## 11. Size pools sensibly

- **ProcessPoolExecutor**: default (≈ CPU count). More processes than cores just thrashes.
- **ThreadPoolExecutor**: size to the I/O concurrency you need (can exceed core count for I/O), but not unbounded.
- Reuse pools; don't create one per call.

## 12. Handle async errors with TaskGroup / gather correctly

`asyncio.gather(..., return_exceptions=True)` collects errors instead of failing fast; `TaskGroup` cancels siblings and raises an `ExceptionGroup` on failure (use `except*`, Module 06). Choose based on whether one failure should abort the rest.

## 13. Make blocking boundaries explicit

If a function does blocking I/O, don't hide it inside async code. Keep sync and async layers separated; convert at explicit boundaries (`to_thread`, `run_in_executor`). Mixing them silently is a top source of "why is my async app slow?"

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| threads for CPU-bound work | processes / NumPy |
| blocking call in async | async lib / `to_thread` |
| forgetting `await` | await/schedule the coroutine |
| `items: list = []` in dataclass | `field(default_factory=list)` |
| shared mutable state + no lock | queues / message passing |
| `Any` everywhere | specific types / generics / Protocol |
| optimizing by guessing | profile first |
| raw Thread/Process management | `concurrent.futures` / `TaskGroup` |
| 1000 processes | ≈ CPU-count workers |
| mutating a frozen dataclass | `dataclasses.replace(...)` |
| micro-tuning cold code | optimize the profiled hot path |

## The senior mindset

Advanced Python is about **using the right tool with clear reasoning**. Concurrency isn't "make it faster" magic — it's a deliberate choice driven by whether work is I/O- or CPU-bound, with the GIL as the constraint that decides. Types aren't bureaucracy — they're a machine-checked contract that catches bugs before they burn compute. Performance work isn't cleverness — it's disciplined measurement. The engineer who can say *"this is I/O-bound so I'll use asyncio, the data model is a frozen slotted dataclass, and I profiled the loader as the bottleneck"* is operating at the level these companies hire for.
