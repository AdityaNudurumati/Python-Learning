# Interview Questions — Python Internals

🟢 easy · 🟡 medium · 🔴 hard. **Internals questions separate senior candidates** — precise, first-principles answers stand out.

---

## Memory management

**🟡 Q1. How does Python manage memory?**
> Primarily **reference counting**: each object's PyObject header holds a count; references increment it, removals decrement it, and at zero the object is freed immediately. A supplementary **generational cyclic garbage collector** reclaims reference cycles that counting can't. Allocation uses **pymalloc** (arenas/pools/blocks) for small objects.

**🟡 Q2. What is reference counting and its limitation?**
> Every object tracks how many references point to it; the count is adjusted on assignment, argument passing, container insertion, scope exit, etc. At zero, the object is freed instantly. Its limitation: it **can't reclaim reference cycles** (objects referencing each other keep each other's counts above zero), so a cyclic GC is needed.

**🟡 Q3. How does the cyclic garbage collector work?**
> It tracks container objects, periodically computes each object's references coming from *within* the tracked set, and identifies objects with no references from *outside* — those are unreachable cycles, which it finalizes and frees. It's **generational** (gen 0/1/2): young objects are collected often, survivors promoted and collected less often (most objects die young).

**🔴 Q4. What is the generational hypothesis and why three generations?**
> Most objects die young. So the GC collects generation 0 (new objects) frequently and cheaply; survivors are promoted to gen 1, then gen 2, which are scanned progressively less often. This concentrates collection effort where garbage is most likely, keeping the average cost low.

**🟢 Q5. Does `del x` free the object?**
> Not necessarily. `del x` removes the name binding and decrements the refcount by 1. The object is freed only when its count reaches 0 — if other references exist, it survives.

**🟡 Q6. Can Python leak memory?**
> Yes: unbounded growing global caches/containers, reference cycles (before GC runs or if GC is disabled), unclosed resources, and buggy C extensions. Mitigate with bounded caches, weak references, context managers, and `tracemalloc`.

**🟡 Q7. What is pymalloc?**
> CPython's allocator for small objects (≤512 bytes). It requests 256KB **arenas** from the OS, divides them into 4KB **pools** of same-size **blocks**, and hands out blocks in O(1) from per-size-class free lists — fast and low-fragmentation. Larger objects use the raw system allocator.

**🟡 Q8. Why is a Python int larger than a C int?**
> Because it's a full object: it carries the PyObject header (refcount + type pointer) plus its value (stored as arbitrary-precision digits). So even small ints are ~28 bytes vs 8 for a C int64. This is why large numeric data belongs in NumPy/array (packed C values).

---

## The GIL (from internals)

**🟡 Q9. Why does the GIL exist? (first principles)**
> Because CPython manages memory with reference counting, and the increment/decrement operations must be atomic — concurrent unsynchronized updates to an object's refcount would corrupt it (premature free or leak). The GIL, a single global lock, guarantees this simply while keeping single-threaded code fast. Fine-grained locking was historically slower for the common single-threaded case.

**🔴 Q10. How does the free-threaded build remove the GIL?**
> PEP 703 (3.13+, opt-in) uses **biased reference counting** (fast non-atomic increments by the owning thread, atomic path for others), makes some objects **immortal** (never refcounted — `None`, small ints), and adds **per-object/per-container locks** plus a thread-safe allocator — solving refcount atomicity without one global lock.

**🔴 Q11. Is `counter += 1` thread-safe with the GIL?**
> No. `+=` is read-modify-write (multiple bytecode ops); the GIL can switch threads between them, losing updates. The GIL protects individual refcount operations, not your compound statements. Use a lock.

---

## Execution model

**🟡 Q12. Stack vs heap in CPython?**
> All Python objects live on the heap. The Python "call stack" is a chain of heap-allocated **frame objects** (linked via `f_back`), each holding the function's fast locals and a value (operand) stack. The C call stack holds the interpreter's own C frames. The recursion limit bounds the frame chain.

**🟡 Q13. Why are local variables faster than globals?**
> Locals are stored in a fixed array on the frame; the compiler assigns each a slot index accessed via `LOAD_FAST` (array index). Globals require a dict lookup (`LOAD_GLOBAL`: module dict, then builtins). So localizing a hot global (`_len = len`) can speed a tight loop.

**🟡 Q14. What is a code object?**
> The compiled representation of a function/module: it holds the bytecode (`co_code`), constants (`co_consts`), local/name tables (`co_varnames`/`co_names`), arg count, required stack size, etc. It's immutable and executed by the PVM. Access via `f.__code__`; disassemble with `dis`.

**🟡 Q15. What is the adaptive specializing interpreter?**
> A CPython 3.11+ optimization (PEP 659): the interpreter observes the types flowing through hot bytecode instructions and rewrites them in place to type-specialized fast paths (e.g., a generic `BINARY_OP` becomes `BINARY_OP_ADD_INT`, skipping checks). It de-optimizes if assumptions break. It makes 3.11+ significantly faster with no code changes.

---

## Objects & bytecode

**🟡 Q16. What does every object contain at the C level?**
> A `PyObject` header: `ob_refcnt` (reference count) and `ob_type` (pointer to its type object, which holds the C function pointers implementing its behavior/dunders). Variable-size objects add `ob_size`.

**🟢 Q17. Why does `256 is 256` return True but `257 is 257` often False?**
> CPython pre-caches small integers (−5 to 256) as singletons at startup, so both names reference the same object. 257 is outside the cache, so separate objects are created. It's an implementation detail; use `==` for value comparison.

**🟡 Q18. What is constant folding?**
> A compile-time optimization where constant expressions are pre-computed. `2 * 60 * 60` compiles directly to the constant `7200` (a single `LOAD_CONST`), costing nothing at runtime. Visible via `dis`.

**🟡 Q19. How is `import` implemented internally?**
> `importlib` (frozen into the interpreter) checks `sys.modules`, walks `sys.meta_path` finders to get a spec + loader, the loader creates the module object, inserts it into `sys.modules`, and executes the module's code object into its `__dict__`. `.pyc` files cache the compiled code object keyed by a magic number + source hash/mtime.

---

## Coding / diagnostic

**🟡 Q20. Detect and break a reference cycle.**
```python
import gc
class Node:
    def __init__(self): self.parent = None; self.children = []
# cycle: parent.children -> child; child.parent -> parent
# break it: use weakref for the back-reference
import weakref
class Node2:
    def __init__(self): self._parent = None; self.children = []
    @property
    def parent(self): return self._parent() if self._parent else None
    @parent.setter
    def parent(self, p): self._parent = weakref.ref(p) if p else None
```

**🟡 Q21. Find what's keeping an object alive.**
```python
import gc
referrers = gc.get_referrers(obj)   # objects that reference obj
# combined with tracemalloc snapshots to locate leaks
```

**🟡 Q22. Read this disassembly and explain it.**
```python
import dis
dis.dis("x = a + b * c")
# LOAD_NAME a; LOAD_NAME b; LOAD_NAME c; BINARY_OP *; BINARY_OP +; STORE_NAME x
# (b*c evaluated first via precedence, pushed, then added to a — stack machine)
```

---

## Rapid-fire

| Q | A |
|---|---|
| every object has | refcount + type pointer |
| primary memory manager | reference counting |
| freed when refcount | 0 (immediately) |
| refcounting can't reclaim | cycles |
| cycles reclaimed by | cyclic GC |
| GC generations | 3 (0/1/2) |
| small-object allocator | pymalloc |
| arena / pool / block sizes | 256KB / 4KB / ≤512B |
| all objects live on | the heap |
| call stack = | chain of frames |
| local access opcode | `LOAD_FAST` |
| GIL exists because | atomic refcount updates |
| small ints cached | −5..256 |
| disassembler | `dis` |
| leak finder | `tracemalloc` |

---

## Practice protocol
Drill Q1–Q3 (memory management), Q9 (GIL first principles), Q12–Q13 (frames/locals) until they're crisp — these are *the* senior-Python internals questions. Be able to explain the full object lifecycle (create → INCREF → DECREF → free / cycle → GC) in one fluent paragraph.
