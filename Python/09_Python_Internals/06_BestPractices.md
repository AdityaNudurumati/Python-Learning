# Best Practices — Python Internals

Internals knowledge is mostly for *understanding and debugging*, not for micro-tweaking every line. Here's how to apply it responsibly.

---

## 1. Use context managers, not `__del__`, for cleanup

`__del__` timing is non-deterministic (fires when refcount hits 0, maybe never at shutdown, complicated by cycles). For files, locks, connections, use `with`/`__enter__`/`__exit__` (Module 06). Reserve `__del__` for a best-effort safety net only.

## 2. Bound your caches and registries

Unbounded module-level dicts/lists that only grow are the most common "leak." Use `functools.lru_cache(maxsize=N)`, `weakref.WeakValueDictionary`, or explicit eviction. Global mutable state is convenient and dangerous.

## 3. Avoid needless reference cycles

Cycles aren't *wrong* (the GC handles them), but they delay reclamation and complicate `__del__`. Break parent↔child back-references with `weakref` where natural (e.g., a child holding a weak ref to its parent). It also makes the object graph easier to reason about.

## 4. Profile memory with the right tools

- **`tracemalloc`** — track allocations, find where memory is allocated, diff snapshots to find growth.
- **`sys.getsizeof`** — size of a single object (shallow).
- **`gc.get_referrers(obj)` / `get_referents`** — find what keeps an object alive.
- Third-party: `memory_profiler`, `objgraph`, `pympler`. Use these to *diagnose*, then fix the design.

```python
import tracemalloc
tracemalloc.start()
# ... run code ...
snapshot = tracemalloc.take_snapshot()
for stat in snapshot.statistics("lineno")[:5]:
    print(stat)
```

## 5. Don't disable the GC unless you've measured a reason

Disabling `gc` removes cyclic-collection pauses (a real latency trick for some services) but risks leaks if you create cycles. If you do it, ensure your hot path creates no cycles, and re-enable/collect at safe points. Default: leave it on.

## 6. For large numeric/homogeneous data, leave Python objects behind

A list of millions of boxed ints/floats wastes memory (each ~28 bytes + a pointer). Use `array.array` (compact) or **NumPy** (packed C values + vectorized ops, Module 14). This is *the* memory best practice for data/AI work.

## 7. Micro-optimize only where the profiler points

Interning globals to locals (`_len = len`), avoiding attribute lookups in tight loops, and reducing allocations are valid — *after* profiling identifies the hot loop. Modern CPython (adaptive interpreter) already optimizes much; don't obfuscate readable code speculatively.

## 8. Understand `is` vs `==` and interning precisely

Use `is` only for singletons (`None`/`True`/`False`/sentinels). Never depend on small-int/string interning for correctness. Knowing *why* interning exists (memory + fast dict keys) helps you read others' code and avoid the trap.

## 9. Use `__slots__` for high-cardinality objects

When you'll instantiate millions of a class (nodes, records, particles, events), `__slots__` (or `@dataclass(slots=True)`) removes the per-instance dict — big memory savings and faster attribute access (Module 08). Skip it for a handful of objects.

## 10. Read bytecode to *understand*, not to hand-optimize

`dis` is a learning and debugging tool — use it to understand what a construct compiles to, verify constant folding, or explain a performance difference. Don't write code *for* the bytecode; write clear code and let the compiler/interpreter optimize.

## 11. Know the interpreter you're on

CPython (default), PyPy (JIT for pure Python), and the free-threaded build have different performance and threading characteristics. For CPU-bound pure-Python hot loops, PyPy can be a 5–50× win with no code changes. Know your options before rewriting in C.

## 12. When internals *do* matter

- Debugging a memory leak or a surprising `__del__`/GC interaction.
- Explaining/relying on GIL behavior (concurrency design, Module 08).
- Choosing data representations at scale (NumPy vs lists).
- Reading CPython source to understand exact semantics.
- Interviews. Otherwise, write clear high-level Python and trust the runtime.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| `__del__` for cleanup | `with` / context managers |
| unbounded global cache | `lru_cache(maxsize=)` / WeakValueDictionary |
| disabling `gc` blindly | leave on; disable only with measured reason |
| millions of boxed ints in a list | NumPy / `array.array` |
| micro-tuning cold code by bytecode | profile first, optimize hot path |
| relying on interning (`is 1000`) | `==` for values |
| persisting `id()` | it's per-run only |
| ignoring memory growth | `tracemalloc` + fix design |
| `counter += 1` across threads | lock (GIL ≠ atomic compound ops) |

## The senior mindset

Internals knowledge is **leverage for judgment**, not a license to micro-optimize. The senior engineer uses it to *reason*: "this is leaking because a global cache grows unbounded," "this is slow because it's boxing 10M ints — switch to NumPy," "the GIL means this CPU work needs processes," "cleanup is unreliable because it's in `__del__` — move it to a context manager." They read `dis`/`gc`/`tracemalloc` to *diagnose*, then fix the *design*. And crucially, they know when internals *don't* matter — most code should be clear, high-level Python, trusting a runtime they understand well enough to debug when it surprises them.
