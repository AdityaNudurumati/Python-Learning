# Internals (Deeper) — Python Internals

This file goes below `02_Theory.md`: the C structs, the exact pymalloc layers, the eval-loop mechanics, and the free-threaded future. This is "reading the interpreter" depth.

---

## 1. The C-level object structs

```c
// Include/object.h (simplified)
typedef struct _object {
    Py_ssize_t ob_refcnt;         // reference count
    PyTypeObject *ob_type;        // type
} PyObject;

// variable-size objects (list, tuple, str, bytes, int) add a length:
typedef struct {
    PyObject ob_base;
    Py_ssize_t ob_size;           // number of items
} PyVarObject;
```
- **Fixed-size** objects (float, small structs) use `PyObject`.
- **Variable-size** objects (list, tuple, int, str) use `PyVarObject` (they carry a length/`ob_size`).
- A CPython `int` (`PyLongObject`) stores its value as an array of 30-bit "digits" → arbitrary precision, but with a full object header, so even `0` is ~28 bytes.
- The `PyTypeObject` a type points to holds function pointers (`tp_new`, `tp_dealloc`, `tp_as_number->nb_add`, ...) — the C implementation of dunder methods. `x + y` becomes `type(x)->tp_as_number->nb_add(x, y)`.

---

## 2. INCREF/DECREF in C

```c
#define Py_INCREF(op)  ((op)->ob_refcnt++)
#define Py_DECREF(op)  do {                        \
    if (--(op)->ob_refcnt == 0)                     \
        _Py_Dealloc((PyObject *)(op));              \
} while (0)
```
Every reference change is a counter mutation; at zero, `tp_dealloc` runs (which may call `__del__`, decref the object's own references — potentially cascading frees — and return memory to the allocator). **These `++`/`--` are exactly what the GIL protects.** In the free-threaded build they become atomic/biased operations.

---

## 3. The cyclic GC algorithm (how it finds cycles)

The collector runs a mark-and-sweep restricted to **tracked container objects**:
1. For each tracked object, copy its refcount into a temporary `gc_refs`.
2. For every reference *from one tracked object to another*, decrement the target's `gc_refs`. After this pass, `gc_refs` = references from *outside* the tracked set.
3. Objects with `gc_refs > 0` are reachable from outside → **roots**; mark them and everything they reach as reachable.
4. Whatever remains unreachable is a **cycle of garbage** → finalize (`__del__`) and free.

```
   Before:  A.refcnt=1  B.refcnt=1   (A↔B cycle, no external refs)
   Subtract internal refs: A.gc_refs=0, B.gc_refs=0  → both unreachable → collect
```
Generations (0/1/2) limit how much of the heap each collection scans; survivors are promoted. `gc.freeze()` moves current objects out of collection scope (a startup optimization for long-lived data).

---

## 4. pymalloc layers in detail

```
   Object allocators (per type: PyLong_FromLong reuses small-int cache, etc.)
        │
   pymalloc (obmalloc.c) — for requests ≤ 512 bytes
        │  ARENA (256 KB mmap'd from OS)
        │    └─ POOL (4 KB, one size class)
        │         └─ BLOCK (8,16,24,...,512 B) ← handed out
        │  size classes rounded up to a multiple of 8/16
        │
   PyMem_RawMalloc → malloc()  — for requests > 512 bytes
        │
   OS (mmap/sbrk)
```
- Small allocations hit a **per-size-class free list of blocks** — O(1), no OS call, low fragmentation.
- When a whole arena becomes free, it *can* be returned to the OS (behavior tuned over versions).
- **Free lists** for specific types: `PyFloat`, `PyTuple` (by size), frames — reuse recently-freed objects without touching pymalloc. Small ints (−5..256) and interned strings are singletons, never freed.

You can swap allocators / add debugging via `PYTHONMALLOC=debug` (adds guard bytes to catch buffer overruns and use-after-free).

---

## 5. The evaluation loop (`ceval.c`)

The heart of execution: `_PyEval_EvalFrameDefault` runs a frame's bytecode.

```c
// wildly simplified
for (;;) {
    opcode = NEXTOP();
    switch (opcode) {
        case LOAD_FAST:  PUSH(frame->localsplus[oparg]); DISPATCH();
        case LOAD_CONST: PUSH(consts[oparg]);            DISPATCH();
        case BINARY_OP:  { rhs = POP(); lhs = POP();
                           PUSH(binary_ops[oparg](lhs, rhs)); DISPATCH(); }
        case RETURN_VALUE: retval = POP(); goto exit;
        ...
    }
}
```
- **Stack machine**: operands pushed/popped on the frame's value stack.
- **Computed gotos**: on supported compilers, dispatch uses a jump table (faster than a plain switch).
- **The adaptive specializing interpreter (PEP 659, 3.11+)**: instructions have a "quickened" copy. After observing types, a generic `BINARY_OP` rewrites itself to `BINARY_OP_ADD_INT` (skips type checks); if the assumption breaks, it de-optimizes. This is why 3.11+ is markedly faster with no code changes.
- **3.13+ JIT**: an experimental copy-and-patch JIT compiles hot micro-ops to machine code.

```python
import dis
dis.dis(f, adaptive=True)      # 3.11+: see specialized opcodes after running
```

---

## 6. Frames in detail

```c
// a frame (3.11+ uses a lighter internal _PyInterpreterFrame)
struct frame {
    PyCodeObject *f_code;      // the bytecode + metadata
    PyObject *f_globals;       // module namespace
    PyObject *f_locals;        // local namespace (for classes/exec)
    PyObject **localsplus;     // fast locals + value stack (one array)
    int f_lasti;               // last instruction index
    frame *f_back;             // caller's frame
};
```
- Fast locals and the value stack share one array (`localsplus`) — `LOAD_FAST` indexes into it.
- 3.11 made frames much cheaper (no separate heap `PyFrameObject` per call unless needed) → faster function calls.
- Generators/coroutines keep their frame alive between `yield`s (Modules 03/08) — that suspended frame *is* the generator's saved state.

---

## 7. Why fast locals beat globals (measured)

```python
import timeit
setup = "g = 5"
# global lookup each iteration
t_global = timeit.timeit("g", setup=setup, number=10_000_000)
# local lookup
t_local = timeit.timeit("x", setup="x = 5", number=10_000_000)
# LOAD_GLOBAL = dict lookup (module dict, then builtins);
# LOAD_FAST   = array index → faster
```
This is why hot loops sometimes bind a global/attribute to a local first (`_len = len`) — turning repeated `LOAD_GLOBAL` into `LOAD_FAST`.

---

## 8. Interning and caching mechanics

- **Small ints (−5..256)**: pre-allocated at startup in a static array; `PyLong_FromLong` returns the cached object. That's why `256 is 256`.
- **String interning**: identifier-like literals and names are interned in a global dict so identity comparison can shortcut equality (dict key lookups compare interned keys by pointer first). `sys.intern` forces it.
- These are **implementation details** — never rely on `is` for value equality (Module 01).

---

## 9. The import system at the C level (from Module 07)

`importlib._bootstrap` is written in Python but **frozen** (compiled to bytecode and embedded in the interpreter) so it's available before the filesystem-based import works. On `import`:
1. `PyImport_ImportModule` → check `sys.modules`.
2. Walk `sys.meta_path` finders → `find_spec` → a `ModuleSpec` with a loader.
3. Loader creates the module, inserts into `sys.modules`, `exec`s the code object into `module.__dict__`.
The `.pyc` file has a header (magic number + flags + source hash/mtime); a mismatch triggers recompilation.

---

## 10. The free-threaded (no-GIL) build — how it removes the GIL

PEP 703 (3.13+, opt-in) replaces the GIL with:
- **Biased reference counting**: the owning thread does fast non-atomic increments; other threads use a slower atomic path — most refcount ops stay cheap.
- **Deferred / immortal objects**: some objects (small ints, `None`, `True`) become *immortal* (never refcounted) to avoid contention.
- **Per-object / per-collection locks** for containers, and a thread-safe allocator.
The cost is added complexity and some single-thread slowdown, plus C extensions must be updated to be safe. It's the biggest change to CPython's execution model in decades.

---

## Summary

- Objects are C structs: `PyObject` (refcount+type) / `PyVarObject` (adds length); types hold C function pointers implementing dunders.
- `Py_INCREF`/`Py_DECREF` mutate the counter; `_Py_Dealloc` at zero → the operation the GIL protects.
- Cyclic GC = mark-and-sweep over tracked containers, subtracting internal refs to find external roots; generational.
- pymalloc: arenas→pools→blocks for ≤512B; free lists for common types; `PYTHONMALLOC=debug`.
- `ceval.c` is a stack-machine loop with computed-goto dispatch, adaptive specialization (3.11+), and an experimental JIT (3.13+).
- Frames hold fast locals + value stack in one array (`LOAD_FAST` = index); cheaper since 3.11; suspended frames = generators.
- Interning/small-int cache = implementation details.
- Free-threaded build removes the GIL via biased refcounting + immortal objects + per-object locks.

## Revision notes

1. `PyObject`=refcnt+type; `PyVarObject` adds `ob_size`; dunders = C slots in the type.
2. DECREF→0 calls `_Py_Dealloc`; these ops are what the GIL serializes.
3. Cyclic GC subtracts internal refs → objects with 0 external refs are collectible cycles.
4. pymalloc arena(256K)/pool(4K)/block(≤512B) + type free lists.
5. eval loop = stack machine + adaptive specializing interpreter (3.11+) + JIT (3.13+).
6. Fast locals (array) vs globals (dict) → localize hot globals.
7. No-GIL: biased refcounting + immortal objects + per-object locks (PEP 703).
