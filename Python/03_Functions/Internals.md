# Internals — Functions

How functions, closures, decorators, and generators actually work inside CPython: code objects, cells, frames, and the generator state machine.

---

## 1. A function is a `function` object wrapping a `code` object

```python
def add(a, b):
    return a + b

print(type(add))            # <class 'function'>
print(type(add.__code__))   # <class 'code'>
```
The **function object** holds runtime bits (`__defaults__`, `__closure__`, `__globals__`, `__name__`), while the immutable **code object** (`__code__`) holds the compiled bytecode and metadata:

```python
c = add.__code__
print(c.co_varnames)    # ('a', 'b')   local/param names
print(c.co_argcount)    # 2
print(c.co_consts)      # constants used
print(c.co_names)       # global names referenced
import dis; dis.dis(add) # LOAD_FAST a; LOAD_FAST b; BINARY_OP +; RETURN_VALUE
```
`def` itself is executed at runtime: it builds the code object at compile time, then at run time creates the function object and binds the name (`MAKE_FUNCTION` + `STORE_NAME`).

---

## 2. Defaults are stored on the function object (the trap explained)

```python
def f(x, cache={}):
    cache[x] = True
    return cache

print(f.__defaults__)       # ({},)  — ONE dict, created at def time
f(1); f(2)
print(f.__defaults__)       # ({1: True, 2: True},)  — same dict, mutated!
```
`__defaults__` is a tuple built **once** when the `def` runs. Every call that doesn't pass the argument reuses that same object — which is why a mutable default accumulates state across calls. Use `None` and create inside.

---

## 3. Calls create frames

Each call pushes a **frame object** onto the call stack, holding the function's locals, the value stack, and a pointer to the previous frame:

```python
import inspect
def g():
    frame = inspect.currentframe()
    print(frame.f_locals)          # this call's local namespace
    print(frame.f_back.f_code.co_name)  # the caller's function name
    return sum(range(3))
g()
```
Locals are accessed by index via `LOAD_FAST`/`STORE_FAST` (fast array slots), not dict lookups — that's why locals are faster than globals. Frames are what a traceback walks and what the recursion limit counts. (Module 09 goes deep on frames/stack.)

---

## 4. Closures use cells and free variables

When an inner function references a variable from an enclosing function, the compiler stores that variable in a **cell** — a tiny box shared between the enclosing frame and the closure — so the value survives after the outer function returns.

```python
def make(factor):
    def mul(x):
        return x * factor
    return mul

m = make(10)
print(m.__closure__)                     # (<cell at 0x...: int object at 0x...>,)
print(m.__closure__[0].cell_contents)    # 10
print(m.__code__.co_freevars)            # ('factor',)  — free vars of mul
print(make.__code__.co_cellvars)         # ('factor',)  — cell vars of make
```
Bytecode uses `LOAD_DEREF`/`STORE_DEREF` (through the cell) instead of `LOAD_FAST`. **Because closures reference the cell, not a snapshot value, they see the variable's *final* value** — the root of the late-binding trap:

```python
fns = [lambda: i for i in range(3)]
# all three lambdas share the SAME cell for i; after the loop i == 2
print([f() for f in fns])                # [2, 2, 2]
print(fns[0].__closure__ is None)        # False — they close over i's cell
```
`nonlocal` makes assignment target the enclosing cell rather than creating a new local.

---

## 5. Decorators are ordinary function application at definition time

```python
def deco(f):
    print("decorating", f.__name__)
    return f

@deco
def hello(): ...        # prints "decorating hello" AT DEFINITION TIME
```
`@deco` above `def hello` is exactly `hello = deco(hello)`, run once when the module is imported. That's why decorator *setup* cost is paid once, and why a decorator can register a function in a table (as web frameworks do) at import time.

```python
import dis
dis.dis(compile("@deco\ndef h(): pass", "<s>", "exec"))
# ...MAKE_FUNCTION h; LOAD deco; CALL; STORE_NAME h
```

### Why `functools.wraps` matters, mechanically
```python
import functools
def bad(f):
    def w(*a, **k): return f(*a, **k)
    return w
def good(f):
    @functools.wraps(f)
    def w(*a, **k): return f(*a, **k)
    return w

@bad
def x(): "docs"
@good
def y(): "docs"
print(x.__name__, x.__doc__)   # w None       ← metadata lost
print(y.__name__, y.__doc__)   # y docs        ← preserved
```
`wraps` copies `__name__`, `__doc__`, `__module__`, `__qualname__`, `__dict__`, and sets `__wrapped__` so tools can unwrap.

---

## 6. Generators are paused frames (a state machine)

A generator function compiles with a `CO_GENERATOR` flag. Calling it does **not** run the body — it creates a **generator object** that owns a *suspended frame*:

```python
def gen():
    print("start")
    yield 1
    print("resumed")
    yield 2

g = gen()                 # nothing printed — body not run yet
print(g.gi_frame is not None)   # True — it holds a frame
next(g)                   # prints 'start', returns 1, frame SUSPENDS at yield
next(g)                   # prints 'resumed', returns 2
print(g.gi_frame)         # None after exhaustion
```

```
   generator object
     ├─ gi_frame       ← the paused frame (locals + instruction pointer)
     ├─ gi_code        ← the code object
     └─ gi_running     ← is it currently executing?

   next() ──▶ resume frame at saved instruction pointer
              run until next `yield` (save state) or return (StopIteration)
```

`yield` compiles to a `YIELD_VALUE` op that saves the frame's state (locals + where it paused) and hands control back. The frame isn't destroyed — it's parked, ready to resume. This pause/resume of a real frame is *the* mechanism behind lazy evaluation, and it's the same machinery `async`/`await` builds on (Module 08).

```python
import dis
dis.dis(gen)              # look for YIELD_VALUE and RESUME
```

### `send`, `throw`, `close`
Generators are two-way: `g.send(value)` resumes and makes `yield` evaluate to `value`; `g.throw(exc)` raises inside the generator; `g.close()` raises `GeneratorExit`. This is the basis of coroutines (Module 08).

---

## 7. Memory: generator vs list

```python
import sys
print(sys.getsizeof([x for x in range(100_000)]))   # ~800 KB
print(sys.getsizeof((x for x in range(100_000))))    # ~200 bytes
```
The list materializes 100k objects; the generator stores only its frame. For a pipeline over huge data, this is the difference between OOM and O(1) memory.

---

## 8. `lru_cache` internals (memoization)

`functools.lru_cache` wraps the function, keying a dict on the (hashable) arguments and returning cached results on hits. Requirements/implications:
- Arguments must be **hashable** (so `lru_cache` can't cache calls with list/dict args).
- Positional vs keyword calls with the same values are cached separately.
- `maxsize` bounds the cache with an LRU eviction policy; `maxsize=None` (or `@cache` in 3.9+) is unbounded.
- Inspect with `fn.cache_info()`; clear with `fn.cache_clear()`.

---

## Summary

- A function = `function` object (runtime state) wrapping an immutable `code` object (bytecode + metadata). `def` runs `MAKE_FUNCTION` at runtime.
- `__defaults__` is built **once** → mutable-default trap.
- Each call pushes a **frame**; locals use fast `LOAD_FAST` slots; the recursion limit counts frames.
- Closures capture variables via **cells** (`__closure__`, `LOAD_DEREF`); they see the variable's final value → **late binding**.
- `@deco` = `f = deco(f)` executed at import time; `functools.wraps` restores metadata.
- Generators own a **suspended frame**; `yield`/`YIELD_VALUE` save and resume state — a true state machine, and the basis of async.
- Generators use O(1)-ish memory vs O(n) for lists.
- `lru_cache` memoizes on hashable args with LRU eviction.

## Revision notes

1. `f.__code__` (bytecode/metadata) vs `f` (defaults/closure/globals).
2. `__defaults__` created once → shared mutable default bug.
3. Closures use cells → capture the variable, not a snapshot → late binding.
4. `@deco` runs at definition; always `functools.wraps`.
5. Calling a generator builds an object with a paused frame; `next()` resumes to the next `yield`.
6. Generators ≈ O(1) memory; lists ≈ O(n).
