# Theory — Python Internals

This is CPython's engine room. Everything here is *observable* — you'll verify it in `03_Examples.md`. Read slowly; this is the deepest core-Python material and the highest-signal for senior interviews.

---

## 1. The object model — `PyObject`

**Definition.** In CPython, *every* Python value is a C struct beginning with a `PyObject` header. That header contains, at minimum:
- **`ob_refcnt`** — the reference count (how many references point to this object).
- **`ob_type`** — a pointer to the object's type (its `PyTypeObject`).

```c
// simplified CPython C
typedef struct {
    Py_ssize_t ob_refcnt;       // reference count
    PyTypeObject *ob_type;      // pointer to the type
} PyObject;                       // every object starts with this
```
```
   ┌─────────────────────────────┐
   │ PyObject header             │
   │  ├─ ob_refcnt  = 3          │  ← how many references
   │  ├─ ob_type    → int type   │  ← what kind of object
   │  └─ (value/data follows...) │  ← the actual payload
   └─────────────────────────────┘
```

**Consequences (why this matters):**
- **"Everything is an object"** is literal C: ints, strings, functions, classes, modules — all start with this header.
- Every value carries **overhead** (at least the refcount + type pointer, ~16 bytes before any data) — why a Python `int` is far bigger than a C `int`, and why NumPy packs raw values instead.
- The type pointer enables **dynamic dispatch**: `x + y` looks up `x`'s type's `__add__` at runtime.
- `id(x)` returns the object's address; `type(x)` reads `ob_type`; `sys.getrefcount(x)` reads `ob_refcnt`.

---

## 2. Reference counting — the primary memory manager

**Definition.** CPython tracks, for each object, how many references point to it (`ob_refcnt`). Operations that create a reference **increment** it (`Py_INCREF`); operations that remove one **decrement** it (`Py_DECREF`). **When the count hits zero, the object is freed immediately.**

```python
import sys
a = []                       # object created, refcount 1
print(sys.getrefcount(a))    # reports 2 (a + the temporary arg to getrefcount)
b = a                        # refcount 2 (well, 3 counting the temp)
del b                        # refcount back down
c = [a]                       # a referenced inside a list → +1
```

### What changes the count
```
   +1: assignment (b = a), passing to a function, storing in a container,
       adding as an attribute, closure capture
   -1: del name, name goes out of scope (frame ends), removed from a container,
       rebinding the name to something else
```

### Advantages
- **Immediate reclamation** — memory freed the instant it's unreachable (deterministic; good cache behavior).
- **Simple** and predictable.

### Disadvantages
- **Overhead** — every reference change touches the counter (this cost is real and is one reason pure-Python is slower than C).
- **Not thread-safe** without a lock → *this is why the GIL exists* (§7).
- **Cannot reclaim reference cycles** → needs a second mechanism (§3).

### The cycle problem
```python
a = {}
b = {}
a["b"] = b          # a → b
b["a"] = a          # b → a   (a cycle!)
del a               # a's refcount: 2 → 1 (b still points to it)
del b               # b's refcount: 2 → 1 (a still points to it)
# both are now unreachable from your code, but each has refcount 1
# → reference counting ALONE would never free them → memory leak
```
Reference counting can't detect that a group of objects only reference *each other*. Enter the cyclic GC.

---

## 3. The cyclic garbage collector

**Definition.** A supplementary collector (the `gc` module) that periodically finds and frees **cycles** of container objects that are unreachable but keep each other's refcounts above zero.

### How it works (mark-and-sweep on containers)
1. It tracks **container objects** (those that can reference others: lists, dicts, instances, tuples — not atomic ints/strings, which can't form cycles).
2. Periodically, it computes how many references to each object come from *within* the tracked set.
3. Objects with **no references from outside** the set are unreachable cycles → collected (their `__del__` may run, then memory freed).

### Generational hypothesis
Most objects die young. So the GC uses **three generations** (0, 1, 2):
```
   new objects ──▶ gen 0 (collected often)
        survive ──▶ gen 1 (collected less often)
          survive ──▶ gen 2 (collected rarely — long-lived objects)
```
Collecting young generations frequently and old ones rarely is efficient: it focuses effort where garbage is likely.

### When does it run?
Automatically, when the number of allocations minus deallocations in a generation exceeds a threshold:
```python
import gc
print(gc.get_threshold())    # (700, 10, 10) by default
print(gc.get_count())         # current allocation counters
gc.collect()                  # force a full collection; returns objects freed
gc.disable()                  # turn OFF cyclic GC (refcounting still runs)
```

### Key point
**Reference counting does 95%+ of the work** (immediately, for non-cyclic garbage). The cyclic GC exists *only* to clean up the reference cycles that counting can't. You can even `gc.disable()` and non-cyclic objects still get freed by refcounting.

```
   MEMORY RECLAMATION IN CPYTHON
   ┌───────────────────────────────────────────────┐
   │ reference counting  → frees objects at refcnt=0 │  (immediate, most objects)
   │ cyclic GC (gc)      → frees unreachable cycles  │  (periodic, containers only)
   └───────────────────────────────────────────────┘
```

---

## 4. Memory allocation — pymalloc

CPython doesn't call the OS `malloc` for every tiny object (too slow). It has a layered allocator optimized for many small, short-lived objects:

```
   ┌────────────────────────────────────────────────┐
   │ Layer 3: object-specific allocators (int, list) │
   │ Layer 2: pymalloc — the small-object allocator  │  objects ≤ 512 bytes
   │ Layer 1: raw allocator (malloc/free wrappers)   │
   │ Layer 0: the OS                                  │
   └────────────────────────────────────────────────┘
```

### pymalloc structure: arenas → pools → blocks
```
   ARENA (256 KB, from the OS)
     └─ POOLS (4 KB each)
          └─ BLOCKS (fixed size: 8, 16, 24, ... up to 512 bytes)
             each block holds one small object of that size class
```
- **Blocks**: the actual small-object slots, grouped by size class.
- **Pools**: a 4KB page of same-size blocks.
- **Arenas**: 256KB chunks requested from the OS, subdivided into pools.

This means allocating a small object is usually just grabbing a free block from a pool — extremely fast, and it avoids fragmentation. Objects > 512 bytes go to the raw allocator. Freed memory returns to the pool for reuse (this is the "reused for future objects" from Module 01 §10.5).

### Free lists
Some types keep **free lists** of pre-allocated, ready-to-reuse objects (small ints are cached/interned; frames, tuples, and floats have free lists) — avoiding repeated allocation of very common objects.

---

## 5. Stack vs heap in CPython

- **All Python objects live on the heap.** There is no stack allocation of a Python `int` like C's stack variables.
- **The C call stack** holds the interpreter's own C function frames.
- **The Python call stack** is a chain of **frame objects** (also heap-allocated), one per active function call.
- Each frame has a **value stack** (the operand stack the bytecode manipulates) and holds the function's locals.

```
   Python call stack (frames)         each frame:
   ┌────────────────┐                 ┌──────────────────────┐
   │ frame: main    │                 │ f_locals  (locals)    │
   ├────────────────┤                 │ value stack (operands)│
   │ frame: a()     │  ──f_back──▶     │ f_back → caller frame │
   ├────────────────┤                 │ f_code → code object  │
   │ frame: b()     │  ← current       │ f_lasti → instr ptr   │
   └────────────────┘                 └──────────────────────┘
```
The recursion limit (~1000, Module 03) bounds this frame chain. A traceback is a walk back through `f_back` pointers. Generators/coroutines (Modules 03/08) are *suspended frames* kept alive on the heap.

---

## 6. Namespaces, symbol tables, and name resolution

- A **namespace** is a dict mapping names → objects (Module 01). Module globals live in `module.__dict__`; instance attributes in `instance.__dict__`.
- **Function locals are optimized**: at compile time, the **symbol table** analysis assigns each local a slot index. Locals are stored in a fast array on the frame, accessed via `LOAD_FAST`/`STORE_FAST` (array index) — not dict lookups. That's why locals are faster than globals (`LOAD_GLOBAL` is a dict lookup).
- The compiler builds a **symbol table** for each scope to classify names as local, global, free (closure), or cell — this drives LEGB (Module 01) and closure cells (Module 03).

```python
import symtable
st = symtable.symtable("def f(x):\n y=x\n return y", "<s>", "exec")
print(st.get_children()[0].get_locals())   # ('x', 'y')
```

---

## 7. Why the GIL exists — from first principles

Now you can state it *rigorously*:
1. Memory is managed by **reference counting** (§2): `Py_INCREF`/`Py_DECREF` on every reference change.
2. These increment/decrement operations must be **atomic** — if two threads modify the same object's `ob_refcnt` concurrently, updates can be lost → premature free (crash) or leak.
3. The simplest way to guarantee atomicity while keeping single-threaded code fast is a **single global lock** — the GIL — so only one thread touches refcounts (runs bytecode) at a time.
4. Fine-grained per-object locking was historically *slower* for the common single-threaded case.

So: **the GIL is a direct consequence of refcount thread-safety.** The **free-threaded build (PEP 703, 3.13+)** removes the GIL by using *biased reference counting* and per-object locks — solving the atomicity problem differently. This is the complete, first-principles answer interviewers want (Module 08 gave the practical view).

---

## 8. Bytecode and the code object (revisited with depth)

Source → tokens → AST → **bytecode** → PVM (Module 00). The compiled bytecode + metadata lives in a **code object**:

```python
def f(a, b):
    c = a + b
    return c

co = f.__code__
print(co.co_code)        # b'...'  raw bytecode bytes
print(co.co_consts)      # constants (None, literals)
print(co.co_varnames)    # ('a','b','c') local slot names
print(co.co_names)       # global/attr names referenced
print(co.co_argcount)    # 2
print(co.co_stacksize)   # max value-stack depth needed
import dis; dis.dis(f)    # human-readable disassembly
```

### The evaluation loop
The PVM (`Python/ceval.c`) is a giant loop that fetches each bytecode instruction and executes it on the frame's value stack (Module 00 §5–6). Modern CPython (3.11+) adds:
- **Zero-cost exceptions** (exception tables — Module 06).
- **A specializing adaptive interpreter** (PEP 659): hot instructions are rewritten in place to type-specialized fast paths (`BINARY_OP` → `BINARY_OP_ADD_INT`).
- **An experimental JIT** (3.13+).

### Compiler optimizations you can see
- **Constant folding**: `2 * 60 * 60` → `7200` at compile time.
- **Peephole/AST optimizations**: dead-code removal, small tuple/set literal caching.

---

## 9. The import system internals (from Module 07, at the C level)

`import` is implemented in `importlib` (bootstrapped from `Lib/importlib/_bootstrap.py`, frozen into the interpreter). It: checks `sys.modules`, walks `sys.meta_path` finders to get a **spec** + **loader**, the loader creates the module object and `exec`s its code object into the module's `__dict__`, then binds the name. The `.pyc` cache stores the compiled code object with a header (magic number + source hash/mtime) so unchanged modules skip recompilation. (Module 07 §3, `04_Internals.md`.)

---

## 10. Putting it all together — the lifecycle of an object

```
   x = [1, 2, 3]
        │
        ▼  pymalloc grabs a block; PyListObject created; ob_refcnt = 1
   y = x
        │
        ▼  Py_INCREF → ob_refcnt = 2
   del x
        │
        ▼  Py_DECREF → ob_refcnt = 1  (y still references it — stays alive)
   del y
        │
        ▼  Py_DECREF → ob_refcnt = 0  → freed IMMEDIATELY; block returns to the pool
   (if it had been in a cycle, the cyclic GC would reclaim it later instead)
```
This single trace ties together the object model, refcounting, pymalloc, and GC — the whole engine room.

---

## Summary

- Every value is a **`PyObject`** with a **refcount** + **type pointer** → "everything is an object," with real per-object overhead.
- **Reference counting** frees objects the instant `ob_refcnt` hits 0 — immediate, simple, but has overhead, isn't thread-safe, and can't reclaim **cycles**.
- The **cyclic GC** (generational, containers only) reclaims unreachable cycles; refcounting does the bulk of the work.
- **pymalloc** allocates small objects fast via **arenas → pools → blocks**; freed memory is reused.
- **All objects are on the heap**; execution runs on a chain of **frame objects**, each with a **value stack** and fast local slots.
- **Locals** use fast array slots (`LOAD_FAST`); globals are dict lookups — the compiler's **symbol table** decides.
- **The GIL exists because refcount updates must be atomic** — the free-threaded build changes this.
- **Bytecode** lives in a **code object**; the PVM eval loop runs it, now with adaptive specialization + (soon) a JIT.

## Revision notes

1. `PyObject` = refcount + type pointer; everything starts with it.
2. Refcounting: +1 on ref, −1 on removal, free at 0; immediate but can't do cycles.
3. Cyclic GC: generational (0/1/2), containers only, reclaims cycles; `gc.collect()`.
4. pymalloc: arena(256KB)→pool(4KB)→block(≤512B); free lists for common types.
5. All heap; frames chain via `f_back`; locals = fast slots, globals = dict.
6. GIL ⇐ atomic refcount updates; PEP 703 removes it via per-object locks.
7. Code object holds bytecode + metadata; adaptive specializing interpreter (3.11+), JIT (3.13+).
