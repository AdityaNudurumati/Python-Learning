# Common Mistakes — Python Internals

Misconceptions and traps around memory, refcounting, GC, and bytecode.

---

## 1. Believing `sys.getrefcount` gives the "real" count

```python
import sys
x = []
print(sys.getrefcount(x))    # 2, not 1 — why?
```
**Why:** passing `x` as the argument to `getrefcount` creates a temporary extra reference.
**Fix:** subtract 1 mentally, or (better) watch the *change* in the count as you add/remove references, not the absolute value.

---

## 2. Thinking `del x` frees the object

```python
a = [1, 2, 3]
b = a
del a           # does NOT free the list — b still references it (refcount 1)
```
**Why:** `del` removes the *name binding* and decrements the refcount by 1. The object is freed only when the count hits **0**.
**Fix:** understand `del` = "decrement + unbind name," not "free memory."

---

## 3. Assuming Python has no memory leaks

```python
# Reference cycles + objects with __del__ historically weren't collected;
# global caches/registries that grow forever; C-extension leaks.
```
**Why:** Python can leak via reference cycles (before GC runs / if GC disabled), ever-growing global containers, unclosed resources, and buggy C extensions.
**Fix:** avoid needless cycles, bound your caches (`functools.lru_cache(maxsize=...)`, `WeakValueDictionary`), close resources with `with`, and profile memory (`tracemalloc`).

---

## 4. Disabling the GC without understanding it

```python
import gc
gc.disable()     # ❌ if you don't know why
```
**Why:** with the cyclic GC off, reference cycles never get reclaimed → leaks. (Refcounting still frees non-cyclic garbage.)
**Fix:** only disable GC in specific, measured hot paths where you *know* you create no cycles (some latency-sensitive services do this deliberately, then re-enable). Re-enable it afterward.

---

## 5. Relying on `__del__` for cleanup

```python
class Resource:
    def __del__(self):
        self.close()     # ❌ may run late, in an unpredictable order, or not at all
```
**Why:** `__del__` timing is not guaranteed — it runs when the refcount hits 0 (could be much later), may be skipped at interpreter shutdown, and cycles complicate it. It can also resurrect objects or mask exceptions.
**Fix:** use **context managers** (`with`, `__enter__`/`__exit__`) for deterministic cleanup (Module 06). Treat `__del__` as a last-resort safety net, not primary cleanup.

---

## 6. Relying on the small-int / string interning for correctness

```python
if user_id is 1000:    # ❌ 1000 isn't cached → often False; also SyntaxWarning
    ...
```
**Why:** interning (−5..256, some strings) is a CPython implementation detail.
**Fix:** use `==` for value comparison. `is` only for `None`/`True`/`False`/sentinels (Module 01).

---

## 7. Thinking `id()` values are meaningful/stable across runs

```python
print(id(x))    # ❌ don't hash/serialize this — it's a per-run address
```
**Why:** `id()` is unique only for the object's lifetime *in one process*; reused addresses and different runs give different values.
**Fix:** never persist or compare `id()` across processes/runs. It's for identity within a run only.

---

## 8. Assuming smaller code = less memory

```python
big_ints = [i for i in range(10_000_000)]   # ~ hundreds of MB!
```
**Why:** each Python `int` is a full ~28-byte object; a list of 10M of them is huge (plus the list's pointer array).
**Fix:** for large numeric data use `array.array` or NumPy (packed C values, ~8 bytes each). Don't hold millions of boxed Python objects.

---

## 9. Micro-optimizing bytecode prematurely

```python
# rewriting readable code to shave a LOAD_GLOBAL, before profiling
```
**Why:** the interpreter (esp. 3.11+ adaptive) already optimizes a lot; the real bottleneck is usually elsewhere.
**Fix:** profile first (Module 08). Localizing a hot global is valid *after* the profiler points at that loop — not speculatively everywhere.

---

## 10. Expecting `gc.collect()` to reclaim everything immediately

```python
import gc
gc.collect()    # frees unreachable CYCLES, not all memory
```
**Why:** `gc.collect()` handles cyclic garbage; it doesn't affect objects still referenced, and freed memory may stay in pymalloc pools (not returned to the OS).
**Fix:** understand it collects *unreachable cycles*. Process RSS not dropping ≠ a leak; pymalloc reuses freed blocks.

---

## 11. Confusing "tracked by GC" with "managed by GC"

```python
import gc
gc.is_tracked(42)   # False
```
**Why:** the cyclic GC only *tracks* container objects (those that can form cycles). Ints/strings are managed purely by refcounting — they're "not tracked" but absolutely are freed.
**Fix:** "not tracked by gc" means "can't form cycles, handled by refcounting," not "leaks."

---

## 12. Thinking the GIL makes all operations atomic

```python
counter += 1    # ❌ NOT atomic even with the GIL (read-modify-write, 3 ops)
```
**Why:** the GIL can switch threads between the bytecode ops of `+=`. (Module 08 #7.)
**Fix:** use a `Lock` for shared-state mutation. The GIL protects *refcounts*, not your compound operations.

---

## Debugging checklist

1. Memory growing over time? → use `tracemalloc`; look for growing globals/caches or cycles; bound caches.
2. Object not freed when expected? → something still references it (`gc.get_referrers(obj)`); or it's in a cycle (run `gc.collect()`).
3. Cleanup not happening? → don't rely on `__del__`; use `with`.
4. `getrefcount` "off by one"? → the temp arg; watch deltas.
5. Huge memory for numbers? → boxed Python ints; use NumPy/array.
6. `is` comparison flaky? → interning; use `==`.
7. Threaded counter wrong? → GIL ≠ atomic compound ops; use a lock.

## Root cause

Internals mistakes come from **fuzzy mental models**: thinking `del` frees, that `is` is safe for values, that the GIL makes everything atomic, or that Python can't leak. This module's job is to replace fuzz with the real machinery — `PyObject` + refcounting + cyclic GC + pymalloc. Once those are concrete, the traps become obvious.
