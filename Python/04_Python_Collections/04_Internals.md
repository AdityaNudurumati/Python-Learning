# Internals — Python Collections

The data structures under the containers. Understanding these makes complexity *obvious* rather than memorized, and answers the interview classic "why is dict lookup O(1)?"

---

## 1. `list` = dynamic array with over-allocation

A CPython list is a C struct holding a pointer to an array of `PyObject*` pointers, a `length`, and an `allocated` capacity:

```
   PyListObject
     ├─ ob_item ──▶ [ptr][ptr][ptr][ ][ ][ ]   ← array of pointers (capacity 6)
     ├─ ob_size  = 3     (length: how many used)
     └─ allocated = 6    (capacity: how many slots)
```

### Amortized O(1) append via growth
When you `append` and the array is full, CPython allocates a **bigger** array (growth factor ~1.125, i.e. `new = old + old/8 + …`), copies the pointers over, and frees the old one. Because growth is geometric, the *average* cost per append is O(1) even though occasional appends trigger an O(n) copy.

```python
import sys
lst = []
prev = -1
for i in range(20):
    size = sys.getsizeof(lst)
    if size != prev:
        print(f"len={len(lst):2}  bytes={size}")   # jumps happen at grow points
        prev = size
    lst.append(i)
```
You'll see the size jump in steps, not every append — proof of over-allocation.

### Why front operations are O(n)
`insert(0, x)` and `pop(0)` must shift every existing pointer one slot. n elements → n moves → **O(n)**. This is why `deque` exists.

### Why `x in list` is O(n)
No index on values — it scans and compares each element until a match. Repeated membership → convert to a `set`.

---

## 2. `dict` and `set` = hash tables

### The core idea
A hash table stores entries in an array of "slots." To store key `k`:
1. Compute `hash(k)` → a large integer.
2. Map it to a slot: `index = hash(k) & (table_size - 1)` (table size is a power of two).
3. Store the entry there. On lookup, recompute the hash, jump to the slot, compare keys.

Jumping directly to the slot is **O(1)** — no scanning. That's the whole magic.

```
   "name" ─hash()→ 8f3a91c2 ─& mask→ slot 5
   table:  [ _ ][ _ ][ _ ][ _ ][ _ ][ ("name","Ada") ][ _ ]...
                                          ▲ direct jump, no scan
```

### Collisions and probing
Two keys can map to the same slot (a **collision**). CPython uses **open addressing**: it probes other slots via a perturbation sequence until it finds the key or an empty slot. With a good hash and a load factor kept < 2/3 (the table resizes when too full), collisions stay rare and operations stay ~O(1). **Adversarial or terrible hashes** degrade to O(n) — the theoretical worst case.

```python
# equal objects MUST have equal hashes, or dict/set break:
print(hash(1) == hash(1.0))     # True — 1 and 1.0 compare equal, hash equal
d = {1: "a"}; d[1.0] = "b"
print(d)                        # {1: 'b'} — 1 and 1.0 are the "same" key!
```

### The compact dict (CPython 3.6+, PEP 509 era)
Modern dicts split storage into two arrays:
```
   indices:  [ _ ][ 1 ][ _ ][ 0 ][ 2 ]        ← sparse hash table (just indices)
   entries:  [ (hash,key,val) ,               ← DENSE, insertion-ordered array
               (hash,key,val) ,
               (hash,key,val) ]
```
The **entries array is dense and in insertion order**, so iteration is order-preserving *for free* — this is why dicts preserve insertion order since 3.7 (a language guarantee) and use ~20–25% less memory than the old design.

### `set` is the same machinery, values omitted
A set is essentially a dict with keys and no values. Same O(1) membership, same hashability requirement, but **unordered** (sets did not adopt the insertion-order guarantee).

### Hashability requirement
Only **hashable** (immutable, with stable `__hash__`) objects can be keys/elements. Lists/dicts/sets are unhashable. A tuple is hashable *only if all its elements are*:
```python
hash((1, 2))          # ok
# hash((1, [2]))      # TypeError — contains a list
```
Custom objects are hashable by default (by id); override `__hash__` and `__eq__` together if you define value equality (Module 05).

---

## 3. `deque` = doubly-linked list of blocks

`collections.deque` is implemented as a doubly-linked list of fixed-size arrays ("blocks"):
```
   [block]⇄[block]⇄[block]      each block holds ~64 items
    ▲ front                ▲ back
```
- `appendleft`/`popleft`/`append`/`pop` are all **O(1)** — just adjust a block/pointer.
- **Random access `dq[i]` is O(n)** — it walks blocks (unlike list's O(1) index). Trade-off: fast ends, slow middle.

---

## 4. Why `sort()` is fast: Timsort

`list.sort()` and `sorted()` use **Timsort** — a hybrid of merge sort and insertion sort invented for Python by Tim Peters. It's:
- **O(n log n)** worst case, **O(n)** on already-sorted or nearly-sorted data (detects existing runs).
- **Stable** (equal elements keep their relative order) — important for multi-key sorts.
- Adopted by Java, Android, V8, Rust, Swift — Python's most exported algorithm.

```python
# stable sort → sort by secondary key first, then primary
data = [("b", 2), ("a", 2), ("a", 1)]
data.sort(key=lambda t: t[0])     # by letter
data.sort(key=lambda t: t[1])     # by number; ties keep letter order
print(data)                        # [('a',1),('a',2),('b',2)]
```

---

## 5. `heapq` = array-backed binary heap

A binary heap is a complete binary tree stored in a flat array where `parent(i) = (i-1)//2`, `children = 2i+1, 2i+2`, and every parent ≤ its children (min-heap):
```
   array:  [1, 3, 2, 7, 4, 5]
   tree:        1
               / \
              3   2
             /\   /
            7  4 5
```
- `heappush`/`heappop` fix the heap property by "sifting" up/down → **O(log n)**.
- `h[0]` (min) is **O(1)**; `heapify` an existing list is **O(n)** (not n log n — a classic gotcha).

---

## 6. `bisect` = binary search

`bisect` runs binary search over a sorted list: repeatedly halve the search range → **O(log n)** to find the insertion point. But `insort` then inserts, which shifts elements → **O(n)** overall for the insert. Use it for search-heavy, insert-light sorted data; for both heavy, consider a tree or `SortedList` (the `sortedcontainers` package).

---

## 7. Memory: containers aren't free

```python
import sys
print(sys.getsizeof([]))        # ~56 bytes (empty list overhead)
print(sys.getsizeof({}))        # ~64 bytes (empty dict)
print(sys.getsizeof(set()))     # ~216 bytes (sets pre-allocate more)
print(sys.getsizeof(()))        # ~40 bytes (empty tuple, smallest)
print(sys.getsizeof((1, 2, 3))) # smaller than the equivalent list
```
Each container has overhead, and each *element* is a pointer to a full heap object. This is why a list of a million ints is far larger than a NumPy array of a million ints (which packs raw C values). For big numeric data → `array`/NumPy (Module 14).

---

## 8. Views are live (dict keys/values/items)

```python
d = {"a": 1, "b": 2}
keys = d.keys()          # a VIEW, not a copy
d["c"] = 3
print(list(keys))        # ['a', 'b', 'c'] — reflects the change!
```
`.keys()/.values()/.items()` return dynamic **views** backed by the dict — memory-efficient, but they change as the dict changes (and you can't mutate the dict while iterating a view → `RuntimeError`).

---

## Summary

- `list` = **dynamic array** of pointers; **over-allocation** → amortized O(1) append; front ops & `in` are O(n).
- `dict`/`set` = **hash tables**: `hash → slot`, direct jump = O(1); collisions handled by open-addressing probing; degrade to O(n) only with pathological hashes.
- The **compact dict** stores entries in a dense insertion-ordered array → order preservation for free (3.7+ guarantee) + less memory.
- Equal objects must hash equal; only hashable (immutable) objects can be keys/elements.
- `deque` = linked blocks → O(1) ends, O(n) random access.
- `sort()` = **Timsort** (O(n log n), O(n) on sorted data, stable).
- `heapq` = array binary heap (push/pop O(log n), peek O(1), heapify O(n)).
- `bisect` = binary search (O(log n) find, O(n) insert).
- Containers and elements have real memory overhead → NumPy for big numeric data.

## Revision notes

1. Amortized O(1) append = geometric over-allocation + occasional copy.
2. dict/set O(1) because `hash(key)` jumps straight to a slot; worst case O(n).
3. Compact dict → insertion order is guaranteed (3.7+) and free.
4. Hashable = immutable + stable `__hash__`; equal ⇒ equal hashes.
5. deque O(1) ends, O(n) index; list is the opposite for the middle.
6. Timsort is stable and O(n) on nearly-sorted input.
7. heapify is O(n); dict views are live.
