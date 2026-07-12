# Theory — Python Collections

Containers are where algorithms meet data. The key skill is not memorizing APIs but knowing each container's **underlying data structure** and **complexity**, so you pick the right one. Keep Module 01's mutability/hashability in mind throughout.

---

## 1. `list` — the dynamic array

**Definition.** A `list` is an **ordered, mutable** sequence of object references, implemented as a **dynamic (resizable) array**: a contiguous block of pointers that grows automatically.

```python
nums = [3, 1, 4, 1, 5]
nums.append(9)          # add to end
nums[0] = 99            # index assignment (mutable)
nums.insert(0, -1)      # insert at front (shifts everything!)
```

### Memory model
```
   list object ──▶ [ptr0][ptr1][ptr2]...   ← contiguous array of POINTERS
                     │     │     │
                     ▼     ▼     ▼
                   obj    obj   obj         ← the actual objects (elsewhere on heap)
```
A list stores *references*, not the objects themselves — which is why a list can hold mixed types and why `[a] * 3` shares one object (Module 01).

### Why it exists / problem it solves
An ordered, growable collection with **O(1) random access by index** — the workhorse for sequences of unknown length.

### Complexity (memorize)
| Operation | Complexity | Why |
|-----------|-----------|-----|
| `lst[i]` (index) | O(1) | direct offset into the array |
| `lst[i] = x` | O(1) | direct write |
| `append(x)` | **amortized O(1)** | over-allocation (Internals) |
| `pop()` (end) | O(1) | remove last |
| `insert(0, x)` / `pop(0)` | **O(n)** | shift all elements |
| `x in lst` | **O(n)** | linear scan |
| `lst.remove(x)` | O(n) | search + shift |
| `len(lst)` | O(1) | stored |
| slicing `lst[a:b]` | O(k) | copies k elements |
| `sort()` | O(n log n) | Timsort |

> **The two big traps:** membership (`in`) is **O(n)** — use a `set` for repeated lookups. Front insert/pop is **O(n)** — use a `deque`.

### Real-world analogy
A numbered row of lockers in a wall. Jumping to locker #47 is instant (O(1)). But inserting a new locker at the front means renumbering and shifting everything (O(n)).

---

## 2. `tuple` — the immutable sequence

**Definition.** A `tuple` is an **ordered, immutable** sequence. Same array-of-pointers layout as a list, but fixed after creation.

```python
point = (3, 4)          # parentheses (or just: 3, 4)
x, y = point            # unpacking
single = (5,)           # one-element tuple needs the trailing comma!
```

### Why immutable matters
- **Hashable** (if its elements are) → usable as dict keys / set elements.
- **Safer** — can't be accidentally mutated.
- **Slightly smaller and faster** than a list; CPython caches/reuses small tuples.
- Signals intent: "this is a fixed record" (a point, an RGB color, a DB row).

### list vs tuple (interview staple)
| | list | tuple |
|--|------|-------|
| mutable | yes | no |
| hashable | no | yes (if elements are) |
| use for | homogeneous, variable-length collections | fixed heterogeneous records |
| method count | many | few (immutable) |

Rule of thumb: **list for "a bunch of the same thing," tuple for "a fixed group of related things."** For named fields, prefer `namedtuple`/`dataclass` over a bare tuple.

---

## 3. `dict` — the hash table

**Definition.** A `dict` maps **keys to values** using a **hash table**: keys are hashed to array slots for **average O(1)** insert/lookup/delete. Keys must be **hashable** (immutable). Since Python 3.7, dicts **preserve insertion order** (a language guarantee).

```python
user = {"name": "Ada", "age": 36}
user["email"] = "ada@x.io"      # insert / update  O(1)
print(user["name"])              # lookup           O(1)
print(user.get("phone", "n/a"))  # safe lookup with default
del user["age"]                  # delete           O(1)
for k, v in user.items(): ...    # iterate (in insertion order)
```

### How lookup works (concept; details in Internals)
```
   key "name" ──hash()──▶ 0x8f3a... ──mask──▶ slot 5 in the table
                                                  │
                                                  ▼
                                          (key, value) stored/compared
   collision? → probe to another slot (open addressing)
```

### Complexity
| Operation | Average | Worst |
|-----------|---------|-------|
| `d[k]` lookup | O(1) | O(n) (pathological hashes) |
| `d[k] = v` insert | O(1) | O(n) |
| `del d[k]` | O(1) | O(n) |
| `k in d` | O(1) | O(n) |
| iterate | O(n) | O(n) |

### Why it exists / problem it solves
Instant lookup by key — the most important data structure in programming. Frequency counts, caches, indexes, adjacency lists, JSON objects, configuration — all dicts. The O(1) lookup is *the* reason to convert a list to a set/dict when you'll query it repeatedly.

### Useful methods
```python
d.get(k, default)          # no KeyError
d.setdefault(k, [])        # get-or-init
d.keys() / .values() / .items()   # dynamic views
d.update(other)            # merge
d | other                  # merge (3.9+), d |= other
{**a, **b}                 # merge via unpacking
d.pop(k, default)
```

---

## 4. `set` and `frozenset` — hash sets

**Definition.** A `set` is an **unordered collection of unique, hashable elements**, backed by a hash table (like a dict with keys only). `frozenset` is its immutable, hashable cousin.

```python
seen = {1, 2, 3}
seen.add(2)              # no-op (already present)
print(3 in seen)         # O(1) membership — the killer feature
a, b = {1, 2, 3}, {2, 3, 4}
print(a & b)             # {2, 3}   intersection
print(a | b)             # {1,2,3,4} union
print(a - b)             # {1}      difference
print(a ^ b)             # {1, 4}   symmetric difference
```

### Complexity
| Operation | Average |
|-----------|---------|
| `add` / `remove` / `x in s` | O(1) |
| union/intersection/difference | O(len) |

### Why it exists / problem it solves
**O(1) membership testing** and **deduplication**. Any time you write `if x in big_list` repeatedly, convert to a set. Set algebra expresses "common elements," "unique to A," etc. declaratively.

> `{}` is an **empty dict**, not an empty set. Use `set()` for an empty set.

---

## 5. Comprehensions

**Definition.** A concise, expression-based syntax to build a list/set/dict/generator from an iterable.

```python
squares   = [x*x for x in range(10)]              # list
evens_set = {x for x in range(10) if x % 2 == 0}  # set
name_len  = {name: len(name) for name in names}   # dict
lazy      = (x*x for x in range(10))              # generator (lazy)
```

### With condition and transform
```python
[f(x) for x in data if pred(x)]                   # filter + map
[x if x > 0 else 0 for x in data]                 # conditional VALUE (ternary)
[y for row in matrix for y in row]                # nested / flatten (order: outer-first)
```

### Why prefer them
- More readable and **faster** than an equivalent `append` loop (the append lookup is optimized away).
- Declarative: says *what* you want, not *how* to build it.

### When *not* to
- If it needs multiple statements, side effects, or is deeply nested → use a normal loop. Readability first. A comprehension you can't read at a glance is worse than a loop.

---

## 6. The `collections` module — specialized containers

### `deque` — double-ended queue
```python
from collections import deque
dq = deque([1, 2, 3], maxlen=None)
dq.appendleft(0)     # O(1) at the FRONT (list would be O(n)!)
dq.append(4)         # O(1) at the end
dq.popleft()         # O(1) from the front
```
Backed by a doubly-linked list of blocks. **Use for queues, sliding windows, and any front operations.** (Random indexing is O(n), unlike list's O(1).)

### `Counter` — frequency multiset
```python
from collections import Counter
c = Counter("mississippi")
print(c)                 # Counter({'i':4,'s':4,'p':2,'m':1})
print(c.most_common(2))  # [('i', 4), ('s', 4)]
c.update("miss")         # add more counts
```
The idiomatic way to count anything. Supports arithmetic (`c1 + c2`, `c1 - c2`).

### `defaultdict` — dict with auto-initialized values
```python
from collections import defaultdict
groups = defaultdict(list)
for word in words:
    groups[word[0]].append(word)   # no KeyError; auto-creates []
counts = defaultdict(int)
for x in data:
    counts[x] += 1                  # auto-starts at 0
```
Eliminates `if k not in d` boilerplate. The factory (`list`, `int`, `set`) provides the default.

### `OrderedDict` — order-aware dict
Historically preserved insertion order; since 3.7 regular dicts do too. Still useful for `move_to_end()` and order-sensitive equality (an LRU cache building block).

### `ChainMap` — layered lookups
```python
from collections import ChainMap
config = ChainMap(overrides, defaults)   # searches overrides first, then defaults
```
Great for config layering (CLI args → env → defaults) without merging.

### `namedtuple` — lightweight record
```python
from collections import namedtuple
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
print(p.x, p.y, p[0])    # field access AND index access; immutable & hashable
```
A tuple with named fields — self-documenting records. (For mutable records with defaults/methods, prefer `@dataclass`, Module 08.)

---

## 7. `heapq` — the priority queue

**Definition.** `heapq` provides a **binary min-heap** on a regular list: the smallest element is always at index 0, with O(log n) push/pop.

```python
import heapq
h = []
heapq.heappush(h, 5)
heapq.heappush(h, 1)
heapq.heappush(h, 3)
print(heapq.heappop(h))     # 1  (always the smallest)
print(heapq.nsmallest(2, [5, 1, 8, 2]))   # [1, 2]
```
- **Max-heap trick:** push negated values (`-x`).
- Use for: Dijkstra, top-K, merge k sorted lists, task scheduling by priority, streaming medians.
- Complexity: push/pop O(log n), peek (`h[0]`) O(1), `heapify(list)` O(n).

---

## 8. `bisect` — binary search on sorted sequences

**Definition.** `bisect` maintains a list in sorted order and finds insertion points via binary search — O(log n) search, O(n) insert (due to the shift).

```python
import bisect
scores = [10, 20, 30, 40]
i = bisect.bisect_left(scores, 25)   # 2 — where 25 would go
bisect.insort(scores, 25)             # inserts keeping sorted → [10,20,25,30,40]
# Grade lookup by thresholds:
grades = "FDCBA"
breakpoints = [60, 70, 80, 90]
def grade(score): return grades[bisect.bisect(breakpoints, score)]
```
Use for: sorted-list membership, range queries, threshold mapping, "insert keeping sorted."

---

## 9. `array` — compact numeric arrays

**Definition.** `array.array` stores numbers in a **contiguous C array of a fixed type** (not Python objects) — far less memory than a list of ints/floats.

```python
from array import array
a = array("i", [1, 2, 3])   # 'i' = signed int; compact storage
```
Use when you have millions of homogeneous numbers and don't need NumPy. For real numeric work, **NumPy** (Module 14) is the answer — vectorized, C-speed, the foundation of the AI stack.

---

## 10. Choosing the right container (the decision table)

| Need | Use | Why |
|------|-----|-----|
| ordered, index access, grow at end | `list` | O(1) index & append |
| fixed record / hashable sequence | `tuple` / `namedtuple` | immutable, hashable |
| key → value lookup | `dict` | O(1) lookup |
| membership / dedup | `set` | O(1) `in` |
| front + back ops / queue | `deque` | O(1) both ends |
| count occurrences | `Counter` | built for it |
| group by key | `defaultdict(list)` | no boilerplate |
| priority / top-K / min-max repeatedly | `heapq` | O(log n) |
| keep sorted + search | `bisect` | O(log n) search |
| millions of numbers | `array` / **NumPy** | compact / vectorized |
| layered config | `ChainMap` | no merge needed |

---

## Summary

- `list` = **dynamic array**: O(1) index/append, **O(n) front-insert and `in`**.
- `tuple` = immutable, **hashable** sequence — fixed records, dict keys.
- `dict`/`set` = **hash tables**: average **O(1)** lookup/insert/membership; keys/elements must be **hashable**; dict preserves insertion order (3.7+).
- **Comprehensions** build containers concisely and faster than append loops; don't overuse.
- `collections`: **`deque`** (O(1) ends), **`Counter`** (counting), **`defaultdict`** (grouping), **`OrderedDict`**, **`ChainMap`**, **`namedtuple`**.
- **`heapq`** = priority queue (O(log n)); **`bisect`** = sorted search (O(log n)); **`array`**/NumPy = compact numeric.
- **Right container = right complexity.** Repeated `in` on a list → use a set; front ops on a list → use a deque.

## Revision notes

1. `list` index/append O(1); `in`/insert(0) O(n).
2. `dict`/`set` O(1) average; hashable keys only; dict keeps insertion order.
3. `{}` is a dict — empty set is `set()`.
4. `deque` for O(1) front ops; `Counter` to count; `defaultdict` to group.
5. `heapq` = min-heap (negate for max); `bisect` for sorted lists.
6. Comprehensions > append loops for building containers.
7. Choose containers by complexity — it's the top "make it faster" interview move.
