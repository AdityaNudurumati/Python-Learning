# Theory — Functions

Functions are Python's unit of abstraction. This module goes from the basics to the three "power features" — closures, decorators, generators — that define professional Python. Keep Module 01's object model in mind: **a function is an object**, and that changes everything.

---

## 1. What is a function?

**Definition.** A function is a named, reusable block of code that takes inputs (arguments), performs work, and optionally returns an output. In Python it is also a **first-class object** — a value you can assign, pass, store, and return.

```python
def area(width: float, height: float) -> float:
    """Return the area of a rectangle."""
    return width * height
```

### Why it exists / problem it solves
Without functions you copy-paste logic, and a change means editing every copy. Functions give **DRY** (Don't Repeat Yourself), **abstraction** (name a concept, hide its details), and **testability** (test a unit in isolation). They are how large programs stay comprehensible.

### Anatomy
```
   def   area   (width, height)   ->  float :
   │      │           │               │
 keyword name    parameters      return annotation
                    """docstring"""
                    return width * height   ← body
```

### Execution flow of a call
```
   call area(3, 4)
        │
        ▼  a new FRAME is created (its own local namespace)
   bind width=3, height=4 in the frame
        │
        ▼  run the body on that frame
   return 12  ──▶ frame is discarded, 12 handed back to caller
```
Each call gets a fresh **stack frame** with its own locals (Module 09). `return` hands a value back; a function with no `return` returns `None`.

---

## 2. Parameters vs arguments

- **Parameter** — the name in the *definition* (`width`, `height`).
- **Argument** — the value passed in the *call* (`3`, `4`).

Python passes arguments by **object reference** ("pass by assignment"): the parameter becomes a new name bound to the *same object* the caller passed. Consequences (from Module 01):
- Rebinding the parameter inside the function does **not** affect the caller.
- **Mutating** a mutable argument (list, dict) **does** affect the caller — because it's the same object.

```python
def f(x, lst):
    x = 99          # rebinds local x only — caller's int unaffected
    lst.append(99)  # mutates the shared list — caller SEES this

a, b = 1, [1]
f(a, b)
print(a, b)          # 1 [1, 99]
```

---

## 3. Argument kinds — the full taxonomy

Python's parameter system is rich. Master this order (it's the definition order and an interview staple):

```
def f(pos_only, /, normal, *args, kw_only, **kwargs):
        │        │    │       │      │        │
   positional-  │  positional *args  keyword- **kwargs
   only barrier │  or keyword collect only    collect
                │                    (after *)
             separator
```

### Positional and keyword arguments
```python
def greet(name, greeting):
    return f"{greeting}, {name}"

greet("Ada", "Hello")               # positional
greet(greeting="Hi", name="Ada")     # keyword (order-free, self-documenting)
```

### Default arguments
```python
def connect(host, port=5432, timeout=30):
    ...
connect("db")                    # uses defaults
connect("db", timeout=5)          # override one by keyword
```
**Defaults are evaluated once, at definition time** — the source of the mutable-default trap (§ CommonMistakes). Never use a mutable default; use `None` sentinel.

### `*args` — collect extra positional arguments into a tuple
```python
def total(*nums):
    return sum(nums)
total(1, 2, 3)          # nums == (1, 2, 3)
```

### `**kwargs` — collect extra keyword arguments into a dict
```python
def config(**options):
    return options
config(debug=True, level=3)   # {'debug': True, 'level': 3}
```

### Keyword-only parameters (after `*`)
```python
def slice_(seq, *, start=0, stop=None):   # start/stop MUST be passed by keyword
    ...
slice_(data, start=2)          # ✅
slice_(data, 2)                 # ❌ TypeError
```
Use to force clarity at call sites — no mysterious positional booleans.

### Positional-only parameters (before `/`, Python 3.8+)
```python
def pow_(base, exp, /):        # base/exp cannot be passed by keyword
    return base ** exp
pow_(2, 10)                    # ✅
pow_(base=2, exp=10)            # ❌ TypeError
```
Used by C-implemented builtins and when parameter names are implementation details you don't want to lock in.

### Unpacking at the call site (`*` and `**`)
```python
args = (3, 4)
kwargs = {"timeout": 5}
connect("db", *args, **kwargs)    # spreads tuple/dict into arguments
```

---

## 4. Functions are first-class objects

**Definition.** Functions are objects: you can assign them to names, store them in data structures, pass them as arguments, and return them from other functions.

```python
def shout(s): return s.upper()
f = shout                     # bind another name
funcs = [shout, str.lower]     # store in a list
print(f("hi"), funcs[0]("hi")) # HI HI

def apply(fn, value):          # pass a function as an argument
    return fn(value)
apply(shout, "hi")             # HI
```

**Why this matters:** first-class functions are the foundation of **higher-order functions**, **callbacks**, **decorators**, and **functional programming**. Every `sorted(data, key=...)`, every `@app.get("/")`, every PyTorch `register_hook(fn)` relies on it. Functions have attributes too: `f.__name__`, `f.__doc__`, `f.__defaults__`, `f.__code__`.

---

## 5. Lambda — anonymous functions

**Definition.** A `lambda` is a small, unnamed function limited to a single expression.

```python
square = lambda x: x * x        # equivalent-ish to def square(x): return x*x
sorted(words, key=lambda w: len(w))     # common, idiomatic use
```

- Body is **one expression** (no statements, no `return`, no annotations).
- Best used **inline** as a throwaway argument (`key=`, `map`, `filter`).
- **Don't** assign a lambda to a name — use `def` for anything named (PEP 8; better tracebacks, docstrings). `square = lambda x: x*x` is an anti-pattern; write `def square(x): return x*x`.

---

## 6. Closures

**Definition.** A **closure** is a function that "remembers" variables from the enclosing scope in which it was defined, even after that enclosing scope has finished executing. The remembered variables are called **free variables**, stored in **cells**.

```python
def make_multiplier(factor):        # enclosing scope
    def multiply(x):                # inner function
        return x * factor           # 'factor' is a FREE variable, captured
    return multiply                 # return the inner function

double = make_multiplier(2)
triple = make_multiplier(3)
print(double(5), triple(5))         # 10 15
```

```
   make_multiplier(2) returns ──▶ multiply  ─────┐
                                    captures       │  factor=2 lives in a CELL
   even though make_multiplier has returned,       │  that `double` keeps alive
   `double` still sees factor=2 ───────────────────┘
```

### Why it exists / problem it solves
Closures let a function carry private, persistent state without a class or a global — perfect for configuration, callbacks, and building functions on the fly (function factories). They're the mechanism *underneath* decorators.

### Inspecting the closure
```python
print(double.__closure__)                       # a tuple of cells
print(double.__closure__[0].cell_contents)      # 2
print(double.__code__.co_freevars)              # ('factor',)
```

### Modifying enclosed state — `nonlocal`
```python
def counter():
    count = 0
    def increment():
        nonlocal count       # rebind the enclosing 'count', not create a local
        count += 1
        return count
    return increment
c = counter()
print(c(), c(), c())          # 1 2 3
```
Without `nonlocal`, `count += 1` would raise `UnboundLocalError` (assignment makes it local). See the **late-binding closure** trap in CommonMistakes.

---

## 7. Decorators

**Definition.** A decorator is a **higher-order function that takes a function and returns a new function**, usually to add behavior (logging, timing, caching, auth) *without modifying the original*. The `@decorator` syntax is sugar.

```python
import functools

def timed(func):
    @functools.wraps(func)                 # preserve name/docstring/signature
    def wrapper(*args, **kwargs):
        import time
        start = time.perf_counter()
        result = func(*args, **kwargs)      # call the original
        print(f"{func.__name__} took {time.perf_counter()-start:.4f}s")
        return result
    return wrapper

@timed                                      # sugar for: slow = timed(slow)
def slow(n):
    return sum(range(n))
```

```
   @timed
   def slow(): ...      ≡     slow = timed(slow)

   slow  ──▶ wrapper ──(calls)──▶ original slow
             (adds timing around the call)
```

### Why it exists / problem it solves
Cross-cutting concerns (logging, timing, caching, retry, auth, validation) apply to *many* functions. Copy-pasting them is error-prone. A decorator factors the concern out once and applies it declaratively with `@`. This is the **Decorator pattern** as a language feature.

### `functools.wraps` — always use it
Without it, the wrapped function's `__name__` becomes `"wrapper"` and its docstring is lost, breaking introspection, debugging, and other decorators. `@functools.wraps(func)` copies the metadata over.

### Parametrized decorators (a decorator factory)
A decorator that takes arguments needs **three** levels:
```python
def repeat(times):                          # takes the parameter
    def decorator(func):                    # takes the function
        @functools.wraps(func)
        def wrapper(*args, **kwargs):       # the actual wrapper
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(times=3)
def hello():
    print("hi")
```

### Stacking decorators
```python
@timed
@logged
def f(): ...
# applies bottom-up: f = timed(logged(f))
```

### Built-in / stdlib decorators you'll use constantly
`@staticmethod`, `@classmethod`, `@property` (Module 05); `@functools.lru_cache`/`@cache` (memoization); `@functools.wraps`; `@dataclass` (Module 08); framework decorators (`@app.get`, `@pytest.fixture`).

---

## 8. Recursion

**Definition.** A function that calls itself, solving a problem by reducing it to smaller instances until a **base case** stops the recursion.

```python
def factorial(n):
    if n <= 1:              # base case — MUST exist and be reachable
        return 1
    return n * factorial(n - 1)   # recursive case — moves toward the base
```

```
   factorial(3)
     3 * factorial(2)
           2 * factorial(1)
                 1              ← base case
           = 2
     = 6
```

### Key facts
- **Every recursion needs a base case** and each call must move toward it, or you get infinite recursion → `RecursionError`.
- Python's default recursion limit is ~1000 (`sys.getrecursionlimit()`); deep recursion overflows the call stack. **CPython does not do tail-call optimization** — deep linear recursion should be rewritten as iteration.
- Recursion is natural for tree/graph structures, divide-and-conquer, and backtracking (Module 13). For simple linear repetition, prefer a loop.

### Time/space
Each call adds a **frame** to the call stack → space O(depth). Naive recursion can be exponential (naive Fibonacci is O(2ⁿ)) — memoize with `@lru_cache` to make it O(n).

```python
from functools import lru_cache
@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n-1) + fib(n-2)   # now O(n), memoized
```

---

## 9. Generators and `yield`

**Definition.** A **generator** is a function that uses `yield` to produce a sequence of values **lazily** — one at a time, on demand, pausing and resuming its state between values. Calling it returns a **generator object** (an iterator); it runs no code until you iterate.

```python
def countdown(n):
    while n > 0:
        yield n          # produce a value and PAUSE here
        n -= 1           # resumes here on the next next()

for x in countdown(3):
    print(x)             # 3 2 1
```

### Execution flow (the pause/resume state machine)
```
   gen = countdown(3)      # nothing runs yet
   next(gen) ──▶ runs to first yield, returns 3, PAUSES (state saved)
   next(gen) ──▶ resumes after yield, loops, yields 2, PAUSES
   next(gen) ──▶ yields 1, PAUSES
   next(gen) ──▶ loop ends → raises StopIteration
```

### Why it exists / problem it solves
Generators give **memory efficiency** and **laziness**. A list of a billion items needs gigabytes; a generator holds one item at a time. This is *essential* for data pipelines and ML — streaming a huge dataset/file/log without loading it all into RAM. They also allow **infinite sequences** (`while True: yield ...`) and clean pipelines.

```python
def read_large_file(path):
    with open(path) as f:
        for line in f:            # files are already lazy iterators
            yield line.strip()    # process a billion lines in O(1) memory
```

### Generator expressions (lazy comprehensions)
```python
squares = (x*x for x in range(10))      # parentheses → lazy generator
sum(x*x for x in range(1_000_000))       # no intermediate list built
```
Use `()` for lazy (streaming), `[]` for an eager list. In a function call you can drop the extra parens: `sum(x*x for x in data)`.

### `yield from` — delegate to a sub-generator
```python
def chain(*iterables):
    for it in iterables:
        yield from it            # yields each item of it, cleanly
```

### Generators are one-shot iterators
Once exhausted, a generator is done — iterate again and you get nothing. Re-create it if you need another pass. (This is the iterator semantics from Module 02.)

---

## 10. Iterators (the protocol behind it all)

An **iterable** has `__iter__`; an **iterator** has `__next__` (and returns itself from `__iter__`). Generators implement this protocol automatically. You can also build a class-based iterator:

```python
class Countdown:
    def __init__(self, n): self.n = n
    def __iter__(self): return self
    def __next__(self):
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1
```
Generators are almost always the simpler way to do this — prefer `yield` over hand-written `__next__`.

---

## 11. Higher-order functions & functional programming

**Higher-order function (HOF):** a function that takes and/or returns functions. Core HOFs:

```python
# map — apply a function to each item (lazy iterator)
list(map(str.upper, ["a", "b"]))          # ['A', 'B']
# filter — keep items where predicate is truthy (lazy)
list(filter(lambda x: x > 0, [-1, 2, -3, 4]))   # [2, 4]
# reduce — fold a sequence into one value
from functools import reduce
reduce(lambda acc, x: acc + x, [1, 2, 3, 4], 0)  # 10
# sorted with a key function
sorted(words, key=len, reverse=True)
```

### Pythonic stance
Comprehensions are usually preferred over `map`/`filter` + `lambda` for readability:
```python
[x.upper() for x in items]                # ✅ vs map(str.upper, items)
[x for x in items if x > 0]                # ✅ vs filter(...)
```
Use `map`/`filter` when passing an existing named function; use `reduce` sparingly (an explicit loop or `sum`/`math.prod` is often clearer). `functools` (`partial`, `reduce`, `lru_cache`) and `operator` (`add`, `itemgetter`, `attrgetter`) are the functional toolbox.

```python
from functools import partial
from operator import itemgetter
add5 = partial(lambda a, b: a + b, 5)      # pre-bind an argument
sorted(records, key=itemgetter("age"))      # sort dicts by a key
```

---

## Summary

- A function is a **first-class object**; that enables HOFs, callbacks, and decorators.
- Argument kinds: **positional, keyword, default, `*args`, `**kwargs`, keyword-only (after `*`), positional-only (before `/`)**. Defaults evaluate **once** at def time.
- Python passes **object references**: rebinding a param is local; mutating a mutable arg is visible to the caller.
- **Closures** capture free variables in cells; `nonlocal` rebinds enclosing state.
- **Decorators** are HOFs that wrap functions to add behavior; always use `functools.wraps`; parametrized decorators need three levels.
- **Recursion** needs a base case; CPython has no TCO and a ~1000 limit; memoize to tame exponential recursion.
- **Generators** (`yield`) are lazy, memory-efficient, one-shot iterators — essential for streaming large data.
- Prefer comprehensions over `map`/`filter`+`lambda`; use `functools`/`operator` for functional glue.

## Revision notes

1. Parameter order: `pos_only, /, normal, *args, kw_only, **kwargs`.
2. Mutable default = evaluated once = shared bug → use `None`.
3. Pass-by-object-reference: mutate → caller sees; rebind → caller doesn't.
4. Closure captures variables (cells), not values-at-definition (late binding!).
5. Decorator = `f = deco(f)`; always `@functools.wraps`; parametrized = 3 layers.
6. No tail-call optimization; deep recursion → iteration or raise the limit carefully.
7. Generators pause at `yield`, are lazy and one-shot; use for big/streaming data.
8. Comprehensions ≥ `map`/`filter`+`lambda` for readability.
