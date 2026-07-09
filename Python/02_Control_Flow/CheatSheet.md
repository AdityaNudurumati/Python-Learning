# Cheat Sheet — Control Flow

---

## Branching
```python
if cond:
    ...
elif cond2:
    ...
else:
    ...

value = A if cond else B          # ternary expression
```
Truthy check: `if items:` (non-empty). Falsy: `0 0.0 "" [] {} () set() None False`.
Guard clauses > deep nesting — return early.

## for (iterate any iterable)
```python
for x in iterable: ...
for i in range(start, stop, step): ...
for i, x in enumerate(seq, start=0): ...    # index + value
for a, b in zip(s1, s2): ...                # parallel (stops at shortest)
for a, b in zip(s1, s2, strict=True): ...   # error if unequal length (3.10+)
for x in reversed(seq): ...
for x in sorted(seq): ...
for k, v in d.items(): ...
```
**Never** `for i in range(len(seq)): seq[i]` — use `enumerate` or iterate directly.

## while (condition-driven)
```python
while cond:
    ...
    # MUST make cond eventually false, or break
```
Use for retries, event/game loops, convergence.

## Loop control
```python
break       # exit innermost loop
continue    # next iteration
pass        # no-op placeholder
```

## Loop else = "no break"
```python
for x in seq:
    if match(x): break
else:
    print("not found")     # runs only if loop finished without break
```

## Nested loops
- Complexity multiplies (n×n → O(n²)).
- `break` exits only inner loop. To exit all: `return` from a function.

## match / case (3.10+)
```python
match subject:
    case 200:                      # literal
    case 401 | 403:                # OR
    case [a, b]:                   # sequence, destructure
    case [first, *rest]:           # star capture
    case {"type": t, "x": x}:      # mapping
    case Point(x=0, y=y):          # class pattern
    case n if n > 0:               # guard
    case _:                        # wildcard/default
```
Bare `case NAME:` = **capture** (binds anything), NOT comparison. Use dotted names / literals to match constants.

## Iterator protocol (the internals)
```python
it = iter(obj)      # __iter__
next(it)            # __next__  → StopIteration when done
```
- Iterable = re-iterable (list, str, dict, range).
- Iterator = one-shot (zip, enumerate, generator, file).

## Performance
- Prefer built-ins that loop in C: `sum any all min max map filter sorted`.
- `any`/`all` short-circuit.
- Comprehensions > manual append loops (faster + clearer).
- Hot numeric loops → NumPy (Module 14).
- `range` is lazy — don't `list()` it just to iterate.

## Common bugs
| Bug | Fix |
|-----|-----|
| infinite `while` | update loop var / `break` |
| off-by-one | `range(n)` is 0..n-1; check `<` vs `<=` |
| mutate list while iterating | iterate a copy / build new list |
| `for i in range(len(x))` | `enumerate` / direct iteration |
| `break` doesn't exit outer loop | `return` from function |
| relying on iterator twice | it's exhausted; re-create it |

## Idiom quickies
```python
if 0 <= i < len(arr): ...          # chained comparison bounds check
result = data and data[0]           # safe first element or falsy
[x for x in seq if pred(x)]         # filter
[f(x) for x in seq]                 # map
{k: v for k, v in pairs}            # dict comprehension
any(p(x) for x in seq)              # exists?
all(p(x) for x in seq)              # for all?
```
