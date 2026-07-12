# Interview Questions — Functions

🟢 easy · 🟡 medium · 🔴 hard. Closures, decorators, and generators are among the *most tested* Python topics at senior level.

---

## Conceptual

**🟢 Q1. What does "functions are first-class objects" mean?**
> Functions are objects you can assign to variables, store in data structures, pass as arguments, and return from other functions. This enables higher-order functions, callbacks, and decorators.

**🟢 Q2. Difference between a parameter and an argument?**
> A parameter is the name in the function *definition*; an argument is the value passed in the *call*.

**🟡 Q3. How does Python pass arguments — by value or by reference?**
> Neither exactly — **pass by object reference** ("pass by assignment"). The parameter becomes a new name bound to the same object. Rebinding the parameter doesn't affect the caller; mutating a mutable object does, because it's the same object.

**🟡 Q4. Explain `*args` and `**kwargs`.**
> `*args` collects extra positional arguments into a tuple; `**kwargs` collects extra keyword arguments into a dict. They let a function accept a variable number of arguments and are also used to forward arguments (`func(*args, **kwargs)`).

**🟡 Q5. What are keyword-only and positional-only parameters?**
> Parameters after a `*` in the signature are **keyword-only** (must be passed by name). Parameters before a `/` are **positional-only** (cannot be passed by name). Keyword-only makes call sites self-documenting; positional-only hides parameter names as implementation details.

**🟡 Q6. What is a closure?**
> A function that captures and remembers variables (free variables) from its enclosing scope, even after that scope has returned. The variables live in cells (`__closure__`). Closures give functions private, persistent state without a class.

**🔴 Q7. Explain the late-binding closure gotcha.**
> Closures capture the *variable*, not its value at creation time. In `[lambda: i for i in range(3)]`, all three lambdas share the same `i` cell, so after the loop they all return `2`. Fix by binding the current value as a default argument: `lambda i=i: i`.

**🟡 Q8. What is a decorator?**
> A higher-order function that takes a function and returns a new function to add behavior without modifying the original. `@deco` is sugar for `f = deco(f)`, applied at definition time. Use `functools.wraps` to preserve the original's metadata.

**🔴 Q9. How do you write a decorator that takes arguments?**
> Three nested layers: an outer factory that takes the arguments and returns a decorator, which takes the function and returns the wrapper. `factory(args) -> decorator(func) -> wrapper`.

**🟢 Q10. Why use `functools.wraps`?**
> It copies the wrapped function's `__name__`, `__doc__`, `__qualname__`, `__module__`, etc. onto the wrapper, so introspection, tracebacks, `help()`, and other decorators keep working. Without it, the function appears as `wrapper`.

**🟡 Q11. What is a generator and why use one?**
> A function using `yield` that produces values lazily, one at a time, pausing/resuming its state. Benefits: O(1)-ish memory (great for streaming huge data), the ability to represent infinite sequences, and composable pipelines. Calling it returns a generator object (an iterator) and runs no code until iterated.

**🟡 Q12. Difference between a list comprehension and a generator expression?**
> `[...]` is eager — builds the whole list in memory. `(...)` is lazy — yields items on demand, holding almost no memory. Use a genexpr when you iterate once or over huge data; a list when you need random access, `len`, or multiple passes.

**🟡 Q13. Difference between an iterable and an iterator?**
> An iterable has `__iter__` and can produce iterators (re-iterable): list, str, dict. An iterator has `__next__`, yields items until `StopIteration`, and is exhausted after one pass: generators, `zip`, `enumerate`, files.

**🟡 Q14. When should you use recursion vs iteration in Python?**
> Recursion for naturally recursive structures (trees, divide-and-conquer, backtracking). Iteration for linear repetition and deep data — CPython has no tail-call optimization and a ~1000-frame recursion limit. Memoize exponential recursion with `functools.cache`.

**🟢 Q15. `map`/`filter` vs comprehensions?**
> Comprehensions are usually more readable and are the Pythonic default. `map`/`filter` are fine when passing an existing named function. Both `map`/`filter` are lazy iterators.

**🔴 Q16. What does `yield from` do?**
> Delegates iteration to a sub-iterable/sub-generator, yielding all its values (and transparently forwarding `send`/`throw` and capturing its return value). It flattens nested generators cleanly and is the basis for generator-based coroutine composition.

---

## Coding / write-it

**🟡 Q17. Write a decorator that memoizes a function.**
```python
import functools
def memoize(func):
    cache = {}
    @functools.wraps(func)
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]
    return wrapper
```
> (In practice, use `functools.lru_cache`/`cache`.)

**🟡 Q18. Write a decorator that retries on exception.**
```python
import functools, time
def retry(times=3, delay=0.1):
    def deco(func):
        @functools.wraps(func)
        def wrapper(*a, **k):
            for attempt in range(times):
                try:
                    return func(*a, **k)
                except Exception:
                    if attempt == times - 1:
                        raise
                    time.sleep(delay)
        return wrapper
    return deco
```

**🟡 Q19. Write a generator for the Fibonacci sequence (infinite).**
```python
def fib():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b
# import itertools; list(itertools.islice(fib(), 10))
```

**🟡 Q20. Fix this closure so it returns [0, 1, 2].**
```python
fns = [lambda: i for i in range(3)]        # returns [2,2,2]
# fix:
fns = [lambda i=i: i for i in range(3)]     # returns [0,1,2]
```

**🔴 Q21. Write a `@timed` decorator that also works on methods and preserves the return value.**
> (See 03_Examples.md #10 — `*args, **kwargs` naturally handles `self`; `@wraps` preserves metadata.)

**🟡 Q22. Write a generator that yields lines of a file lazily and why it matters.**
```python
def lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")
```
> Processes arbitrarily large files in O(1) memory — never loads the whole file.

---

## Rapid-fire

| Q | A |
|---|---|
| Function with no return returns? | `None` |
| Defaults evaluated when? | once, at def time |
| `*args` type / `**kwargs` type? | tuple / dict |
| After `*` params are? | keyword-only |
| Before `/` params are? | positional-only |
| Closure vars stored in? | cells (`__closure__`) |
| `@deco` equals? | `f = deco(f)` |
| Preserve decorated metadata? | `functools.wraps` |
| Parametrized decorator layers? | 3 |
| Generator keyword? | `yield` |
| Generator memory vs list? | O(1) vs O(n) |
| Recursion limit / TCO? | ~1000 / none |
| Memoize builtin? | `functools.lru_cache`/`cache` |

---

## Practice protocol
Drill Q6, Q7, Q8, Q9, Q11, Q17, Q18 until instant — closures (with late binding), decorators (incl. parametrized), and generators are the core function-topic interview questions. Be able to *write* a memoize and a retry decorator from scratch, with `@wraps`.
