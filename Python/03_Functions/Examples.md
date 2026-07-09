# Examples — Functions

Type each; predict output first. Outputs shown as comments.

---

## 1. Definitions, return, docstrings

```python
def add(a: int, b: int) -> int:
    """Return the sum of a and b."""
    return a + b

print(add(2, 3))        # 5
print(add.__doc__)      # Return the sum of a and b.
print(add.__name__)     # add

def no_return():
    pass
print(no_return())      # None  — no return → None
```

## 2. All argument kinds

```python
def demo(pos_only, /, normal, *args, kw_only, **kwargs):
    print(pos_only, normal, args, kw_only, kwargs)

demo(1, 2, 3, 4, kw_only=5, extra=6)
# 1 2 (3, 4) 5 {'extra': 6}

# defaults
def connect(host, port=5432, timeout=30):
    return f"{host}:{port} (t={timeout})"
print(connect("db"))                 # db:5432 (t=30)
print(connect("db", timeout=5))       # db:5432 (t=5)

# *args / **kwargs
def total(*nums, **opts):
    t = sum(nums)
    return t * opts.get("scale", 1)
print(total(1, 2, 3))                 # 6
print(total(1, 2, 3, scale=10))       # 60
```

## 3. Unpacking at the call site

```python
def point(x, y, z):
    return (x, y, z)

coords = (1, 2, 3)
print(point(*coords))          # (1, 2, 3) — tuple unpacked to positionals

kw = {"x": 1, "y": 2, "z": 3}
print(point(**kw))             # (1, 2, 3) — dict unpacked to keywords
```

## 4. Pass-by-object-reference

```python
def modify(x, lst):
    x += 100            # rebinds local x
    lst.append(100)     # mutates shared list

n, data = 1, [1]
modify(n, data)
print(n, data)          # 1 [1, 100]   ← int unchanged, list changed
```

## 5. Functions as first-class objects

```python
def shout(s): return s.upper()
def whisper(s): return s.lower()

dispatch = {"loud": shout, "soft": whisper}
print(dispatch["loud"]("hello"))    # HELLO

def apply_twice(fn, x):
    return fn(fn(x))
print(apply_twice(lambda s: s + "!", "hi"))   # hi!!
```

## 6. Lambda — good and bad uses

```python
# ✅ inline, throwaway
words = ["banana", "kiwi", "apple"]
print(sorted(words, key=lambda w: len(w)))    # ['kiwi', 'apple', 'banana']
print(sorted(words, key=len))                  # same, even cleaner

# ❌ don't name a lambda — use def
# square = lambda x: x*x        # anti-pattern
def square(x): return x * x      # ✅
```

## 7. Closures

```python
def make_multiplier(factor):
    def multiply(x):
        return x * factor        # captures 'factor'
    return multiply

double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5), triple(5))      # 10 15

# inspect the closure
print(double.__closure__[0].cell_contents)   # 2
print(double.__code__.co_freevars)           # ('factor',)
```

## 8. Closure with nonlocal (stateful counter)

```python
def make_counter(start=0):
    count = start
    def increment(step=1):
        nonlocal count
        count += step
        return count
    return increment

c = make_counter()
print(c(), c(), c())    # 1 2 3
print(c(10))            # 13
```

## 9. The late-binding closure trap (know this!)

```python
# ❌ all closures share the SAME i, evaluated at CALL time (=2)
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])          # [2, 2, 2]  — surprise!

# ✅ capture the current value via a default argument
funcs = [lambda i=i: i for i in range(3)]
print([f() for f in funcs])          # [0, 1, 2]
```
Closures capture the *variable*, not its value at creation. See CommonMistakes.

## 10. A timing decorator (with @wraps)

```python
import functools, time

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.6f}s")
        return result
    return wrapper

@timed
def compute(n):
    """Sum of squares."""
    return sum(i*i for i in range(n))

compute(100_000)
print(compute.__name__)   # compute  (thanks to @wraps — else 'wrapper')
print(compute.__doc__)    # Sum of squares.
```

## 11. Parametrized decorator (three levels)

```python
import functools

def repeat(times):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def ping():
    print("ping")

ping()   # ping ping ping
```

## 12. Stacked decorators

```python
import functools

def bold(func):
    @functools.wraps(func)
    def w(*a, **k): return f"<b>{func(*a, **k)}</b>"
    return w

def italic(func):
    @functools.wraps(func)
    def w(*a, **k): return f"<i>{func(*a, **k)}</i>"
    return w

@bold
@italic                     # applied bottom-up: bold(italic(greet))
def greet(name): return f"Hi {name}"

print(greet("Ada"))         # <b><i>Hi Ada</i></b>
```

## 13. Memoization with lru_cache

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)

print(fib(50))              # 12586269025 — instant (memoized, O(n))
print(fib.cache_info())     # CacheInfo(hits=..., misses=..., ...)
```

## 14. Recursion + iteration comparison

```python
import sys
print(sys.getrecursionlimit())   # ~1000

def fact_rec(n):
    return 1 if n <= 1 else n * fact_rec(n-1)

def fact_iter(n):
    result = 1
    for i in range(2, n+1):
        result *= i
    return result

print(fact_rec(5), fact_iter(5))   # 120 120
# fact_rec(2000) would RecursionError; fact_iter(2000) is fine
```

## 15. Generators

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

gen = countdown(3)
print(next(gen))     # 3
print(next(gen))     # 2
print(list(gen))     # [1]  (continues from where it paused)

# infinite generator (safe because lazy)
def naturals():
    n = 1
    while True:
        yield n
        n += 1

import itertools
print(list(itertools.islice(naturals(), 5)))   # [1, 2, 3, 4, 5]
```

## 16. Generator for streaming (memory-efficient)

```python
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")

# Process a huge file in O(1) memory:
# for line in read_lines("huge.log"):
#     if "ERROR" in line:
#         handle(line)

# Generator pipeline (each stage lazy)
def numbers(): 
    yield from range(1, 11)
evens = (n for n in numbers() if n % 2 == 0)
squared = (n*n for n in evens)
print(list(squared))       # [4, 16, 36, 64, 100]
```

## 17. Generator expressions vs list comprehensions

```python
import sys
lst = [x*x for x in range(1000)]     # eager list — holds all 1000
gen = (x*x for x in range(1000))     # lazy generator — holds ~nothing
print(sys.getsizeof(lst))            # ~8-9 KB
print(sys.getsizeof(gen))            # ~200 bytes
print(sum(x*x for x in range(1000))) # no intermediate list at all
```

## 18. Higher-order functions

```python
from functools import reduce, partial
from operator import add, itemgetter

nums = [1, 2, 3, 4, 5]
print(list(map(lambda x: x*2, nums)))       # [2,4,6,8,10]
print(list(filter(lambda x: x % 2, nums)))  # [1,3,5]
print(reduce(add, nums))                     # 15

people = [{"name": "A", "age": 30}, {"name": "B", "age": 25}]
print(sorted(people, key=itemgetter("age")))  # B(25) then A(30)

inc = partial(add, 1)         # pre-bind first arg
print(inc(10))                # 11
```

---

## Predict-then-run challenge

```python
def f(a, b=[]):
    b.append(a); return b
print(f(1)); print(f(2))          # [1] then [1, 2]  (mutable default!)

g = (x for x in range(3))
print(list(g)); print(list(g))    # [0,1,2] then []  (exhausted)

print([f() for f in [lambda: i for i in range(3)]])   # [2,2,2] (late binding)

@ (lambda fn: lambda: fn().upper())
def word(): return "hi"
print(word())                     # HI  (decorators are just HOFs)
```
