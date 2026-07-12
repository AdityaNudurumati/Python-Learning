# Common Mistakes — Python Collections

What it looks like, why, and the fix.

---

## 1. Using a list where a set belongs (O(n²) blowup)

```python
seen = []
for x in data:
    if x not in seen:      # ❌ O(n) each time → O(n²) total
        seen.append(x)
```
**Fix:** use a set for membership — O(1):
```python
seen = set()
for x in data:
    if x not in seen:      # O(1)
        seen.add(x)
```
This single change turns a timeout into a pass on large inputs. The #1 "make it faster" fix.

---

## 2. `{}` is a dict, not a set

```python
s = {}             # ❌ this is an empty DICT
s.add(1)           # AttributeError: 'dict' object has no attribute 'add'
```
**Fix:** `s = set()` for an empty set.

---

## 3. Front operations on a list

```python
queue = []
queue.append(x)
first = queue.pop(0)      # ❌ O(n) — shifts everything each time → O(n²) queue
```
**Fix:** `from collections import deque`; `queue.popleft()` is O(1).

---

## 4. Mutating a collection while iterating it

```python
d = {"a": 1, "b": 2, "c": 3}
for k in d:
    if d[k] < 2:
        del d[k]           # ❌ RuntimeError: dict changed size during iteration
```
**Fix:** iterate a snapshot: `for k in list(d):` — or build a new dict via comprehension.

---

## 5. Mutable default argument (again, with containers)

```python
def add(item, bucket={}):   # ❌ shared dict across calls
    bucket[item] = True
    return bucket
```
**Fix:** `bucket=None`; create inside. (Module 03.)

---

## 6. `dict.get` with a mutable default creates it every call

```python
groups.get(key, []).append(x)    # ❌ appends to a throwaway list; nothing stored!
```
**Why:** `get` returns a *new* `[]` that isn't stored back in the dict.
**Fix:** `groups.setdefault(key, []).append(x)` or a `defaultdict(list)`.

---

## 7. `defaultdict` silently creates keys on read

```python
from collections import defaultdict
d = defaultdict(int)
if d["missing"] == 0:    # ❌ this READ just CREATED the key "missing"!
    ...
print(dict(d))           # {'missing': 0}
```
**Why:** accessing a missing key triggers the factory and inserts it.
**Fix:** use `k in d` to test membership without creating; or `d.get(k, 0)`.

---

## 8. Shared inner references from `*`

```python
grid = [[0] * 3] * 3
grid[0][0] = 1
print(grid)              # [[1,0,0],[1,0,0],[1,0,0]] — all rows are the SAME list!
```
**Fix:** `grid = [[0]*3 for _ in range(3)]` (independent inner lists). (Module 01.)

---

## 9. Assuming set/dict iteration order (sets)

```python
for x in {3, 1, 2}:      # order is NOT sorted and NOT guaranteed for sets
    ...
```
**Why:** sets are unordered (hash order). Dicts DO preserve insertion order (3.7+), but sets do not.
**Fix:** `sorted(s)` if you need a defined order.

---

## 10. Unhashable keys / elements

```python
d = {}
d[[1, 2]] = "x"          # ❌ TypeError: unhashable type: 'list'
seen = set()
seen.add({1, 2})         # ❌ can't add a set to a set
```
**Fix:** use immutable keys — `tuple(...)` instead of list, `frozenset(...)` instead of set.

---

## 11. Tuple-with-mutable-inside surprises

```python
t = ([1, 2], 3)
t[0].append(9)           # works — inner list is mutable
print(t)                 # ([1, 2, 9], 3)
# hash(t)                # ❌ TypeError — tuple containing a list is unhashable
```
**Why:** immutability is shallow. A tuple with a mutable element is neither fully immutable nor hashable.
**Fix:** keep tuples' contents immutable if you need hashability.

---

## 12. Modifying a list you're building with a comprehension's side effects

```python
result = [expensive(x) for x in data if expensive(x) > 0]   # ❌ calls expensive TWICE
```
**Fix:** compute once — use a walrus or a helper generator:
```python
result = [y for x in data if (y := expensive(x)) > 0]        # ✅ once
```

---

## 13. `sorted()` vs `.sort()` confusion

```python
new = my_list.sort()     # ❌ .sort() sorts IN PLACE and returns None!
print(new)               # None
```
**Fix:** `my_list.sort()` (in place, returns None) OR `new = sorted(my_list)` (returns a new list). Same for `reverse()` vs `reversed()`.

---

## 14. `heapq` is a min-heap; forgetting to negate for max

```python
import heapq
h = [5, 1, 8]; heapq.heapify(h)
print(heapq.heappop(h))   # 1 — smallest, not largest!
```
**Fix:** for a max-heap, push `-x` and negate on pop; or use `heapq.nlargest`.

---

## 15. Copying a nested structure shallowly

```python
import copy
original = {"list": [1, 2]}
shallow = original.copy()
shallow["list"].append(3)
print(original["list"])   # [1, 2, 3] — shared inner list!
```
**Fix:** `copy.deepcopy(original)` when you need full independence. (Module 01.)

---

## Debugging checklist

1. Slow on large input? → is `in` on a list? convert to set/dict.
2. O(n²) queue? → front ops on a list; use `deque`.
3. `RuntimeError: changed size during iteration`? → iterate `list(d)`.
4. Phantom keys appearing? → `defaultdict` created them on read.
5. `.sort()` returned None? → it's in-place; use `sorted()` for a new list.
6. `TypeError: unhashable`? → mutable key/element; use tuple/frozenset.
7. All rows/inner lists identical? → `[[..]]*n` shared reference.
8. Wrong extreme from heap? → it's a min-heap; negate for max.

## Root cause

Container mistakes come from two roots: **not knowing the complexity** (list `in`/front-ops are O(n)) and **not respecting hashability/mutability** (from Module 01). Internalize the complexity table (`07_CheatSheet.md`) and the hash-table model (`04_Internals.md`), and these stop being surprises.
