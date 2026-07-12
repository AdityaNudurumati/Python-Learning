# Best Practices — Python Collections

Choosing and using containers the way senior engineers do. The recurring theme: **let complexity and semantics pick the container.**

---

## 1. Pick the container by the operation you do most

| You do this most | Use |
|------------------|-----|
| index by position, append to end | `list` |
| test membership / dedup | `set` |
| look up by key | `dict` |
| add/remove at both ends | `deque` |
| count things | `Counter` |
| group things | `defaultdict(list)` |
| repeatedly get min/max | `heapq` |
| binary search a sorted seq | `bisect` |
| millions of numbers | `array` / NumPy |

If you catch yourself writing `if x in some_list` inside a loop, stop and use a `set`.

## 2. Prefer specialized `collections` types over hand-rolled logic

```python
# ❌ manual counting
counts = {}
for x in data:
    counts[x] = counts.get(x, 0) + 1
# ✅
from collections import Counter
counts = Counter(data)

# ❌ manual grouping with membership checks
groups = {}
for x in data:
    groups.setdefault(key(x), []).append(x)
# ✅
from collections import defaultdict
groups = defaultdict(list)
for x in data:
    groups[key(x)].append(x)
```
Less code, fewer bugs, clearer intent.

## 3. Use comprehensions for building — but keep them readable

```python
squares = [x*x for x in nums]                    # ✅
evens   = [x for x in nums if x % 2 == 0]        # ✅
# ❌ too much — use a loop
result = [transform(x, y) for x in xs for y in ys if cond(x) and other(y) or edge(x, y)]
```
One transform, at most one or two clauses. Beyond that, a `for` loop is clearer. Use a **generator expression** (`(...)`) when you only iterate once or over huge data.

## 4. Reach for `set` algebra instead of loops

```python
common   = set_a & set_b           # ✅ vs nested loops
only_in_a = set_a - set_b
all_items = set_a | set_b
```
Declarative, O(n), and obviously correct.

## 5. Use `tuple`/`namedtuple`/`dataclass` for records, not bare lists

```python
# ❌ positional list — what's index 2 again?
user = ["Ada", 36, "ada@x.io"]
# ✅ self-documenting
from collections import namedtuple
User = namedtuple("User", "name age email")
user = User("Ada", 36, "ada@x.io")
user.email
```
For mutable records with methods/defaults, use `@dataclass` (Module 08).

## 6. Don't mutate while iterating

Iterate a snapshot (`list(d)`) or build a new collection with a comprehension. Views (`.keys()`, `.items()`) are live and raise if the dict changes size during iteration.

## 7. `setdefault` / `defaultdict` for get-or-create; `Counter` for counts

Never write the `if key not in d: d[key] = []` pattern — it's what these tools exist to remove.

## 8. Know `sort()` vs `sorted()` and stability

- `list.sort()` sorts **in place**, returns `None`.
- `sorted(iterable)` returns a **new** list, works on any iterable.
- Timsort is **stable** → for multi-key sorts, sort by the least-significant key first, or use a tuple key: `sorted(data, key=lambda r: (r.dept, -r.salary))`.

## 9. Use `heapq` for top-K instead of full sort

For "the 10 largest of a million," `heapq.nlargest(10, data)` is O(n log k), beating `sorted(data)[-10:]` which is O(n log n).

## 10. Prefer immutable containers for shared/constant data

Module-level constants → `tuple`/`frozenset`, not `list`/`set`. They can't be accidentally mutated and can be used as dict keys / set members.

```python
VALID_STATES = frozenset({"open", "closed", "pending"})
```

## 11. Convert once, query many

If you'll test membership repeatedly against a fixed list, build a `set` **once** outside the loop, not inside.

```python
blocked = set(blocked_list)          # once
results = [u for u in users if u.id not in blocked]   # each check O(1)
```

## 12. For big numeric data, leave pure-Python containers behind

A `list` of floats is pointers to boxed objects. `array.array` packs raw C values; **NumPy** (Module 14) packs them *and* vectorizes operations at C speed. In AI code, numeric data lives in NumPy/PyTorch tensors, not lists.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| `x in big_list` in a loop | build a `set` once |
| `list.pop(0)` / `insert(0,...)` as a queue | `deque` |
| manual count dict | `Counter` |
| `if k not in d: d[k]=[]` | `defaultdict` / `setdefault` |
| `{}` for empty set | `set()` |
| mutate dict/list while iterating | iterate `list(...)` / comprehension |
| bare positional list as a record | `namedtuple`/`dataclass` |
| `sorted(data)[-k:]` for top-K | `heapq.nlargest(k, data)` |
| `new = lst.sort()` | `lst.sort()` or `new = sorted(lst)` |
| mutable module constant | `tuple`/`frozenset` |
| list of millions of numbers | `array`/NumPy |

## The senior mindset

Container choice is where a program's performance is silently decided. The senior engineer thinks in complexity: "this runs inside a loop over n items, and each iteration does a membership test — that must be O(1), so it's a set." They use the `collections`/`heapq`/`bisect` tools to express intent directly, keeping code short and correct. Master the complexity table and the hash-table/dynamic-array models, and you'll pick the right container reflexively — turning would-be O(n²) code into O(n) without thinking hard about it.
