# Common Mistakes — Functions

What it looks like, why, and the fix.

---

## 1. Mutable default argument

```python
def append_to(item, target=[]):   # ❌ list created once at def time
    target.append(item)
    return target
append_to(1)   # [1]
append_to(2)   # [1, 2]  ← shared across calls!
```
**Why:** `__defaults__` is built once when `def` executes; the same object is reused.
**Fix:** `target=None`; `if target is None: target = []`.

---

## 2. Late-binding closures in a loop

```python
callbacks = []
for i in range(3):
    callbacks.append(lambda: i)
print([cb() for cb in callbacks])   # [2, 2, 2]  ← not [0, 1, 2]!
```
**Why:** all lambdas close over the *same* variable `i` (one cell). After the loop, `i == 2`, so all return 2.
**Fix:** capture the current value via a default argument (evaluated at def time):
```python
callbacks.append(lambda i=i: i)     # → [0, 1, 2]
```
(Or use a factory function / `functools.partial`.)

---

## 3. Forgetting `functools.wraps`

```python
def deco(f):
    def wrapper(*a, **k): return f(*a, **k)   # ❌ no @wraps
    return wrapper

@deco
def compute(): "important docs"
print(compute.__name__)   # 'wrapper'  ← wrong
print(compute.__doc__)    # None        ← lost
```
**Fix:** `@functools.wraps(f)` on `wrapper`. Breaks debuggers, docs, and stacked decorators otherwise.

---

## 4. Calling a decorator wrong (with/without parens)

```python
@repeat            # ❌ if repeat is a decorator FACTORY, this passes the function
def f(): ...       #    as its 'times' argument → crash later

@repeat(times=3)   # ✅ factory must be CALLED
def f(): ...
```
**Why:** a parametrized decorator is `factory() -> decorator`. Using it bare passes your function where the parameter belongs.
**Fix:** know whether the decorator takes arguments; call it if so.

---

## 5. Reusing an exhausted generator

```python
squares = (x*x for x in range(5))
print(sum(squares))    # 30
print(sum(squares))    # 0  ← already consumed!
```
**Fix:** re-create the generator, or use a list if you need multiple passes.

---

## 6. Expecting a generator to run eagerly

```python
def process():
    print("working...")     # ❌ never prints until iterated
    yield 1

gen = process()             # nothing happens — no "working..."
next(gen)                   # NOW "working..." prints
```
**Fix:** understand generators are lazy; iterate to run them. Don't rely on side effects happening at call time.

---

## 7. RecursionError from missing/unreachable base case

```python
def countdown(n):
    print(n)
    countdown(n - 1)        # ❌ no base case → RecursionError
```
**Fix:** `if n == 0: return` before recursing. Ensure each call moves toward the base.

---

## 8. Deep recursion hitting the limit

```python
def sum_to(n):
    return 0 if n == 0 else n + sum_to(n - 1)
sum_to(100_000)   # RecursionError (limit ~1000, no TCO)
```
**Fix:** rewrite iteratively, or (carefully, rarely) raise `sys.setrecursionlimit`. Prefer iteration for linear depth.

---

## 9. Mutating an argument the caller didn't expect to change

```python
def add_default(config):
    config["debug"] = False    # ❌ mutates the caller's dict!
    return config
```
**Why:** the parameter is the same object as the caller's.
**Fix:** copy if you must not mutate: `config = {**config, "debug": False}` or `config = config.copy()`.

---

## 10. `*args`/`**kwargs` swallowing typos

```python
def train(model, **kwargs):
    lr = kwargs.get("learnign_rate", 0.01)   # typo silently uses default!
```
**Why:** `**kwargs` accepts anything, so a misspelled keyword is silently ignored.
**Fix:** prefer explicit keyword-only params (`def train(model, *, learning_rate=0.01)`) so typos raise `TypeError`.

---

## 11. `return` inside a generator (vs yield)

```python
def gen():
    yield 1
    return 99      # this does NOT yield 99; it sets StopIteration.value
    yield 2        # unreachable
print(list(gen()))  # [1]
```
**Why:** in a generator, `return x` ends iteration (and stores `x` on `StopIteration`, used by `yield from`), it doesn't emit a value.
**Fix:** `yield` values; use `return` only to stop early.

---

## 12. Assuming argument order for keyword-only / positional-only

```python
def f(a, /, b, *, c): ...
f(a=1, b=2, c=3)   # ❌ TypeError: 'a' is positional-only
f(1, 2, 3)          # ❌ TypeError: 'c' is keyword-only
f(1, 2, c=3)        # ✅
```
**Fix:** respect `/` (must be positional) and `*` (must be keyword).

---

## 13. Shared mutable state in closures across instances

```python
def make_bank():
    balance = 0
    def deposit(n):
        nonlocal balance
        balance += n
        return balance
    return deposit
a = make_bank(); b = make_bank()
a(100); print(b(0))    # 0 — good, separate closures
```
This one is *correct* — each call to `make_bank` creates a fresh cell. The mistake is *expecting* sharing (or expecting isolation when you actually reused the same closure object). Know that each factory call = new state.

---

## Debugging checklist

1. Weird shared state across calls? → mutable default argument.
2. Loop of closures all returning the last value? → late binding; use `x=x`.
3. Decorator broke `__name__`/help? → missing `@wraps`.
4. Generator gave empty on second use? → exhausted.
5. Generator side effects not happening? → it's lazy; iterate it.
6. `RecursionError`? → missing base case or too deep (use iteration).
7. Keyword typo ignored? → `**kwargs` swallowed it; use explicit params.
8. Caller's data changed unexpectedly? → you mutated a passed-in mutable.

## Root cause

Most function bugs trace to three ideas from Theory/Internals: **defaults evaluate once**, **closures capture variables (cells) not values**, and **generators are lazy, one-shot iterators**. Internalize those three and this list becomes predictable.
