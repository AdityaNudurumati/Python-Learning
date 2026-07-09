# Coding Exercises — Functions

**goal → task → success check.** Predict output first.

---

## Beginner

### B1 — Basic functions
Write `add`, `is_even`, `celsius_to_f` with type hints and docstrings.
✅ Each has a docstring; `help(add)` shows it.

### B2 — Default arguments
Write `greet(name, greeting="Hello")`. Call with and without the default.
✅ Both work; default used when omitted.

### B3 — *args sum
Write `total(*nums)` returning the sum, and `average(*nums)` handling the empty case.
✅ `average()` returns 0 or raises clearly, not ZeroDivisionError silently.

### B4 — **kwargs formatter
Write `make_url(base, **params)` that builds `base?k1=v1&k2=v2`.
✅ `make_url("/api", q="cat", page=2)` → `/api?q=cat&page=2`.

### B5 — Function as argument
Write `apply(fn, x)` and `apply_twice(fn, x)`. Test with `lambda`s.
✅ `apply_twice(lambda n: n+1, 5)` → 7.

### B6 — Sort with key
Sort a list of names by length, then alphabetically, using `key=`.
✅ Both orderings correct.

### B7 — Simple lambda uses
Use `lambda` with `sorted`, `map`, `filter` on a number list.
✅ Correct outputs; no named lambdas.

### B8 — Recursion basics
Write recursive `factorial` and `sum_list`. Add base cases.
✅ Correct for n=0 and larger.

### B9 — Simple generator
Write `count_up_to(n)` generator. Iterate it with a for loop.
✅ Yields 1..n lazily.

### B10 — Keyword-only params
Write `resize(image, *, width, height)` forcing keyword args.
✅ Positional call raises TypeError.

---

## Intermediate

### I1 — Fix the mutable default bug
Given the buggy `def collect(x, into=[])`, demonstrate the bug and fix it.
✅ Shows shared-state bug then per-call correctness.

### I2 — Fix late-binding closures
Given `[lambda: i for i in range(5)]`, show it returns all 4s, then fix to `[0..4]`.
✅ Both behaviors demonstrated.

### I3 — Timing decorator
Write `@timed` using `@functools.wraps` and `time.perf_counter`.
✅ Prints elapsed; `fn.__name__` preserved.

### I4 — Logging decorator
Write `@log_calls` that prints function name + args + result.
✅ Works with positional and keyword args.

### I5 — Memoize decorator
Write `@memoize` from scratch (dict cache). Test on recursive Fibonacci; compare speed to un-memoized.
✅ Dramatic speedup; correct values.

### I6 — Retry decorator (parametrized)
Write `@retry(times=3, delay=0.1)` that retries on exception and re-raises after exhaustion.
✅ Succeeds if any attempt works; raises otherwise.

### I7 — Generator pipeline
Build a lazy pipeline: read numbers → filter evens → square → sum, using generator expressions.
✅ No intermediate lists; correct total.

### I8 — Compose functions
Write `compose(*funcs)` returning a function that applies them right-to-left.
✅ `compose(str.upper, str.strip)("  hi ")` → "HI".

### I9 — Counter closure
Write `make_counter()` returning increment/decrement/get functions sharing state via `nonlocal`.
✅ State is shared within one counter, isolated across counters.

### I10 — partial & operator
Use `functools.partial` and `operator.itemgetter` to sort dicts and pre-bind arguments.
✅ Clean, no lambdas needed.

---

## Advanced

### A1 — General-purpose parametrized decorator
Write `@validate(*types)` that checks positional arg types and raises `TypeError` with a clear message.
✅ Correct types pass; wrong types raise with details.

### A2 — Class-based iterator vs generator
Implement a Fibonacci iterator both as a class (`__iter__`/`__next__`) and as a generator. Compare.
✅ Both produce identical sequences; generator is shorter.

### A3 — Coroutine with send()
Write a generator-based running-average coroutine using `send()`.
✅ `avg.send(x)` returns the running mean.

### A4 — Trampoline (avoid deep recursion)
Implement a trampoline to run deep "recursive" logic iteratively without RecursionError.
✅ Handles depth 1,000,000.

### A5 — Decorator that registers functions
Write a `@register("name")` decorator that adds functions to a global registry dict (like a plugin/command system).
✅ Registry populated at import time; dispatch works.

---

## Real-world

### R1 — CSV streaming processor
Write a generator that reads a large CSV lazily, yields parsed rows as dicts, and a pipeline that filters/aggregates without loading the file.
✅ O(1) memory; correct aggregation.

### R2 — Rate-limiter decorator
Write `@rate_limit(calls, period)` that limits how often a function may run (closure-tracked timestamps).
✅ Blocks/raises when exceeded; allows after the window.

### R3 — Caching layer with TTL
Write `@cached(ttl_seconds)` that memoizes results but expires them after a time-to-live.
✅ Returns cached within TTL, recomputes after.

---

## LeetCode / FAANG-style (functions & recursion flavor)

State complexity for each.

1. **Fibonacci** — recursive, memoized, and iterative; compare. *Universal.*
2. **Power(x, n)** — fast exponentiation (divide & conquer recursion). *Meta/Amazon.*
3. **Generate parentheses** — backtracking recursion. *Google.*
4. **Flatten nested list** — recursion or generator with `yield from`. *Facebook/Meta.*
5. **Merge k sorted lists** — using `heapq` + generators. *Amazon.*
6. **Permutations** — recursive backtracking. *Microsoft.*
7. **Climbing stairs** — recursion → DP/memoization. *Amazon.*
8. **Decorator: LRU cache** — implement `lru_cache` yourself. *System-design-flavored.*
9. **Infinite prime generator** — lazy sieve with a generator. *Google.*
10. **Curry a function** — implement currying for an n-arg function. *Functional.*

---

## Self-grading

- **Decorators:** verify `fn.__name__`/`__doc__` are preserved; test with args and kwargs and on a method.
- **Generators:** confirm laziness (add a print before `yield`, see it fire only on iteration); test exhaustion behavior.
- **Recursion:** test base case, small, and near-limit inputs; memoized version must match un-memoized.
- **Closures:** verify state isolation across factory calls and sharing within one.

**Mastery bar for Module 03:** write `@timed`, `@retry(times, delay)`, and `@memoize` from scratch with `@wraps`, and build a lazy generator pipeline over a large file — all without references.
