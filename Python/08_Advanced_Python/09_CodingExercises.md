# Coding Exercises — Advanced Python

**goal → task → success check.** State whether each task is I/O- or CPU-bound and justify your concurrency choice.

---

## Beginner

### B1 — GIL demonstration
Benchmark a CPU-bound function sequentially, with 2 threads, and with 2 processes. Report timings.
✅ Threads ≈ sequential; processes ≈ faster. You can explain why.

### B2 — Thread pool for I/O
Use `ThreadPoolExecutor` to run 5 one-second sleeps concurrently.
✅ Total ≈ 1s, not 5s.

### B3 — First async function
Write `async def` + `asyncio.run` that awaits `asyncio.sleep` and returns a value.
✅ Runs; you understand coroutine vs awaited.

### B4 — gather
Run three coroutines concurrently with `asyncio.gather`; collect results.
✅ Total ≈ max delay, not sum.

### B5 — Basic dataclass
`@dataclass` for a `Book(title, author, year)`; show auto `__repr__`/`__eq__`.
✅ Equality + repr work.

### B6 — Mutable default fix
Show the dataclass mutable-default error, then fix with `field(default_factory=list)`.
✅ Both demonstrated.

### B7 — Frozen dataclass
Make a `frozen=True` `Point`; use it as a dict key/set member; show immutability.
✅ Hashable; raises on mutation.

### B8 — Type hints + mypy
Write typed functions; run `mypy`; introduce a type error and see it caught.
✅ mypy flags the error.

### B9 — __slots__
Compare memory of a plain vs slotted class for many instances.
✅ Slotted is smaller; no dynamic attrs.

### B10 — Weak reference
Create a weakref; show it returns the object, then `None` after `del`.
✅ Collected when last strong ref gone.

---

## Intermediate

### I1 — Async URL fetcher
Fetch many URLs concurrently with `httpx.AsyncClient` + `gather`; compare to sequential.
✅ Dramatic speedup; no blocking.

### I2 — Process pool for CPU work
Parallelize a CPU-heavy function (primes/hashing) across cores with `ProcessPoolExecutor`.
✅ Near-linear speedup with cores.

### I3 — TaskGroup with error handling
Run tasks with `TaskGroup`; make one fail; handle the `ExceptionGroup` with `except*`.
✅ Sibling cancellation + grouped error.

### I4 — Async producer/consumer
Build a producer/consumer with `asyncio.Queue`.
✅ Backpressure works; no busy-wait.

### I5 — Offload blocking work
In an async function, offload a blocking call with `asyncio.to_thread`; show the loop stays responsive.
✅ Other tasks run during the blocking call.

### I6 — Thread-safe counter
Increment a shared counter from many threads correctly using a `Lock`; show the race without it.
✅ Correct total with lock; wrong without.

### I7 — Generic container
Write a generic `Stack[T]` class with `TypeVar`; type-check with mypy.
✅ Type preserved through push/pop.

### I8 — Protocol-based function
Write a function typed with a `Protocol`; pass unrelated classes that match structurally.
✅ mypy accepts matching classes.

### I9 — Dataclass with post_init + slots
A dataclass that validates and derives a field in `__post_init__`, with `slots=True`.
✅ Validation + derived field + memory-efficient.

### I10 — Cache with weakref
Build a `WeakValueDictionary` cache; show entries disappear when objects die.
✅ No memory leak from caching.

---

## Advanced

### A1 — Async rate-limited crawler
Crawl a site respecting a concurrency limit (`asyncio.Semaphore`) and per-host politeness.
✅ Bounded concurrency; correct results.

### A2 — Parallel map-reduce
Split data, process chunks in a process pool, reduce results. Compare to sequential.
✅ Correct + faster on CPU work.

### A3 — Async web scraper with retries + timeouts
Combine `gather`, `wait_for` timeouts, retries, and error isolation (bridges Module 06).
✅ Resilient; one failure doesn't abort all.

### A4 — Custom typed pipeline
A generic `Pipeline[In, Out]` composing typed stages; mypy verifies stage compatibility.
✅ Type errors caught at composition.

### A5 — Memory optimization case study
Take a class used for 10M instances; add `__slots__`; measure memory before/after; optimize a hot loop after profiling.
✅ Documented memory + speed improvement.

---

## Real-world

### R1 — Concurrent API client library
Async client with connection pooling, retries, timeouts, rate limiting, typed responses (dataclasses). Bridges Modules 06/07.
✅ Handles thousands of concurrent calls cleanly.

### R2 — Parallel data processor
Read a large dataset, process rows in parallel (processes for CPU / threads for I/O — justify), aggregate. Profile and optimize.
✅ Scales with cores; profiled bottleneck addressed.

### R3 — Async job queue
Workers pull jobs from an `asyncio.Queue`, process concurrently, report status; graceful shutdown. (Seed of the capstone.)
✅ Concurrent, bounded, clean shutdown.

---

## LeetCode-adjacent / systems

1. **Bounded concurrency**: process N items with at most K in flight (`Semaphore`/pool).
2. **Async merge**: merge results from several async sources as they arrive (`as_completed`).
3. **Parallel word count**: count words across many files using a process pool.
4. **Producer/consumer with backpressure**: bounded queue, multiple workers.
5. **Timeout-and-retry**: wrap any coroutine with timeout + exponential-backoff retry.

---

## Self-grading

- **Right model:** did you justify threads vs processes vs async by I/O- vs CPU-bound?
- **No blocking:** does your async code ever call a sync-blocking function directly? (It shouldn't.)
- **Correctness:** for shared state, is it lock-protected or avoided via queues?
- **Types:** does `mypy --strict` pass? Any stray `Any`?
- **Measured:** did you profile before optimizing, and re-measure after?

**Mastery bar for Module 08:** write an async concurrent fetcher (I1), a process-pool CPU parallelizer (I2), and a generic + Protocol-typed API (I7/I8) — and explain, for any task, which concurrency model fits and why.
