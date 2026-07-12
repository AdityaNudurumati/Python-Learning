# Internals — Exception Handling

How exceptions propagate, what a traceback object is, and how `with` desugars — the machinery behind the syntax.

---

## 1. Exceptions are objects with three linked pieces

A raised exception carries:
- the **type** (e.g. `ValueError`),
- the **value** (the instance, with its `.args` and any custom attributes),
- the **traceback** (a linked list of frames showing where it happened).

```python
import sys
try:
    1 / 0
except ZeroDivisionError as e:
    print(type(e))            # <class 'ZeroDivisionError'>
    print(e.args)             # ('division by zero',)
    print(e.__traceback__)    # <traceback object ...>
    print(sys.exc_info())     # (type, value, traceback) — the current exception
```

---

## 2. Propagation: unwinding the call stack

When an exception is raised and not caught in the current frame, Python **unwinds** the stack — popping frames one by one, running each frame's `finally`/`__exit__` on the way — until a matching `except` is found or the stack is empty (program exits, traceback printed).

```
   main()                          ← 3. no handler → prints traceback, exits
     └─ a()                        ← 2. no handler here → keep unwinding
          └─ b()                   ← 1. raises ValueError, no local handler
               raise ValueError
```
Each frame in the traceback is a link recording the file, line, and function. The traceback you see is this chain, printed most-recent-call-last.

```python
import traceback
try:
    def b(): raise ValueError("boom")
    def a(): b()
    a()
except ValueError:
    traceback.print_exc()     # prints the full frame chain: a → b → raise
```

---

## 3. The traceback object and `traceback` module

```python
import traceback
try:
    [][0]
except IndexError as e:
    tb_lines = traceback.format_exception(type(e), e, e.__traceback__)
    print("".join(tb_lines))                    # the formatted traceback string
    print(traceback.format_exc())                # same, using current exception
```
The `traceback` module turns traceback objects into readable strings — used by logging frameworks and error trackers (Sentry, etc.) to record where failures occurred.

---

## 4. Chaining: `__cause__`, `__context__`, `__suppress_context__`

Python links exceptions automatically and explicitly:
- **Implicit chaining** (`__context__`): if an exception is raised *while handling* another, the new one's `__context__` points to the old — "During handling of the above exception, another occurred."
- **Explicit chaining** (`__cause__`): `raise X from e` sets `X.__cause__ = e` — "The above exception was the direct cause of the following exception."
- **Suppress**: `raise X from None` sets `__suppress_context__ = True`, hiding the implicit context.

```python
try:
    try:
        1 / 0
    except ZeroDivisionError as e:
        raise ValueError("wrapped") from e
except ValueError as e:
    print(e.__cause__)          # division by zero  (explicit)
    print(e.__context__)        # division by zero  (implicit, also set)
```

---

## 5. `try` bytecode — setup and cleanup blocks

The compiler implements `try`/`finally`/`with` using exception tables (Python 3.11+) or block setup ops (older). Conceptually the VM registers a handler so that if an exception occurs in the `try` region, control jumps to the handler; `finally`/`__exit__` code is arranged to run on *every* exit path.

```python
import dis
def f():
    try:
        risky()
    finally:
        cleanup()
dis.dis(f)     # 3.11+: see the exception table (a jump map) instead of SETUP_FINALLY
```
In 3.11+ CPython uses a compact **exception table** mapping bytecode ranges to handlers — "zero-cost exceptions": the `try` adds *no* runtime overhead on the happy path (the cost is paid only when an exception actually occurs). This is why liberal use of `try` for EAFP is cheap in modern Python.

---

## 6. `with` desugars to try/finally + the protocol

```python
with cm as x:
    body
```
is (roughly) equivalent to:
```python
mgr = cm
x = type(mgr).__enter__(mgr)
try:
    body
except Exception:
    if not type(mgr).__exit__(mgr, *sys.exc_info()):
        raise            # __exit__ returned falsy → re-raise
else:
    type(mgr).__exit__(mgr, None, None, None)
```
So:
- `__enter__` runs first; its return value binds to `as x`.
- `__exit__(exc_type, exc_val, exc_tb)` runs on **every** exit. If an exception occurred, it gets the details; returning **truthy suppresses** it, **falsy propagates** it.
- This is *why* `with` guarantees cleanup — `__exit__` is in the equivalent of a `finally`.

```python
class Trace:
    def __enter__(self): print("enter"); return self
    def __exit__(self, *exc):
        print("exit", exc[0])       # exc[0] is the exception type or None
        return False
with Trace():
    print("body")
# enter / body / exit None
```

---

## 7. `@contextmanager` uses generator suspension

`contextlib.contextmanager` wraps a generator: `__enter__` calls `next(gen)` to run up to `yield` (and returns the yielded value); `__exit__` calls `gen.send`/`gen.throw` to resume *after* `yield`. If the with-block raised, the exception is **thrown into** the generator at the `yield`, which is why a `try/finally` (or `except`) around the `yield` sees it.

```python
from contextlib import contextmanager
@contextmanager
def cm():
    print("setup")
    try:
        yield "resource"
    except ValueError:
        print("handled inside cm")     # the with-block's exception is thrown here
    finally:
        print("teardown")
with cm() as r:
    raise ValueError("x")
# setup / handled inside cm / teardown
```
This is generators-as-coroutines (Module 03's `gen.throw`) put to practical use.

---

## 8. Cost model and EAFP

- **try with no exception**: essentially free in 3.11+ (zero-cost exception tables).
- **raising/catching**: relatively expensive (build the exception object, unwind frames, walk handlers). So EAFP is great when the exception is *rare*; if failure is the *common* case in a hot loop, a cheap LBYL check can be faster.

```python
import timeit
# EAFP wins when the key usually exists; LBYL wins when it usually doesn't.
```

---

## Summary

- An exception bundles **type + value + traceback** (`sys.exc_info()`); it **unwinds the stack**, running `finally`/`__exit__` on the way, until caught.
- The **traceback object** is a chain of frames; the `traceback` module formats it.
- Chaining links exceptions via **`__cause__`** (`raise from`), **`__context__`** (implicit), and `__suppress_context__` (`from None`).
- Modern CPython (3.11+) uses an **exception table** → **zero-cost `try`** on the happy path, so EAFP is cheap.
- **`with`** desugars to `__enter__` + try/finally + `__exit__(exc_type, exc_val, exc_tb)`; truthy `__exit__` return **suppresses** the exception.
- **`@contextmanager`** drives a generator: setup before `yield`, teardown after; the block's exception is **thrown into** the `yield`.
- Raising/catching is costly relative to a no-op `try`; EAFP shines when failures are rare.

## Revision notes

1. `sys.exc_info()` / `e.__traceback__` = the current exception's parts.
2. Unwinding runs every `finally`/`__exit__` on the way up.
3. `raise X from e` → `__cause__`; implicit context → `__context__`.
4. 3.11+ = zero-cost try on the success path → EAFP is cheap.
5. `with` = `__enter__` + try/finally + `__exit__`; truthy return suppresses.
6. `@contextmanager`: before `yield` = enter, after = exit; exception thrown into `yield`.
