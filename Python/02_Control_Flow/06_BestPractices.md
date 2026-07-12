# Best Practices — Control Flow

How to write branches and loops that read cleanly and don't hide bugs.

---

## 1. Prefer guard clauses over deep nesting

Return/continue early to keep the "happy path" flat.
```python
# ❌ arrow anti-pattern
def handle(user):
    if user is not None:
        if user.active:
            if user.balance > 0:
                return charge(user)
    return None

# ✅ guard clauses
def handle(user):
    if user is None:
        return None
    if not user.active:
        return None
    if user.balance <= 0:
        return None
    return charge(user)
```
Flat is better than nested (Zen of Python).

## 2. Iterate Pythonically — never `range(len(...))`

```python
# ❌
for i in range(len(items)):
    print(items[i])
# ✅ need only values
for item in items:
    print(item)
# ✅ need index too
for i, item in enumerate(items):
    print(i, item)
# ✅ parallel sequences
for name, score in zip(names, scores):
    ...
```

## 3. Use truthiness idiomatically — but not carelessly

```python
if items:              # ✅ non-empty
if not name:            # ✅ empty/None
if value is None:       # ✅ when you must distinguish None from 0/""/[]
```
Don't write `if len(items) > 0:` or `if items != []:` — just `if items:`.

## 4. Guarantee loop termination

Every `while` must make its condition false or `break`. Add a max-iteration safety cap for convergence loops so a bug can't hang forever:
```python
for _ in range(MAX_ITERS):
    step()
    if converged():
        break
else:
    raise RuntimeError("did not converge")
```

## 5. Don't mutate a collection while iterating it

Build a new one (comprehension) or iterate a copy:
```python
# ✅
kept = [x for x in items if keep(x)]
# or
for x in list(items):        # iterate a snapshot
    if drop(x):
        items.remove(x)
```

## 6. Use loop `else` for search "not found" — sparingly

It's elegant for search loops but confuses readers unfamiliar with it. Comment it, or prefer a function with early `return` when clarity matters more than brevity.

## 7. Exit nested loops with a function + return

Cleaner than flags or labeled breaks (which Python lacks):
```python
def search(grid, target):
    for r, row in enumerate(grid):
        for c, val in enumerate(row):
            if val == target:
                return r, c
    return None
```

## 8. Reach for `match` only when it clarifies

- ✅ Good fit: parsing commands, dispatching on message *shape*, walking ASTs, handling structured/JSON-like data.
- ❌ Overkill: a single scalar equality check (`if status == 200`) or a small fixed set → `if/elif` or `dict` dispatch is clearer.
- Always end `match` with `case _:` to handle the unexpected.

## 9. Replace long if/elif dispatch with a dict

```python
# ❌ O(n) chain that switches on one value
def op(name, a, b):
    if name == "add": return a + b
    elif name == "sub": return a - b
    elif name == "mul": return a * b
    ...
# ✅ O(1) dispatch, easy to extend
import operator
OPS = {"add": operator.add, "sub": operator.sub, "mul": operator.mul}
def op(name, a, b):
    return OPS[name](a, b)
```

## 10. Prefer built-ins and comprehensions over manual loops

```python
total = sum(values)                     # not a manual accumulator
present = any(x < 0 for x in values)    # short-circuits
evens = [x for x in values if x % 2 == 0]
```
Clearer, faster (loop in C), fewer bugs.

## 11. Make boundaries explicit and testable

Off-by-one lives at loop boundaries. Prefer half-open ranges (`range(n)` = 0..n-1, matches slicing). When bounds-checking, use chained comparisons: `if 0 <= i < len(arr):`.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| deep nested ifs | guard clauses / early return |
| `for i in range(len(x))` | `enumerate` / direct iteration |
| `if len(x) > 0` | `if x:` |
| `while True` with no clear break | explicit condition or capped loop |
| mutate list during iteration | comprehension / iterate a copy |
| flag var to break nested loops | function + `return` |
| long if/elif on one value | dict dispatch or `match` |
| `match` for a single equality | `if` |
| manual accumulator loop | `sum`/`any`/`all`/comprehension |
| re-using an exhausted iterator | re-create it |

## The senior mindset

Control flow is where bugs are born (off-by-one, wrong boundary, missed case) and where readers spend their attention. Senior code keeps the happy path flat, uses the iteration idiom that matches intent, makes every loop's termination obvious, and reaches for `match`/dict-dispatch when it genuinely clarifies. The goal: a reader should understand *what* the logic does without simulating the machine in their head.
