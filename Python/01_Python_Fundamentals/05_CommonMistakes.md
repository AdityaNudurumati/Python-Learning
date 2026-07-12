# Common Mistakes — Python Fundamentals

Each: what it looks like, *why* it happens (rooted in the name→object model), and the fix. These cause more beginner bug-hours than anything else in Python.

---

## 1. Thinking `b = a` copies

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)          # [1, 2, 3, 4]  — "why did a change?!"
```
**Why:** `=` binds `b` to the *same object* `a` names. No copy happens. Mutating through either name mutates the one shared object.
**Fix:** copy explicitly — `b = a.copy()`, `b = a[:]`, `b = list(a)`, or `copy.deepcopy(a)` for nested structures.

---

## 2. Mutable default argument

```python
def append_to(x, lst=[]):    # ❌ list created ONCE, at def time
    lst.append(x)
    return lst
append_to(1)   # [1]
append_to(2)   # [1, 2]  ← shared!
```
**Why:** default values are evaluated once, when the function is defined, and stored on the function object. The same list persists across calls.
**Fix:**
```python
def append_to(x, lst=None):
    if lst is None:
        lst = []
    lst.append(x)
    return lst
```

---

## 3. `is` instead of `==` (and getting fooled by caching)

```python
x = 1000
if x is 1000:        # ❌ SyntaxWarning in 3.8+, and unreliable
    ...
```
**Why:** `is` tests identity. It *accidentally* works for −5..256 and short strings due to interning, teaching a false lesson; it fails for larger values.
**Fix:** use `==` for values; reserve `is` for `None`/`True`/`False`/sentinels.

---

## 4. Forgetting `input()` returns a string

```python
n = input("n: ")     # "5"
print(n * 2)          # "55"  not 10 — string repetition!
print(n + 1)          # TypeError: can only concatenate str to str
```
**Fix:** `n = int(input("n: "))` (and wrap in try/except for safety).

---

## 5. Float equality

```python
if 0.1 + 0.2 == 0.3:      # ❌ False
    ...
```
**Why:** floats are binary approximations; `0.1`, `0.2`, `0.3` aren't exactly representable.
**Fix:** `math.isclose(0.1 + 0.2, 0.3)`, or `decimal.Decimal` for exact arithmetic (money).

---

## 6. `int()` truncates, it doesn't round

```python
int(3.99)     # 3, not 4
int(-3.99)    # -3 (toward zero)
```
**Fix:** use `round(3.99)` → 4 for rounding. Know that `round` uses banker's rounding: `round(2.5) == 2`, `round(3.5) == 4`.

---

## 7. `UnboundLocalError` from assigning to a global-looking name

```python
count = 0
def bump():
    count += 1        # ❌ UnboundLocalError
bump()
```
**Why:** because `count` is *assigned* inside the function, Python treats it as **local for the entire function body** — so `count += 1` reads a local that hasn't been assigned yet.
**Fix:** `global count` (if you truly mean the module variable) or better, pass it in and return it.

---

## 8. `[[]] * n` shares the inner list

```python
grid = [[0]] * 3
grid[0].append(1)
print(grid)          # [[0, 1], [0, 1], [0, 1]]  — all three changed!
```
**Why:** `* 3` copies the *reference* to the one inner list three times.
**Fix:** build independent inner lists:
```python
grid = [[0] for _ in range(3)]
```

---

## 9. Shadowing builtins

```python
list = [1, 2, 3]
new = list((4, 5))   # ❌ TypeError: 'list' object is not callable
```
**Why:** you rebound the name `list` from the type to your list object.
**Fix:** use non-builtin names (`items`, `values`). If you did it in a REPL, restart or `del list`.

---

## 10. Confusing `+` and `+=` on lists (aliasing)

```python
a = [1, 2]; b = a
b = b + [3]      # a stays [1, 2]  (b rebound to a NEW list)
a = [1, 2]; b = a
b += [3]          # a becomes [1, 2, 3]  (in-place mutate via __iadd__)
```
**Why:** `+` builds a new list (`__add__`); `+=` mutates in place (`__iadd__`). With an alias, only `+=` is visible through the other name.
**Fix:** know which you want; if you need a fresh list, use `+` or copy first.

---

## 11. Chained assignment with a mutable

```python
a = b = []       # a and b are the SAME list
a.append(1)
print(b)          # [1]
```
**Why:** chained assignment binds both names to one object.
**Fix:** `a, b = [], []` for two independent lists.

---

## 12. Truthiness hiding "zero is valid"

```python
def apply_discount(price, discount):
    discount = discount or 0.10   # ❌ if discount is 0.0, uses 0.10!
```
**Why:** `0.0`, `0`, `""`, `[]` are falsy, so `or` overrides a legitimate zero.
**Fix:** `discount = 0.10 if discount is None else discount`.

---

## 13. `==` between different types silently False

```python
"5" == 5          # False (no error) — string vs int
```
**Why:** cross-type `==` returns `False`, it doesn't raise. Easy to miss when data types drift.
**Fix:** convert deliberately; consider type hints + mypy to catch mismatches early.

---

## 14. Assuming dict/set can hold any key

```python
seen = set()
seen.add([1, 2])     # ❌ TypeError: unhashable type: 'list'
```
**Fix:** use immutable/hashable keys — `tuple(...)` instead of `list`, `frozenset(...)` instead of `set`.

---

## Debugging checklist for "weird value" bugs

1. Did I alias instead of copy? (`b = a` on a mutable?)
2. Is it a mutable default argument?
3. Did I compare with `is` where I meant `==`?
4. Is a float equality failing? → `math.isclose`.
5. Did `input()` give me a string I forgot to convert?
6. Did I shadow a builtin?
7. Is `[[...]] * n` sharing an inner object?
8. Print `id()` and `type()` of the suspicious value — the object model never lies.

## The root cause of almost all of these

Nearly every mistake here traces to **one misconception: that variables are boxes holding values, and assignment copies.** They're not; it doesn't. Names point at objects; assignment shares references; mutable objects change under all their names. Internalize the name→object model from `02_Theory.md` and this entire list becomes obvious rather than surprising.
