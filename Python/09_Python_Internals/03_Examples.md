# Examples — Python Internals

Type each; predict output first. These make the invisible visible — refcounts, cycles, bytecode, memory.

---

## 1. The object header: id, type, refcount

```python
import sys
x = [1, 2, 3]
print(id(x))                    # address (identity)
print(type(x))                  # <class 'list'> (ob_type)
print(sys.getrefcount(x))       # ob_refcnt (+1 for the temp arg): e.g. 2
print(x.__sizeof__())           # bytes for the object itself
```

## 2. Watching reference counts change

```python
import sys
a = object()
print(sys.getrefcount(a))       # 2 (a + temp)
b = a
print(sys.getrefcount(a))       # 3 (b added a ref)
lst = [a, a, a]
print(sys.getrefcount(a))       # 6 (3 more from the list)
del b
print(sys.getrefcount(a))       # 5
del lst
print(sys.getrefcount(a))       # 2  (back to a + temp)
```

## 3. Immediate reclamation (refcount → 0)

```python
class Loud:
    def __init__(self, name): self.name = name
    def __del__(self): print(f"{self.name} freed")

x = Loud("A")
x = Loud("B")     # "A freed"  ← A's refcount hit 0 the instant x was rebound
del x             # "B freed"
print("after del")
# Order: A freed / B freed / after del  — freed IMMEDIATELY, not at program end
```

## 4. A reference cycle (refcounting alone leaks it)

```python
import gc

class Node:
    def __del__(self): print("Node freed")

a = Node()
b = Node()
a.other = b       # a → b
b.other = a       # b → a  (cycle)
del a, b          # neither refcount reaches 0 (they reference each other)
print("deleted names; objects NOT freed yet (cycle)")
gc.collect()      # NOW the cyclic GC reclaims them → "Node freed" x2
print("after gc.collect")
```

## 5. Inspecting the garbage collector

```python
import gc
print(gc.get_threshold())    # (700, 10, 10) — gen0/1/2 thresholds
print(gc.get_count())         # current allocation counters
print(gc.isenabled())         # True
freed = gc.collect()          # force full collection
print("freed:", freed)        # number of unreachable objects collected
# gc.disable()                # refcounting still works; cycles just won't be reclaimed
```

## 6. Which objects the GC tracks

```python
import gc
print(gc.is_tracked(42))          # False — ints can't form cycles
print(gc.is_tracked("hi"))        # False — str
print(gc.is_tracked([]))          # True  — containers can reference others
print(gc.is_tracked((1, 2)))      # False — tuple of atomics (optimized out)
print(gc.is_tracked(([],)))       # True  — tuple containing a container
```

## 7. Small-integer interning (the cache)

```python
a = 256; b = 256
print(a is b)                # True — cached (-5..256)
a = 257; b = 257
print(a is b)                # False (usually) — not cached
print(id(0) == id(0))        # True — same cached zero
# strings:
import sys
s1 = "hello"; s2 = "hello"
print(s1 is s2)              # True — interned identifier-like literal
s3 = sys.intern("a b"); s4 = sys.intern("a b")
print(s3 is s4)              # True — force interning
```

## 8. Object memory cost

```python
import sys
print(sys.getsizeof(0))          # ~28 bytes (a full int object!)
print(sys.getsizeof(1))          # ~28
print(sys.getsizeof(10**100))    # bigger — arbitrary precision grows
print(sys.getsizeof(""))         # ~49
print(sys.getsizeof("a"))        # ~50
print(sys.getsizeof([]))         # ~56 (empty list overhead)
print(sys.getsizeof({}))         # ~64
# a Python int is ~28 bytes vs 8 bytes for a C int64 — the PyObject overhead
```

## 9. __slots__ removes the per-instance dict

```python
import sys
class Plain:
    def __init__(self): self.x = 1; self.y = 2
class Slotted:
    __slots__ = ("x", "y")
    def __init__(self): self.x = 1; self.y = 2

p = Plain()
print(sys.getsizeof(p), sys.getsizeof(p.__dict__))   # object + separate dict
s = Slotted()
print(sys.getsizeof(s))                               # smaller; no __dict__
# print(s.__dict__)   # AttributeError
```

## 10. Frames and the call stack

```python
import inspect
def c():
    frame = inspect.currentframe()
    print("in:", frame.f_code.co_name)               # c
    print("caller:", frame.f_back.f_code.co_name)    # b
    print("locals:", frame.f_locals)
def b(): c()
def a(): b()
a()

import sys
print(sys.getrecursionlimit())    # ~1000 (max frames)
```

## 11. Bytecode and the code object

```python
import dis
def f(a, b):
    c = a + b
    return c

co = f.__code__
print(co.co_varnames)    # ('a', 'b', 'c')
print(co.co_argcount)    # 2
print(co.co_consts)      # (None,)
print(co.co_stacksize)   # max value-stack depth
dis.dis(f)
#   LOAD_FAST a; LOAD_FAST b; BINARY_OP +; STORE_FAST c; LOAD_FAST c; RETURN_VALUE
```

## 12. Constant folding (compiler optimization)

```python
import dis
dis.dis("x = 2 * 60 * 60")     # LOAD_CONST 7200  — folded at compile time!
dis.dis("x = a * 60 * 60")     # NOT folded — 'a' unknown until runtime
```

## 13. LOAD_FAST (local) vs LOAD_GLOBAL (dict lookup)

```python
import dis
g = 10
def uses_global(): return g          # LOAD_GLOBAL — dict lookup (slower)
def uses_local():
    x = 10
    return x                          # LOAD_FAST — array slot (faster)
dis.dis(uses_global)
dis.dis(uses_local)
# Localizing a global (x = g) in a hot loop is a real micro-optimization.
```

## 14. Compile and exec manually

```python
src = "result = sum(range(100))"
code = compile(src, "<string>", "exec")   # returns a code object
print(type(code))                          # <class 'code'>
ns = {}
exec(code, ns)                             # run it in namespace ns
print(ns["result"])                        # 4950
import dis; dis.dis(code)
```

## 15. Symbol table

```python
import symtable
src = "def f(x):\n  y = x + 1\n  return y"
st = symtable.symtable(src, "<s>", "exec")
func = st.get_children()[0]
print(func.get_name())        # f
print(func.get_locals())      # ('x', 'y')
print(func.lookup("x").is_parameter())   # True
```

## 16. Weak references and the object model

```python
import weakref
class N: pass
n = N()
r = weakref.ref(n)
print(r() is n)         # True — alive
del n
print(r())              # None — collected (weakref doesn't count toward liveness)
```

---

## Predict-then-run challenge

```python
import sys, gc

# refcount of a fresh object
x = []
print(sys.getrefcount(x))       # 2 (x + temp arg)

# cycle survives del, dies on collect
a = {}; a['self'] = a           # self-referential cycle
del a
print(gc.collect() >= 1)        # True — the cycle was collected

# interning
print(256 is 256, 257 is 257)   # True, (often) False

# int is a heavy object
print(sys.getsizeof(1) > 8)     # True — ~28 bytes, not 8

# bytecode: is 1+2 folded?
import dis
dis.dis("y = 1 + 2")            # LOAD_CONST 3 (folded)
```
