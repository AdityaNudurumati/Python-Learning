# Coding Exercises — Python Collections

**goal → task → success check.** For each, state the complexity.

---

## Beginner

### B1 — List surgery
Given a list, append, insert at front, remove an element, reverse, and slice the middle third. Note which ops are O(n).
✅ Correct results; you can label each op's complexity.

### B2 — Tuple unpacking
Swap variables, unpack a coordinate, use `first, *rest`.
✅ All work; you know why `(5,)` needs the comma.

### B3 — Dict word count
Count word frequency in a sentence with a plain dict (`get`), then rewrite with `Counter`.
✅ Both agree; Counter version is shorter.

### B4 — Set dedup
Deduplicate a list two ways: `set(...)` (order lost) and `dict.fromkeys(...)` (order kept).
✅ Correct; you can explain the order difference.

### B5 — Set algebra
Given two friend lists, find mutual friends, friends only-you-have, and everyone combined.
✅ Uses `&`, `-`, `|`.

### B6 — Comprehension drills
Build: squares, evens, a dict of `char→count`, and a flattened matrix — all as comprehensions.
✅ Correct; readable.

### B7 — Counter most common
Find the 3 most common characters in a paragraph.
✅ `most_common(3)`.

### B8 — defaultdict grouping
Group a list of `(dept, name)` pairs into `{dept: [names]}`.
✅ `defaultdict(list)`.

### B9 — namedtuple record
Model a `Product(name, price, qty)`; compute total value of a list of products.
✅ Field access, immutable.

### B10 — deque queue
Implement a FIFO queue with `deque`; enqueue 5 items, dequeue 3.
✅ O(1) ops.

---

## Intermediate

### I1 — Two Sum (dict)
Return indices of two numbers summing to target, in O(n).
✅ Single pass, dict lookup.

### I2 — First unique character
Return the first non-repeating character (Counter + order).
✅ O(n).

### I3 — Anagram groups
Group a list of words into anagram clusters (key = sorted letters).
✅ `defaultdict(list)` keyed by `"".join(sorted(w))`.

### I4 — Sliding window max (deque)
Given an array and window size k, return the max of each window using a monotonic deque.
✅ O(n) not O(nk).

### I5 — Top-K frequent
Return the k most frequent elements (Counter + heap).
✅ O(n log k).

### I6 — LRU cache (OrderedDict)
Implement an LRU cache with `get`/`put` using `OrderedDict.move_to_end` + `popitem`.
✅ O(1) ops; evicts least-recently-used.

### I7 — Merge intervals (sort)
Merge overlapping intervals after sorting by start.
✅ O(n log n).

### I8 — Grade histogram (bisect)
Map scores to letter grades via thresholds using `bisect`.
✅ O(log n) per lookup.

### I9 — Priority task scheduler (heapq)
Push (priority, task) tuples; pop in priority order; handle ties by insertion index.
✅ Stable ordering.

### I10 — ChainMap config
Layer CLI args over env over defaults; resolve a setting.
✅ Correct precedence.

---

## Advanced

### A1 — Implement a hash map from scratch
Build a `HashMap` with buckets (open addressing or chaining), `put`/`get`/`delete`, resizing at load factor.
✅ Amortized O(1); handles collisions.

### A2 — Median of a data stream (two heaps)
Maintain a running median with a max-heap (lower half) and min-heap (upper half).
✅ O(log n) insert, O(1) median. *Hard LeetCode.*

### A3 — Implement `Counter.most_common` yourself
Given counts, return the top-k without `most_common` (use a heap).
✅ Correct order and ties.

### A4 — Sorted container
Build a `SortedList` supporting O(log n) search + `add` keeping order (bisect-based).
✅ Correct; discuss the O(n) insert cost.

### A5 — Word ladder graph (BFS with deque + set)
Given a word list, find the shortest transformation sequence (BFS).
✅ Uses deque (queue) + set (visited/dictionary).

---

## Real-world

### R1 — In-memory index
Build an inverted index: `word → set(doc_ids)` from a corpus; support AND/OR queries via set algebra.
✅ Fast query via intersection/union. (Seed of the capstone.)

### R2 — Event de-duplication pipeline
Stream events; drop duplicates seen in the last N (bounded LRU set / deque + set).
✅ O(1) dedup with bounded memory.

### R3 — Leaderboard
Maintain a top-10 leaderboard under a stream of scores using a heap; support "current top 10."
✅ O(log 10) per update.

---

## LeetCode / FAANG (container-centric)

State complexity for each.

1. **Two Sum** — dict. *Universal.*
2. **Group Anagrams** — defaultdict. *Amazon.*
3. **Top K Frequent Elements** — Counter + heap. *Meta.*
4. **LRU Cache** — OrderedDict / dict+doubly-linked list. *Amazon/Google.*
5. **Find Median from Data Stream** — two heaps. *Google.*
6. **Sliding Window Maximum** — monotonic deque. *Amazon.*
7. **Valid Anagram** — Counter. *Meta.*
8. **Subarray Sum Equals K** — prefix sums + dict. *Meta/Google.*
9. **Merge k Sorted Lists** — heapq. *Amazon.*
10. **First Unique Character** — Counter. *Amazon.*

---

## Self-grading

- **State complexity** for every solution — that's half the exercise.
- Test empty input, single element, all-duplicates, and large inputs.
- For each, ask: "did I pick the container that makes the hot operation O(1)/O(log n)?"
- For the LRU cache and median-stream, verify correctness under many operations.

**Mastery bar for Module 04:** solve Two Sum, Group Anagrams, Top-K, and LRU Cache from scratch, naming every complexity, and recite the full complexity table (`07_CheatSheet.md`) from memory.
