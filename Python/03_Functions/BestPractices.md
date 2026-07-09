# Best Practices — Functions

How to design functions and use closures/decorators/generators the way senior engineers do.

---

## 1. Small, single-responsibility functions

A function should do **one** thing and be nameable by a verb phrase (`load_config`, `normalize_scores`). If you struggle to name it, it does too much — split it. Aim for functions that fit on a screen.

## 2. Design clear signatures

- Prefer **keyword-only** parameters for options/flags so call sites are self-documenting:
```python
def train(model, data, *, epochs=10, lr=1e-3, verbose=False): ...
train(m, d, epochs=5, verbose=True)      # ✅ obvious
```
- Avoid boolean positional args (`resize(img, True, False)` is unreadable) → make them keyword-only.
- Keep parameter counts low (≤ ~4). Group related params into a dataclass/config object (Module 08).
- Type-hint parameters and return values.

## 3. Never use mutable default arguments

```python
def f(items=None):
    if items is None:
        items = []
    ...
```
Defaults evaluate once; a mutable default is shared across calls. Sentinel `None` (or a unique `_MISSING = object()`) is the fix.

## 4. Always `functools.wraps` your decorators

Without it, tooling, tracebacks, `help()`, and other decorators break. It's one line — never skip it.

## 5. Prefer generators for large or streaming data

If you're building a list only to iterate it once, use a generator (`yield` or a genexpr) — O(1) memory, composable pipelines:
```python
def clean(lines):
    for line in lines:
        line = line.strip()
        if line and not line.startswith("#"):
            yield line
```
Return a list only when the caller needs random access, `len`, or multiple passes.

## 6. Use closures for small stateful helpers; classes when state grows

A closure (or `functools.partial`) is perfect for a one-off configured function. When state and behavior multiply (multiple methods, invariants), use a class (Module 05). Don't build elaborate closure webs where a class is clearer.

## 7. Prefer comprehensions over `map`/`filter` + `lambda`

```python
[f(x) for x in items]                 # ✅
[x for x in items if pred(x)]          # ✅
map(existing_named_fn, items)          # ✅ ok when passing a named function
list(map(lambda x: x+1, items))        # ❌ comprehension is clearer
```
Reserve `reduce` for genuine folds; often `sum`, `math.prod`, `any`, `all`, or a loop is clearer.

## 8. Recursion: know your depth

Use recursion for naturally recursive structures (trees, divide-and-conquer, backtracking). For linear repetition or deep data, use iteration — CPython has no tail-call optimization and a ~1000-frame limit. Memoize exponential recursion with `@functools.cache`.

## 9. Return early; return consistently

Guard clauses over nested ifs. Return the same *type* from all paths (don't return a list sometimes and `None` other times without documenting it) — or use `Optional[...]` in the type hint.

## 10. Write docstrings for public functions

State what it does, its parameters, return value, and raised exceptions. Use a consistent style (Google/NumPy/reST). Docstrings power `help()`, IDEs, and generated docs.

```python
def normalize(x: np.ndarray, *, axis: int = 0) -> np.ndarray:
    """Scale x to zero mean and unit variance along `axis`.

    Args:
        x: Input array.
        axis: Axis to normalize over.
    Returns:
        The normalized array (same shape as x).
    Raises:
        ValueError: If x has zero variance along `axis`.
    """
```

## 11. Avoid side effects in "pure-looking" functions

A function named `calculate_total` shouldn't also write to a file or mutate a global. Separate **computation** (pure, testable) from **effects** (I/O, mutation). Pure functions are trivially unit-testable.

## 12. Use `functools.lru_cache`/`cache` for expensive pure functions

Memoize deterministic functions with hashable args (config lookups, recursive DP). Remember it holds references (memory) and won't work with unhashable args.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| `def f(x, box=[])` | `box=None` + create inside |
| decorator without `@wraps` | add `@functools.wraps(func)` |
| boolean positional flags | keyword-only params |
| naming a lambda | `def` |
| `list(map(lambda ...))` | comprehension |
| deep recursion for linear work | loop |
| building a list to iterate once | generator |
| giant function doing 5 things | split by responsibility |
| mutating globals inside functions | pass in, return out |
| returning different types per path | consistent type / `Optional` |

## The senior mindset

Functions are the vocabulary of your program. Good functions have honest, minimal signatures; do one thing; separate pure computation from effects; and use Python's power features (closures, decorators, generators) where they genuinely reduce complexity — not to show off. A codebase of small, well-named, well-typed, side-effect-honest functions is one that others (and future you) can read, test, and change without fear. That readability is worth more than any clever one-liner.
