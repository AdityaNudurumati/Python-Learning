# Internals — Python Fundamentals

Here we prove the Theory with tools. Run every command. Seeing `id()` change, watching refcounts, and disassembling assignment turns abstract rules into concrete knowledge.

---

## 1. What a name binding really is: a dict entry

Module-level names live in a real dictionary you can inspect:

```python
x = 5
print("x" in globals())     # True
print(globals()["x"])       # 5
globals()["y"] = 99         # you can even create a variable via the dict
print(y)                    # 99
```

**Takeaway:** `x = 5` is essentially `globals()["x"] = <int object 5>`. Names are keys; objects are values. A *namespace is a dict* (CPython optimizes function locals into a faster array, but the model holds).

---

## 2. `id()` = the object's address (in CPython)

```python
x = [1, 2, 3]
print(id(x))                 # e.g. 140234...  — in CPython, the memory address
print(hex(id(x)))            # same as address in hex
```
`id()` returns a unique integer constant for the object's lifetime. In CPython it's the memory address; that's an implementation detail (other Pythons may differ), but `id()` is guaranteed unique-per-live-object everywhere.

```python
a = [1]; b = a
print(id(a) == id(b))        # True  — same object  (equivalent to `a is b`)
```
`a is b` is literally `id(a) == id(b)`.

---

## 3. Reference counting, watched live

```python
import sys
x = object()
print(sys.getrefcount(x))    # e.g. 2  (x itself + the temporary arg to getrefcount)
y = x
print(sys.getrefcount(x))    # 3  — y added a reference
del y
print(sys.getrefcount(x))    # 2  — reference removed
```
> `getrefcount` always reports one *extra* because passing `x` as an argument creates a temporary reference. Watch the *changes*, not the absolute value.

When the count hits 0, CPython frees the object immediately (Module 09 has the full GC story).

---

## 4. Interning — the small-int and string cache

```python
# Small integers -5..256 are pre-created at interpreter startup
for n in (-5, 0, 256, 257, -6):
    a = n; b = n
    print(f"{n}: {a is b}")
# -5: True, 0: True, 256: True, 257: False, -6: False
```
Why? These values appear constantly (loop counters, indices), so CPython creates them once and reuses them — saving memory and allocation time.

```python
# String interning
import sys
a = "hello"; b = "hello"
print(a is b)                # True — compile-time interned
a = "hello world"; b = "hello world"
print(a is b)                # may be False (has a space; not auto-interned)
a = sys.intern("hello world"); b = sys.intern("hello world")
print(a is b)                # True — you can force interning
```
Interning strings speeds up dict lookups (keys compared by identity first). CPython auto-interns identifier-like string literals.

---

## 5. Disassembling assignment

```python
import dis
dis.dis("x = 5")
```
```
  0  RESUME        0
  1  LOAD_CONST    0 (5)      # push the int object 5
     STORE_NAME    0 (x)      # bind name 'x' to it
     RETURN_CONST  1 (None)
```
Now aliasing:
```python
dis.dis("b = a")
#   LOAD_NAME  a     # fetch the object a refers to
#   STORE_NAME b     # bind b to the SAME object — no copy op exists
```
There is literally **no copy instruction**. That's the bytecode-level proof that `b = a` shares the object.

---

## 6. `+=` vs `+` on lists — the bytecode difference

```python
import dis
dis.dis("x = x + [1]")   # uses BINARY_OP (+)  → builds a NEW list, rebinds x
dis.dis("x += [1]")       # uses BINARY_OP (+=) / INPLACE → calls list.__iadd__, MUTATES
```
For a list, `+=` invokes `__iadd__`, which extends the existing object in place and returns the same object. `+` invokes `__add__`, which returns a brand-new list. This is *why* an aliased list sees `+=` but not `x = x + [...]`. (For immutables like `int`/`str`, both create new objects because there's no in-place option.)

---

## 7. Memory model diagram — a full trace

```python
a = [1, 2]
b = a
b.append(3)
c = list(a)      # copy
```
```
STEP 1: a = [1, 2]
   a ──▶ ┌ list obj #1 ┐
         │ [1, 2]      │  refcount 1
         └─────────────┘

STEP 2: b = a
   a ──▶ ┌ list obj #1 ┐ ◀── b
         │ [1, 2]      │  refcount 2   (no new object!)
         └─────────────┘

STEP 3: b.append(3)   (mutates obj #1 in place)
   a ──▶ ┌ list obj #1 ┐ ◀── b
         │ [1, 2, 3]   │  refcount 2   (a sees it too)
         └─────────────┘

STEP 4: c = list(a)   (new object)
   a ──▶ ┌ obj #1     ┐ ◀── b       c ──▶ ┌ obj #2   ┐
         │ [1, 2, 3]  │                    │ [1,2,3]  │  independent
         └────────────┘                    └──────────┘
```

---

## 8. Stack vs heap in CPython

- **All Python objects live on the heap.** There is no "stack allocation of an int" like in C.
- The **value stack** (per frame) and the **call stack** hold *references* (pointers) to those heap objects, plus frame bookkeeping.
- Function locals are stored in the frame; the compiler assigns each local a slot index (`co_varnames`), accessed via the fast `LOAD_FAST`/`STORE_FAST` opcodes instead of dict lookups.

```python
def f(a, b):
    c = a + b
    return c
print(f.__code__.co_varnames)   # ('a', 'b', 'c') — the local slots
print(f.__code__.co_nlocals)    # 3
```
(Module 09 covers frames, the stack, and pymalloc in depth.)

---

## 9. `bool` really is an `int`

```python
print(True == 1, False == 0)       # True True
print(True + True + True)          # 3
print(isinstance(True, int))       # True
print(int.__subclasses__())        # includes <class 'bool'>
import dis; dis.dis("x = True")    # LOAD_CONST True — it's a cached singleton object
```
`True` and `False` are singleton `int` subclass instances. This is why `sum([True, False, True])` counts truthy items — a handy idiom.

---

## 10. `None` is a singleton

```python
print(type(None))            # <class 'NoneType'>
a = None; b = None
print(a is b)                # True — there is exactly ONE None object
print(id(None) == id(None))  # True
```
That singleton nature is *why* `is None` is the correct, fast identity check — there's only one `None` to compare against.

---

## 11. Measuring the cost of the string-concat trap

```python
import timeit

def concat():          # O(n^2): each += builds a new string
    s = ""
    for i in range(10_000):
        s += "x"
    return s

def joiner():          # O(n): build a list, join once
    parts = []
    for i in range(10_000):
        parts.append("x")
    return "".join(parts)

print("concat:", timeit.timeit(concat, number=100))
print("join:  ", timeit.timeit(joiner, number=100))   # dramatically faster
```
The immutability of `str` makes in-loop concatenation quadratic. `join` is the Pythonic, linear fix. This is a real production performance bug and a common interview discussion.

---

## Summary

- A name binding is a **dict entry**: `name → object`. There is no copy opcode for `b = a`.
- `id()` is the object's address in CPython; `a is b` ⇔ `id(a) == id(b)`.
- **Reference counting** tracks live references; count 0 → freed. Watch changes with `sys.getrefcount`.
- **Interning** caches small ints (−5..256) and identifier-like strings, so `is` deceptively works for them — implementation detail.
- `+=` on a list mutates in place (`__iadd__`); `+` builds a new list (`__add__`) — visible in bytecode.
- All objects live on the **heap**; the stack holds references and frame data.
- `bool` ⊂ `int`; `None` is a unique singleton (hence `is None`).
- String concat in a loop is **O(n²)** due to immutability; use `join` for **O(n)**.

## Revision notes

1. `globals()` / `locals()` are the actual namespace dicts.
2. `sys.getrefcount(x)` reports +1 extra (the temp arg).
3. Interning is why `256 is 256` but `257 is 257` may be False.
4. `dis.dis("b = a")` shows LOAD_NAME/STORE_NAME — no copy.
5. `+=` → `__iadd__` (in place); `+` → `__add__` (new object).
6. Everything heap-allocated; `co_varnames` lists a function's local slots.
