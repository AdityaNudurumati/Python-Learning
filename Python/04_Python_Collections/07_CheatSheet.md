# Cheat Sheet — Python Collections

---

## ⭐ THE COMPLEXITY TABLE (memorize — most-tested content)

| Operation | list | deque | dict | set | Notes |
|-----------|------|-------|------|-----|-------|
| index `x[i]` | O(1) | O(n) | — | — | deque is slow in middle |
| `x[i]=v` | O(1) | O(n) | — | — | |
| append / push end | O(1)* | O(1) | — | — | *amortized |
| pop end | O(1) | O(1) | — | — | |
| insert/pop **front** | **O(n)** | **O(1)** | — | — | use deque for queues |
| `x in c` (membership) | **O(n)** | O(n) | **O(1)** | **O(1)** | set/dict win big |
| lookup by key `d[k]` | — | — | O(1) | — | |
| insert/delete key | — | — | O(1) | O(1) | |
| `len` | O(1) | O(1) | O(1) | O(1) | |
| iterate | O(n) | O(n) | O(n) | O(n) | |
| sort | O(n log n) | — | — | — | Timsort, stable |

`heapq`: push/pop O(log n), peek `h[0]` O(1), `heapify` **O(n)**.
`bisect`: search O(log n), `insort` O(n).

## Core containers
```python
list  = [1, 2, 3]          # ordered, mutable, dynamic array
tuple = (1, 2, 3)          # ordered, immutable, hashable
dict  = {"k": "v"}          # key→value, hash table, O(1), insertion-ordered
set   = {1, 2, 3}           # unique, hash table, O(1) membership, UNordered
frozenset({1, 2})           # immutable, hashable set
set()                       # empty set   ({} is an empty DICT!)
```

## dict ops
```python
d.get(k, default)      d.setdefault(k, [])     d.pop(k, default)
d.keys() d.values() d.items()   # live VIEWS
d.update(other)   {**a, **b}   a | b   a |= b
for k, v in d.items(): ...      # insertion order
```

## set ops
```python
a & b   # intersection      a | b   # union
a - b   # difference        a ^ b   # symmetric difference
a <= b  # subset            a.add(x) a.discard(x)
```

## Comprehensions
```python
[f(x) for x in it if cond]          # list
{f(x) for x in it}                  # set
{k: v for k, v in pairs}            # dict
(f(x) for x in it)                  # generator (lazy)
[y for row in grid for y in row]    # flatten (outer loop first)
```

## collections
```python
from collections import deque, Counter, defaultdict, OrderedDict, ChainMap, namedtuple

deque([...], maxlen=n)     # O(1) both ends; .appendleft .popleft
Counter(iterable)          # .most_common(k); +,- arithmetic; missing→0
defaultdict(list)          # groups[k].append(x) — auto-init; int→0, set→set()
OrderedDict                # .move_to_end(k); order-sensitive ==
ChainMap(over, defaults)   # layered lookup, no merge
Point = namedtuple("Point","x y")   # p.x, p[0], p._asdict(), p._replace()
```

## heapq (min-heap)
```python
import heapq
heapq.heappush(h, x);  heapq.heappop(h)      # O(log n)
h[0]                                          # min, O(1)
heapq.heapify(lst)                            # O(n)
heapq.nlargest(k, it);  heapq.nsmallest(k, it)
# max-heap: push -x, negate on pop
# priority queue: push (priority, item) tuples
```

## bisect (sorted list)
```python
import bisect
bisect.bisect_left(a, x) / bisect_right(a, x)   # O(log n) index
bisect.insort(a, x)                              # insert keeping sorted (O(n))
```

## Choose the container
```
membership/dedup → set        count → Counter
key lookup       → dict       group → defaultdict(list)
queue/both ends  → deque      top-K / priority → heapq
sorted search    → bisect     record → namedtuple/dataclass
big numbers      → array/NumPy
```

## Gotchas
- `{}` = dict, empty set = `set()`.
- list `in` and front-ops = O(n) → set / deque.
- `defaultdict` creates keys on READ; `x in d` to test safely.
- `.sort()` returns None (in place); `sorted()` returns new.
- heapq is a MIN-heap (negate for max); `heapify` is O(n).
- tuple immutability is shallow; tuple-with-list is unhashable.
- Don't mutate a collection while iterating it — use `list(d)`.
- dict/set need HASHABLE keys/elements.

## 30-second interview answer — "why is dict lookup O(1)?"
> "A dict is a hash table. It computes `hash(key)`, masks it to an array index, and jumps directly to that slot — no scanning — so lookup, insert, and membership are average O(1). Collisions are resolved by open-addressing probing, and the table resizes to keep the load factor low. The worst case is O(n) only with pathologically colliding hashes. CPython's compact-dict layout also keeps entries in a dense insertion-ordered array, which is why dicts preserve insertion order since 3.7."
