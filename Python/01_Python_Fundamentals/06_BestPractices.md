# Best Practices — Python Fundamentals

Habits that make fundamentals-level code clean, correct, and senior. Small choices here compound across every file you ever write.

---

## 1. Name things for the reader

- `snake_case` for variables/functions, `PascalCase` for classes, `UPPER_SNAKE` for constants.
- Names should reveal *intent*: `learning_rate`, not `lr` or `x` (except tiny scopes like `for i in range(n)`).
- Use `_` for values you deliberately ignore: `for _ in range(retries):`.
- Prefix internal/private names with a single underscore: `_cache`.
- **Never shadow builtins.** `list = [1,2]` destroys the `list` type for that scope. Avoid `list`, `dict`, `set`, `str`, `id`, `type`, `sum`, `min`, `max`, `input`, `file`.

```python
# ❌
l = [1, 2]; type = "cnn"; sum = 0
# ✅
items = [1, 2]; model_type = "cnn"; total = 0
```

## 2. Use `is` and `==` correctly

- `is None` / `is not None` — always, for the None check (fast, unambiguous).
- `==` for every value comparison.
- Never `if x == None`, never `if x is 5`.

```python
if config is None:            # ✅
    config = default_config()
if count == 0:                # ✅
    ...
```

## 3. Respect mutability — copy when you mean to copy

- Assume `b = a` shares the object. If you need independence, copy explicitly.
- Prefer building new immutables over mutating shared state when reasoning is tricky.
- Never use a mutable object as a default argument — use `None` and create inside.

```python
def add(item, into=None):
    if into is None:
        into = []
    into.append(item)
    return into
```

- Know shallow vs deep copy:
```python
import copy
shallow = original[:]              # top level copied; nested objects shared
deep = copy.deepcopy(original)     # fully independent (slower)
```

## 4. Convert input explicitly and validate

`input()` returns `str`. Convert and guard:
```python
raw = input("epochs: ")
try:
    epochs = int(raw)
except ValueError:
    raise SystemExit(f"expected an integer, got {raw!r}")
```
Never trust that a string is a number.

## 5. Compare floats with tolerance

```python
import math
if math.isclose(a, b, rel_tol=1e-9):   # ✅
    ...
# ❌ if a == b:   # fragile for floats
```
For money/exact decimals, use `decimal.Decimal`, not `float`.

## 6. Prefer f-strings

```python
print(f"{name}: {score:.2%}")          # ✅ readable, fast
# avoid "%s: %s" % (...) and "{}".format(...) in new code
```

## 7. Keep scope tight; avoid `global`

- Functions should take inputs and return outputs, not reach out to module globals.
- `global` mutable state is a bug magnet and hard to test. Pass values in, return results out.
- Use `nonlocal` only in deliberate closure patterns (counters, decorators).

```python
# ❌ hidden dependency on a global
total = 0
def add(x):
    global total
    total += x
# ✅ explicit
def add(total, x):
    return total + x
```

## 8. Use truthiness idiomatically — but carefully

```python
if items:            # ✅ "if the list is non-empty"
    ...
if not name:          # ✅ empty string / None
    ...
```
But beware: `0`, `0.0`, `""`, `[]`, `{}`, `None`, `False` are all falsy. If you must distinguish "empty" from "absent," check `is None` explicitly:
```python
if value is None:     # ✅ distinguishes None from 0 or ""
    ...
```

## 9. Type-hint even simple code

```python
def normalize(x: float, mean: float, std: float) -> float:
    return (x - mean) / std
```
It documents intent and lets `mypy` catch bugs (Module 08 goes deep).

## 10. Let tools enforce style

Run `black` (format), `ruff` (lint), `mypy` (types) from Module 00. Don't hand-align or manually sort imports — automate it.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead | Why |
|-----------------|---------------|-----|
| `if x == None` | `if x is None` | identity check is the intent |
| `def f(x, box=[])` | `box=None` + create inside | shared mutable default |
| `l = [...]`, `sum = 0` | non-builtin names | shadowing breaks builtins |
| `b = a` expecting a copy | `b = a.copy()` | aliasing bug |
| `s += x` in a loop | `"".join(parts)` | O(n²) → O(n) |
| `a == b` for floats | `math.isclose` | binary float error |
| `global` mutable state | pass in / return out | testability |
| single-letter names | intent-revealing names | readability |
| `int(input())` without try | validate/convert safely | crashes on bad input |
| `from mod import *` | explicit imports | namespace pollution |

## The senior mindset

Fundamentals are where correctness is cheapest to establish and most expensive to retrofit. A senior engineer's fundamentals code is *boringly clear*: obvious names, explicit conversions, no clever truthiness tricks, no hidden globals. When a bug appears three layers up in a model-training pipeline, it's the clarity of this base layer that lets you find it in minutes instead of hours. Master the model (`names → objects`), and you'll debug from understanding rather than guesswork for the rest of your career.
