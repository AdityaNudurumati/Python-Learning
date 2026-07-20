# Cheat Sheet — Python Internals

---

## The object model
```
Every value = PyObject: { ob_refcnt, ob_type, ...data }
  id(x)              → address (ob_refcnt's object identity)
  type(x)            → ob_type
  sys.getrefcount(x) → ob_refcnt (+1 for the temp arg)
```
Everything is an object → per-object overhead (~28B for an int).

## Reference counting
```
+1: assignment, arg pass, container store, attribute, closure capture
-1: del, scope exit, container removal, rebinding
refcount == 0  →  freed IMMEDIATELY (Py_DECREF → _Py_Dealloc)
```
Simple + immediate, but: overhead, not thread-safe (→ GIL), can't do cycles.

## Cyclic GC
```python
import gc
gc.collect()          # reclaim unreachable CYCLES; returns count
gc.get_threshold()    # (700, 10, 10) gen0/1/2
gc.get_count()        # current counters
gc.is_tracked(obj)    # containers True; int/str False
gc.get_referrers(obj) # what keeps obj alive
gc.disable()/enable() # refcounting still frees non-cyclic garbage
```
- Generational (0→1→2), tracks **containers only**.
- Refcounting does most work; GC only cleans **cycles**.

## Memory (pymalloc)
```
ARENA (256KB from OS) → POOL (4KB, one size class) → BLOCK (≤512B) → object
requests >512B → raw malloc. Free lists for float/tuple/frame/small-int.
```
Freed memory reused from pools (may not return to OS).

## Stack vs heap
```
ALL objects on the heap.
Python call stack = chain of FRAME objects (f_back → caller).
Each frame: fast locals + value stack (one array), f_code, f_lasti.
Recursion limit ~1000 frames. Generators = suspended frames.
```

## Names & speed
```
LOAD_FAST   = local, array slot        (fast)
LOAD_GLOBAL = module dict lookup        (slower)
symbol table (compile time) classifies local/global/free/cell → LEGB
```

## Why the GIL exists
> Refcount increments/decrements must be atomic; the GIL is the simple way to guarantee that (one thread runs bytecode at a time). Free-threaded build (PEP 703, 3.13+) uses biased refcounting + immortal objects + per-object locks instead.

## Bytecode & code object
```python
co = f.__code__
co.co_code        # raw bytecode
co.co_consts      # constants
co.co_varnames    # local slot names
co.co_names       # global/attr names
co.co_argcount co.co_stacksize
import dis; dis.dis(f)            # disassemble
dis.dis(f, adaptive=True)         # see specialized opcodes (3.11+)
compile(src, "<s>", "exec")       # source → code object
exec(code, namespace)
```
- Constant folding: `2*60*60` → `7200` at compile time.
- Adaptive specializing interpreter (3.11+): `BINARY_OP` → `BINARY_OP_ADD_INT`.

## Inspection toolkit
```python
import sys, gc, dis, tracemalloc, symtable, inspect, weakref
sys.getsizeof(obj) sys.getrefcount(obj) sys.intern(s) sys.getrecursionlimit()
tracemalloc.start(); tracemalloc.take_snapshot()   # find allocation growth
inspect.currentframe(); frame.f_back; frame.f_locals
weakref.ref(obj)  weakref.WeakValueDictionary()
```

## Interning / caching (implementation details!)
```
small ints −5..256   → cached singletons  (256 is 256 → True)
identifier-like strs → interned           (use == for values, never is)
```

## Memory tools
```python
import tracemalloc
tracemalloc.start()
snap = tracemalloc.take_snapshot()
for s in snap.statistics("lineno")[:5]: print(s)
```

## Gotchas
- `del x` = decref + unbind, NOT free (freed at refcount 0).
- `getrefcount` reports +1 (temp arg).
- cycles need `gc`; disabling gc → cycle leaks.
- `__del__` timing unreliable → use `with`.
- `id()` is per-run only.
- millions of boxed ints = huge → NumPy/array.
- GIL ≠ atomic compound ops → lock `+=`.

## 30-second interview answer — "how does Python manage memory?"
> "Primarily reference counting: every object has a count of references in its PyObject header; each new reference increments it, each removed one decrements it, and when it hits zero the object is freed immediately. Reference counting can't reclaim reference cycles — objects that only reference each other — so CPython also has a generational cyclic garbage collector that periodically finds and frees those. Allocation goes through pymalloc, which manages small objects in arenas, pools, and blocks for speed. And the need for atomic refcount updates is exactly why the GIL exists."
