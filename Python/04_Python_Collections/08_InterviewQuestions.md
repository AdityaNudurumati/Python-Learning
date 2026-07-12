# Interview Questions — Python Collections

🟢 easy · 🟡 medium · 🔴 hard. Container complexity is one of the *most probed* topics — interviewers use "make it faster" to test whether you reach for the right structure.

---

## Conceptual

**🟢 Q1. What's the difference between a list and a tuple?**
> A list is ordered and mutable (dynamic array); a tuple is ordered and immutable. Tuples are hashable (if their elements are) so they can be dict keys/set members, are slightly smaller/faster, and signal a fixed record. Use a list for variable-length homogeneous data, a tuple for a fixed group of related values.

**🟢 Q2. Why are dict and set lookups O(1)?**
> They're hash tables. The key is hashed to an array index, so lookup jumps directly to the slot without scanning — average O(1) for lookup, insert, delete, and membership. Collisions are resolved by open-addressing probing; worst case is O(n) with pathological hashes.

**🟡 Q3. What's the time complexity of `x in my_list` vs `x in my_set`?**
> List: O(n) — linear scan. Set: O(1) average — hash lookup. Converting a list to a set for repeated membership tests is the classic O(n²)→O(n) optimization.

**🟡 Q4. Why is `list.append` O(1) but `list.insert(0, x)` O(n)?**
> Append writes to the end of the over-allocated array (amortized O(1) thanks to geometric growth). Inserting at the front must shift every existing element one slot right → O(n). Use `deque` for O(1) front operations.

**🟡 Q5. What does "amortized O(1)" mean for append?**
> Most appends are O(1), but occasionally the array is full and must grow — allocate a bigger array and copy all elements (O(n)). Because growth is geometric (~1.125×), those copies are rare enough that the *average* per-append cost is O(1).

**🟡 Q6. Do dicts maintain order? Do sets?**
> Dicts preserve **insertion order** since Python 3.7 (a language guarantee, enabled by the compact-dict layout). Sets are **unordered** — iteration order is unspecified.

**🟢 Q7. What can be a dictionary key?**
> Any **hashable** object — one that's immutable with a stable `__hash__`: numbers, strings, tuples of hashables, frozensets. Lists, dicts, and sets are unhashable and cannot be keys.

**🟡 Q8. When would you use a `deque` over a `list`?**
> When you add/remove at both ends — queues, sliding windows, BFS. `deque` gives O(1) at both ends; a list's front operations are O(n). Trade-off: deque random indexing is O(n).

**🟢 Q9. How do you count occurrences of items?**
> `collections.Counter(iterable)`, then `.most_common(k)`. It's a dict subclass built for counting (missing keys return 0, supports arithmetic).

**🟡 Q10. `defaultdict` vs `dict.setdefault`?**
> Both avoid the "check-then-init" pattern. `defaultdict(factory)` auto-creates a default when a missing key is *accessed* (careful: reads create keys). `setdefault(k, default)` returns the existing value or inserts and returns the default. `defaultdict` is cleaner for repeated grouping/counting.

**🔴 Q11. Explain how a hash table resolves collisions.**
> When two keys map to the same slot, CPython uses open addressing: it probes a deterministic sequence of alternative slots (using a perturbation of the hash) until it finds the key or an empty slot. The table resizes (keeping load factor below ~2/3) so probe chains stay short and operations stay ~O(1).

**🟡 Q12. What is `heapq` and its complexity?**
> A binary min-heap on a list: the smallest element is always at index 0. `heappush`/`heappop` are O(log n), peek is O(1), and `heapify` is O(n). Use it for priority queues, top-K, Dijkstra, merging sorted streams. For a max-heap, negate values.

**🟡 Q13. `sort()` vs `sorted()`?**
> `list.sort()` sorts in place and returns `None`. `sorted(iterable)` returns a new sorted list from any iterable. Both use Timsort (O(n log n), stable, O(n) on nearly-sorted data).

**🔴 Q14. How would you find the top K largest elements efficiently?**
> `heapq.nlargest(k, data)` — O(n log k), better than sorting the whole list (O(n log n)) when k ≪ n. Maintain a min-heap of size k: push each element, pop the smallest when size exceeds k.

**🟡 Q15. Why is a tuple containing a list unhashable?**
> Hashability requires the hash never change. A list inside the tuple can mutate, which would change the tuple's hash, so Python refuses to hash it — `hash(([1], 2))` raises `TypeError`.

---

## Coding

**🟡 Q16. Remove duplicates from a list preserving order.**
```python
def dedup(seq):
    seen = set()
    return [x for x in seq if not (x in seen or seen.add(x))]
# or clearest:
def dedup(seq):
    return list(dict.fromkeys(seq))   # dict preserves order, dedups keys
```

**🟡 Q17. Group a list of words by their length.**
```python
from collections import defaultdict
def group_by_len(words):
    groups = defaultdict(list)
    for w in words:
        groups[len(w)].append(w)
    return dict(groups)
```

**🟡 Q18. First non-repeating character in a string.**
```python
from collections import Counter
def first_unique(s):
    counts = Counter(s)
    for ch in s:                 # insertion order preserved
        if counts[ch] == 1:
            return ch
    return None
```
> O(n) time, O(1) space (bounded alphabet). *Amazon/Google favorite.*

**🟡 Q19. Two Sum in O(n).**
```python
def two_sum(nums, target):
    seen = {}                    # value → index
    for i, x in enumerate(nums):
        if target - x in seen:   # O(1) lookup
            return [seen[target - x], i]
        seen[x] = i
    return None
```
> The dict turns brute-force O(n²) into O(n). *The* canonical container-choice question.

**🔴 Q20. Merge K sorted lists.**
```python
import heapq
def merge_k(lists):
    return list(heapq.merge(*lists))   # or a manual heap of (val, list_idx, elem_idx)
```
> heapq gives O(N log k). *Amazon/Meta.*

**🟡 Q21. Top K frequent elements.**
```python
from collections import Counter
import heapq
def top_k(nums, k):
    return [x for x, _ in Counter(nums).most_common(k)]
```
> Counter + heap. *Meta/Google.*

**🟡 Q22. Valid anagram.**
```python
from collections import Counter
def is_anagram(a, b):
    return Counter(a) == Counter(b)
```

---

## Rapid-fire

| Q | A |
|---|---|
| `x in list` complexity | O(n) |
| `x in set` complexity | O(1) |
| `list.insert(0,x)` | O(n) |
| `deque.appendleft` | O(1) |
| `dict[k]` lookup | O(1) avg |
| empty set literal | `set()` |
| `{}` is | a dict |
| dict keeps order? | yes (3.7+) |
| set keeps order? | no |
| heapq is | min-heap |
| `heapify` complexity | O(n) |
| count items | `Counter` |
| group items | `defaultdict(list)` |
| sort stability | stable (Timsort) |
| top-K efficiently | `heapq.nlargest` |
| dict key must be | hashable |

---

## Practice protocol
Drill Q2, Q3, Q4, Q19 (Two Sum) until instant — the hash-table O(1) insight and "convert list→set/dict to drop a factor of n" is the single most common optimization interviewers look for. Be able to solve Two Sum, Top-K, and group-by from scratch, naming the complexity.
