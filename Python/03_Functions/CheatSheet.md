# Cheat Sheet — Functions

---

## Definition & call
```python
def f(a, b=0, *args, key, **kwargs) -> int:
    """docstring"""
    return a + b
```
No `return` → returns `None`. `f.__name__`, `f.__doc__`, `f.__defaults__`, `f.__code__`.

## Parameter order (memorize)
```python
def f(pos_only, /, normal, *args, kw_only, **kwargs): ...
#      before /: positional-only
#      after *:  keyword-only
```
| Kind | Syntax | Notes |
|------|--------|-------|
| positional-or-keyword | `a` | default |
| default | `a=1` | evaluated ONCE at def time |
| var-positional | `*args` | → tuple |
| var-keyword | `**kwargs` | → dict |
| keyword-only | after `*` | must pass by name |
| positional-only | before `/` | can't pass by name |

Call-site unpack: `f(*tuple, **dict)`.

## Pass semantics
Pass-by-object-reference: **rebind param** → caller unaffected; **mutate mutable arg** → caller sees it.

## Lambda
```python
sorted(x, key=lambda v: v.attr)     # ✅ inline throwaway
# ❌ never: name = lambda ...  → use def
```

## Closures
```python
def outer(n):
    def inner(): return n     # captures n (free var, in a cell)
    return inner
f = outer(5); f()             # 5
f.__closure__[0].cell_contents  # 5
# rebind enclosing var:
def counter():
    c = 0
    def inc():
        nonlocal c; c += 1; return c
    return inc
```
**Late binding:** closures capture the *variable*, not its value → use `lambda x=x:` to snapshot.

## Decorators
```python
import functools
def deco(func):
    @functools.wraps(func)          # ALWAYS — preserves name/doc/signature
    def wrapper(*args, **kwargs):
        # before
        result = func(*args, **kwargs)
        # after
        return result
    return wrapper

@deco
def f(): ...          # ≡ f = deco(f)
```
Parametrized (3 layers): `factory(arg) -> decorator(func) -> wrapper`.
Stacked `@a @b f` = `a(b(f))` (bottom-up).
Stdlib: `@staticmethod @classmethod @property @functools.cache @lru_cache @wraps @dataclass`.

## Recursion
```python
def rec(n):
    if base: return ...       # base case REQUIRED
    return rec(smaller)        # move toward base
```
- Limit ~1000 (`sys.getrecursionlimit()`), no TCO → deep linear recursion → use a loop.
- Memoize exponential recursion: `@functools.cache`.

## Generators
```python
def gen():
    yield 1                    # pause/resume; lazy; one-shot
    yield from other_iterable  # delegate
g = gen(); next(g); list(g)
(x*x for x in data)            # generator expression (lazy)
[x*x for x in data]            # list comprehension (eager)
```
- Calling a gen runs no code until iterated.
- Exhausted after one pass — re-create to reuse.
- O(1)-ish memory → stream huge files/datasets.
- `g.send(v)`, `g.throw(e)`, `g.close()`.

## Iterators
Iterable → `__iter__`; iterator → `__next__` (+ `StopIteration`). Generators implement both automatically.

## Higher-order / functional
```python
map(fn, it)              # lazy; prefer [fn(x) for x in it]
filter(pred, it)         # lazy; prefer [x for x in it if pred(x)]
from functools import reduce, partial, lru_cache, cache
reduce(fn, it, init)     # fold
partial(fn, arg)         # pre-bind args
from operator import add, itemgetter, attrgetter
sorted(data, key=itemgetter("age"))
```

## Traps (one-liners)
- Mutable default `def f(x, box=[])` → shared → use `None`.
- Late-binding closure in a loop → `lambda x=x:`.
- Forgot `@wraps` → wrong `__name__`, broken introspection.
- Reusing an exhausted generator → empty.
- Deep recursion → `RecursionError` (no TCO).
- Naming a lambda → use `def`.

## 30-second interview answer — "what's a decorator?"
> "A decorator is a higher-order function that takes a function and returns a new function, letting you add behavior — logging, timing, caching, auth — without modifying the original. `@deco` is sugar for `f = deco(f)`, applied once at definition time. I always wrap the inner function with `functools.wraps` to preserve the original's name, docstring, and signature. A decorator that takes arguments needs three nested layers."
