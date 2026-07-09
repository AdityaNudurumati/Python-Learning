# Theory — Control Flow

Control flow is the grammar of logic: decisions (branch) and repetition (loop). Read with the object model from Module 01 in mind — loops iterate over *objects*, and conditions test *truthiness* of objects.

---

## 1. Sequential execution (the baseline)

By default, Python runs statements top to bottom, one after another. Control-flow constructs *interrupt* this straight-line flow to skip, choose, or repeat.

```
   stmt1 ──▶ stmt2 ──▶ stmt3 ──▶ ...        (default: sequential)
```

Everything below is a way to bend that arrow.

---

## 2. `if` / `elif` / `else` — branching

**Definition.** A conditional statement executes a block **only if** a condition is truthy, optionally choosing among alternatives.

```python
if condition1:
    ...              # runs if condition1 is truthy
elif condition2:
    ...              # runs if condition1 falsy AND condition2 truthy
else:
    ...              # runs if all above are falsy
```

### Why it exists / problem it solves
Programs must react differently to different data — validate input, route a request, choose a model branch. Without branching there is no logic, only a fixed script.

### Execution flow
```
        ┌── condition1 truthy? ──yes──▶ block1 ──┐
   in ──┤                                         ├──▶ out
        └── no ──▶ condition2 truthy? ──yes──▶ block2
                        │
                        no ──▶ else block
```
Only **one** branch runs. `elif`/`else` are optional. Conditions are evaluated top to bottom; the first truthy one wins and the rest are skipped.

### Truthiness (from Module 01, critical here)
The condition need not be a `bool`. Python evaluates its **truthiness**:
- Falsy: `False, None, 0, 0.0, "", [], {}, (), set()`, and objects with `__bool__` → False or `__len__` → 0.
- Truthy: everything else.

```python
if items:            # "if the list is non-empty" — Pythonic
    process(items)
if name is None:      # distinguish None from empty string (don't rely on truthiness here)
    ...
```

### Real-world analogy
A fork in a road with signposts. You read each signpost (condition) in order and take the first road whose sign matches; `else` is the "otherwise, this way" road.

### Advantages / disadvantages
- ✅ Simple, universal, readable.
- ⚠️ Long `if/elif` chains that switch on one value are often better as a `dict` dispatch or `match` (§9). Deeply nested conditionals hurt readability — prefer *guard clauses* (return early).

### Complexity
Each condition test is typically O(1) (plus the cost of computing the condition). Choosing among *n* branches is O(n) tests in the worst case for an `if/elif` chain; a `dict` dispatch is O(1).

---

## 3. The conditional (ternary) expression

```python
status = "pass" if score >= 60 else "fail"
```
**Definition.** An *expression* (produces a value) that chooses between two values based on a condition. Form: `A if cond else B`.

- Use for short, simple value choices — especially in assignments and comprehensions.
- Don't nest deeply (`a if p else (b if q else c)` gets unreadable fast) — use `if/elif` then.

```python
# In a comprehension:
labels = ["+" if x > 0 else "-" if x < 0 else "0" for x in data]
```

---

## 4. The `for` loop — iterating over iterables

**Definition.** `for` repeats a block once **for each item produced by an iterable**. It is *not* a C-style counter loop; it's a "for each element" loop.

```python
for item in iterable:
    ...              # body runs once per item, with item bound each time
```

### What actually happens (the iterator protocol — full detail in Internals)
```
for x in obj:  ≈   it = iter(obj)          # get an iterator
                   while True:
                       try:
                           x = next(it)     # get next item
                       except StopIteration:
                           break             # iterator exhausted
                       <body>
```
Any object that supports `iter()`/`next()` can be looped: lists, tuples, strings, dicts, sets, files, ranges, generators. This uniformity is a core Python strength.

### Real-world analogy
A conveyor belt (the iterable) delivers items one at a time; you (the loop body) do something to each; when the belt is empty (`StopIteration`), you stop.

### Pythonic iteration helpers (memorize — interviewers watch for these)
```python
for i in range(5): ...                 # 0..4 (a lazy sequence, not a list)
for i, x in enumerate(seq): ...         # index + value  (NOT range(len(seq)))
for a, b in zip(list1, list2): ...      # parallel iteration, stops at shortest
for x in reversed(seq): ...             # reverse order
for x in sorted(seq): ...               # sorted order (returns a new list)
for k, v in d.items(): ...              # dict key+value
```

> **The idiom rule:** you almost never need `for i in range(len(seq)): seq[i]`. Use `enumerate` (need the index too) or iterate the sequence directly (need only the value).

### `range`
`range(start, stop, step)` is a lazy, memory-efficient integer sequence — it stores only start/stop/step, generating values on demand. `range(1_000_000_000)` costs almost nothing until iterated.

---

## 5. The `while` loop — repeat until a condition fails

**Definition.** `while` repeats a block **as long as** a condition stays truthy.

```python
while condition:
    ...              # runs while condition is truthy; re-checked each iteration
```

Use `while` when you **don't know the number of iterations in advance** — reading until end-of-input, retrying until success, game loops, convergence loops (train until loss < ε).

```python
# Retry pattern
attempts = 0
while attempts < MAX_RETRIES:
    if try_request():
        break
    attempts += 1
```

### The cardinal rule: guarantee termination
Something in the loop body **must eventually make the condition false** (or `break`). Forgetting to update the loop variable is the classic **infinite loop**:
```python
i = 0
while i < 5:
    print(i)         # ❌ i never changes → infinite loop
# fix: i += 1
```

### `for` vs `while`
| Use `for` when | Use `while` when |
|----------------|------------------|
| iterating a known collection/range | condition-driven, unknown count |
| "for each element" | "until something happens" |
| almost always in Python | retries, event/game loops, convergence |

---

## 6. `break`, `continue`, `pass`

- **`break`** — exit the *innermost* loop immediately.
- **`continue`** — skip the rest of the current iteration; go to the next.
- **`pass`** — do nothing (a syntactic placeholder where a statement is required).

```python
for x in data:
    if x is None:
        continue          # skip Nones
    if x == SENTINEL:
        break             # stop entirely
    process(x)

def todo():
    pass                  # valid empty body (implement later)
```

```
   continue:  ──▶ [body...] ──skip rest──▶ (next iteration)
   break:     ──▶ [body...] ──────────────▶ (exit loop)
```

---

## 7. The loop `else` clause (Python-specific, interview favorite)

Both `for` and `while` can have an `else` block that runs **only if the loop completed without hitting `break`**.

```python
for x in haystack:
    if x == needle:
        print("found")
        break
else:
    print("not found")     # runs ONLY if no break happened
```

Read `else` here as **"no break."** It's perfect for search loops: the `else` is the "we searched everything and didn't find it" case, without needing a `found = False` flag.

```
   loop runs ──▶ break?  ──yes──▶ skip else
                   │
                   no (natural end) ──▶ run else
```

---

## 8. Nested loops

Loops inside loops — for grids, matrices, pairwise comparisons.

```python
for row in matrix:
    for value in row:
        print(value, end=" ")
    print()
```

- Complexity multiplies: two nested loops over *n* items → **O(n²)**.
- `break` only exits the **innermost** loop. To break outer loops, use a flag, a `for/else`, or (cleanest) refactor into a function and `return`:

```python
def find_pair(grid, target):
    for r, row in enumerate(grid):
        for c, val in enumerate(row):
            if val == target:
                return (r, c)      # exits BOTH loops cleanly
    return None
```

---

## 9. Structural pattern matching — `match` / `case` (PEP 634, Python 3.10+)

**Definition.** `match` compares a *subject* against a series of **patterns**, running the first that matches. It is **not** a mere C `switch` — it can **destructure** data and **capture** parts of it.

```python
match command.split():
    case ["go", direction]:            # sequence pattern: 2 items, 2nd captured
        move(direction)
    case ["take", *items]:             # capture the rest into a list
        pick_up(items)
    case ["quit" | "exit"]:            # OR pattern
        stop()
    case _:                            # wildcard — the default
        print("unknown command")
```

### Pattern kinds
| Pattern | Example | Matches |
|---------|---------|---------|
| Literal | `case 200:` | that exact value |
| Capture | `case x:` | anything, binds to `x` |
| Wildcard | `case _:` | anything, binds nothing (default) |
| OR | `case 401 \| 403:` | any listed alternative |
| Sequence | `case [a, b]:` | a 2-element sequence, destructured |
| Star | `case [first, *rest]:` | sequence, rest captured |
| Mapping | `case {"type": t}:` | a dict with that key |
| Class | `case Point(x=0, y=y):` | instance with attributes |
| Guard | `case n if n > 0:` | pattern **plus** a boolean condition |

### Guards
A `case` can add an `if` guard — the case matches only if the pattern matches **and** the guard is truthy:
```python
match point:
    case (x, y) if x == y:
        print("on the diagonal")
    case (x, y):
        print("off the diagonal")
```

### Why it exists / when to use
It shines for **shape-based dispatch**: parsing commands, handling structured messages (JSON-like dicts), walking ASTs, routing events by type/shape. For simple equality on one scalar, an `if/elif` or `dict` dispatch is often clearer — don't force `match`.

> **Gotcha:** `case Point(x=0)` matches by *structure*; but a bare `case SOME_NAME:` is a **capture** (binds everything), not a comparison to the variable `SOME_NAME`. To match against a constant, use a dotted name (`case Color.RED:`) or a literal.

---

## 10. Loop performance (why Python loops are "slow")

Each iteration of a pure-Python loop executes several bytecode ops through the C eval loop, and touches full `PyObject`s (Module 00/09). For numeric work over large data this is 10–100× slower than compiled code. The professional responses:
- **Vectorize** with NumPy (Module 14) — move the loop into C.
- Use **comprehensions** (Module 04) — slightly faster than manual `append` loops and clearer.
- Use built-ins (`sum`, `any`, `all`, `map`) that loop in C.
- Only micro-optimize after **profiling** (Module 00).

```python
# slow-ish pure Python
total = 0
for x in data: total += x
# faster + clearer
total = sum(data)
# fastest for big numeric arrays (Module 14)
total = np.array(data).sum()
```

---

## Summary

- **Branching:** `if`/`elif`/`else` pick one block by truthiness; the ternary is the expression form.
- **`for`** iterates any **iterable** via the iterator protocol (`iter`/`next`/`StopIteration`); use `enumerate`/`zip`/`range`/`items`, not `range(len(...))`.
- **`while`** repeats until a condition fails; **guarantee termination**.
- **`break`/`continue`/`pass`** control flow within loops; **loop `else`** runs when no `break` occurred.
- **Nested loops** multiply complexity; `break` exits only the inner loop — `return` from a function to exit all.
- **`match`/`case`** does structural, destructuring, guarded dispatch — more than a switch.
- Pure-Python loops are slow → vectorize/use built-ins for hot numeric paths.

## Revision notes

1. `for x in obj` = `iter(obj)` then `next()` until `StopIteration`.
2. Prefer `enumerate`/`zip`; avoid `for i in range(len(seq))`.
3. `while` needs a guaranteed exit — update the variable or `break`.
4. Loop `else` = "ran to completion without `break`."
5. `break` exits only the innermost loop; `return` escapes nested loops.
6. `match` captures/destructures; a bare name in `case` is a capture, not a comparison.
7. Hot numeric loops → NumPy / built-ins, not pure Python.
