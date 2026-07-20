# Coding Exercises — Python Internals

**goal → task → success check.** These are diagnostic/introspection exercises — you *observe* the machine.

---

## Beginner

### B1 — Refcount tracker
Print `sys.getrefcount` of an object as you bind more names, store it in a list, then `del` them. Explain each change (and the +1 temp).
✅ You predict every count.

### B2 — Immediate free
Add `__del__` to a class; show the object is freed the instant its last reference goes (rebinding/`del`), before program end.
✅ `__del__` fires immediately.

### B3 — Create a cycle
Build two objects that reference each other; `del` both names; show they aren't freed until `gc.collect()`.
✅ Freed only after collect.

### B4 — GC introspection
Print `gc.get_threshold`, `gc.get_count`, run `gc.collect()`, report freed count.
✅ You can read the counters.

### B5 — Tracked vs untracked
Use `gc.is_tracked` on int, str, tuple, list, dict, a tuple-of-lists.
✅ You explain why each is/isn't tracked.

### B6 — Object sizes
`sys.getsizeof` for int (small/huge), str, empty/full list, dict, set. Explain the overhead.
✅ You explain why an int is ~28 bytes.

### B7 — Interning check
Show `256 is 256` vs `257 is 257`, and `sys.intern` forcing string identity.
✅ You explain the cache.

### B8 — Disassemble
`dis.dis` a small function; label each opcode and the stack effect.
✅ You narrate the stack machine.

### B9 — Constant folding
`dis` a constant expression vs one with a variable; identify the folded constant.
✅ You spot `LOAD_CONST` of the pre-computed value.

### B10 — Frame inspection
Use `inspect.currentframe()` to print the current function name, caller name, and locals.
✅ You walk `f_back`.

---

## Intermediate

### I1 — Leak hunter
Write code with a growing global cache; use `tracemalloc` to find where memory grows; fix by bounding the cache.
✅ You locate the allocation site and stop the growth.

### I2 — Who references this?
Given a suspicious object, use `gc.get_referrers` to find what's keeping it alive.
✅ You identify the holder.

### I3 — Break a cycle with weakref
Model a parent/child cycle; break the back-reference with `weakref`; show no cycle remains (freed by refcounting alone).
✅ `gc.is_tracked`/collect confirms no cycle garbage.

### I4 — LOAD_FAST vs LOAD_GLOBAL benchmark
Benchmark a loop using a global vs a localized copy; disassemble both; explain the difference.
✅ Local is faster; you show the opcodes.

### I5 — Manual compile/exec
Use `compile` + `exec` to run source from a string in a controlled namespace; disassemble the code object.
✅ Runs correctly; you read the bytecode.

### I6 — Symbol table walk
Use `symtable` to classify names in a nested-function snippet as local/global/free/cell.
✅ Classification matches LEGB expectations.

### I7 — __slots__ memory study
Measure memory for 1M plain vs slotted instances; report the difference.
✅ Quantified savings.

### I8 — GC generations demo
Create objects, trigger collections, and observe promotion across generations (`gc.get_count`, `gc.collect(generation)`).
✅ You show survivors promoted.

### I9 — Adaptive interpreter
On 3.11+, run a hot loop then `dis.dis(fn, adaptive=True)`; find a specialized opcode.
✅ You spot e.g. `BINARY_OP_ADD_INT`.

### I10 — Refcount of shared constants
Show that many references to `None`/small ints share one object (`id` equality, huge refcounts).
✅ You explain singletons.

---

## Advanced

### A1 — Mini memory profiler
Build a tool that snapshots `tracemalloc`, runs a function, and reports the top allocation sites + total growth.
✅ Useful report. (Seed of the capstone.)

### A2 — Cycle detector
Without `gc`, write a function that, given a root, detects whether the reachable object graph contains a cycle (track visited by `id`).
✅ Correctly flags cycles.

### A3 — Bytecode explorer
A tool that takes source and prints tokens/AST/bytecode side by side with explanations of each opcode.
✅ Clear multi-stage view. (Seed of the capstone.)

### A4 — Object graph visualizer
Given an object, walk `gc.get_referents` to build and print (ASCII) its reference graph to depth N.
✅ Correct graph; handles cycles.

### A5 — Refcount-aware simulator
Simulate reference counting for a sequence of bind/del/store operations and predict when each object would be freed.
✅ Matches actual `__del__` firing.

---

## Real-world

### R1 — Diagnose a real leak
Take a script that leaks (unbounded cache / lingering references / cycle) and use `tracemalloc` + `gc` to find and fix it; document the root cause.
✅ Memory stabilizes; write-up explains why.

### R2 — Memory optimization pass
Take a data-heavy class used for millions of instances; apply `__slots__` (and/or switch to NumPy/arrays); measure before/after RSS.
✅ Documented reduction.

### R3 — Performance explanation
Given two equivalent functions with different speeds, use `dis` + `timeit` + the adaptive interpreter to *explain* the difference (globals vs locals, allocations, specialization).
✅ Evidence-based explanation.

---

## Diagnostic drills

1. **Predict the free order** of several objects given bind/del/rebind operations; verify with `__del__`.
2. **Spot the cycle** in a given object graph and break it minimally.
3. **Explain** why `sys.getsizeof([1,2,3])` is what it is (list overhead + pointers).
4. **Trace** a bytecode disassembly's stack, instruction by instruction.
5. **Locate** the allocation causing growth using `tracemalloc` snapshot diffs.

---

## Self-grading

- **Refcounting:** can you predict when each object is freed, accounting for the temp-arg +1?
- **Cycles:** did you *break* the cycle (weakref/restructure) or just rely on `gc`?
- **Leaks:** did `tracemalloc` point you to the exact site, and did RSS stabilize after the fix?
- **Bytecode:** can you narrate a disassembly's stack operations without running it?
- **Memory:** can you quantify the `__slots__`/NumPy savings with numbers?

**Mastery bar for Module 09:** build the mini memory profiler (A1) and bytecode explorer (A3), diagnose a real leak (R1) end to end, and explain the object lifecycle (create → INCREF → DECREF → free / cycle → GC) fluently.
