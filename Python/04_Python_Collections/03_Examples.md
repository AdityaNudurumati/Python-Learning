# Examples — Python Collections

Type each; predict output first. Outputs as comments.

---

## 1. list basics + the O(n) traps

```python
nums = [3, 1, 4, 1, 5, 9]
print(nums[0], nums[-1])       # 3 9
nums.append(2)                 # O(1) end
nums.insert(0, 0)              # O(n) — shifts everything
print(4 in nums)               # O(n) linear scan → True
nums.sort()                    # O(n log n) in place
print(sorted(nums, reverse=True))  # new list, descending
print(nums[1:4])               # slice → new list
print(nums[::-1])              # reversed copy
```

## 2. list vs tuple

```python
lst = [1, 2, 3]
lst[0] = 99                    # OK — mutable
tpl = (1, 2, 3)
# tpl[0] = 99                  # TypeError — immutable
print(hash(tpl))               # works (hashable)
# print(hash(lst))             # TypeError: unhashable

single = (5,)                  # trailing comma needed!
not_a_tuple = (5)              # this is just int 5
print(type(single), type(not_a_tuple))   # tuple, int

x, y, z = tpl                  # unpacking
first, *rest = [1, 2, 3, 4]    # first=1, rest=[2,3,4]
print(first, rest)
```

## 3. dict essentials

```python
user = {"name": "Ada", "age": 36}
user["email"] = "ada@x.io"          # insert  O(1)
print(user.get("phone", "none"))     # safe    → none
print("name" in user)                # O(1)    → True
del user["age"]
for k, v in user.items():
    print(k, v)                      # insertion order preserved

# merge
a, b = {"x": 1}, {"y": 2}
print({**a, **b})                    # {'x':1, 'y':2}
print(a | b)                         # {'x':1, 'y':2} (3.9+)

# setdefault vs get
d = {}
d.setdefault("list", []).append(1)   # creates and returns []
print(d)                             # {'list': [1]}
```

## 4. set operations

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
print(a & b)     # {3, 4}      intersection
print(a | b)     # {1,2,3,4,5,6} union
print(a - b)     # {1, 2}      difference
print(a ^ b)     # {1,2,5,6}   symmetric difference
print(3 in a)    # O(1) True

# dedup a list preserving no order
print(set([1, 1, 2, 3, 3]))          # {1, 2, 3}
# dedup preserving order:
seen, out = set(), []
for x in [3, 1, 3, 2, 1]:
    if x not in seen:
        seen.add(x); out.append(x)
print(out)                           # [3, 1, 2]

empty = set()                        # NOT {} (that's a dict)
```

## 5. The membership speed difference (feel it)

```python
import timeit
big_list = list(range(100_000))
big_set = set(big_list)
# looking up a missing element:
t_list = timeit.timeit("99999 in big_list", globals=globals(), number=1000)
t_set  = timeit.timeit("99999 in big_set",  globals=globals(), number=1000)
print(f"list: {t_list:.4f}s   set: {t_set:.6f}s")   # set is ~1000x+ faster
```

## 6. Comprehensions (all four)

```python
squares = [x*x for x in range(6)]                  # [0,1,4,9,16,25]
evens   = [x for x in range(10) if x % 2 == 0]     # [0,2,4,6,8]
signs   = [("+" if x > 0 else "-") for x in (-1, 2)]  # ['-', '+']

names = ["ann", "bob"]
lengths = {n: len(n) for n in names}               # {'ann':3,'bob':3}
uniq    = {x % 3 for x in range(10)}               # {0,1,2}
gen     = (x*x for x in range(6))                  # lazy generator

matrix = [[1, 2], [3, 4]]
flat = [v for row in matrix for v in row]          # [1,2,3,4]  (outer loop first)
transpose = [[row[i] for row in matrix] for i in range(2)]  # [[1,3],[2,4]]
```

## 7. collections.deque

```python
from collections import deque
dq = deque([1, 2, 3])
dq.appendleft(0)     # O(1) front
dq.append(4)         # O(1) end
dq.popleft()         # 0   O(1)
dq.pop()             # 4   O(1)
print(dq)            # deque([1, 2, 3])

# fixed-size sliding window (auto-drops old items)
window = deque(maxlen=3)
for x in [1, 2, 3, 4, 5]:
    window.append(x)
print(window)        # deque([3, 4, 5], maxlen=3)
```

## 8. collections.Counter

```python
from collections import Counter
c = Counter("mississippi")
print(c)                    # Counter({'i':4,'s':4,'p':2,'m':1})
print(c.most_common(2))     # [('i',4),('s',4)]
print(c["z"])               # 0 (missing → 0, no KeyError)

words = "the cat sat on the mat".split()
print(Counter(words)["the"])  # 2

# arithmetic
print(Counter("aab") + Counter("abc"))   # Counter({'a':3,'b':2,'c':1})
```

## 9. collections.defaultdict

```python
from collections import defaultdict

# group words by first letter
groups = defaultdict(list)
for w in ["apple", "avocado", "banana", "cherry"]:
    groups[w[0]].append(w)
print(dict(groups))   # {'a':['apple','avocado'],'b':['banana'],'c':['cherry']}

# count (int factory starts at 0)
counts = defaultdict(int)
for ch in "hello":
    counts[ch] += 1
print(dict(counts))   # {'h':1,'e':1,'l':2,'o':1}

# graph adjacency list
graph = defaultdict(set)
for a, b in [("A", "B"), ("A", "C"), ("B", "C")]:
    graph[a].add(b)
print(dict(graph))    # {'A':{'B','C'},'B':{'C'}}
```

## 10. namedtuple, ChainMap, OrderedDict

```python
from collections import namedtuple, ChainMap, OrderedDict

Point = namedtuple("Point", "x y")
p = Point(3, 4)
print(p.x, p[1], p._asdict())      # 3 4 {'x':3,'y':4}
print(p._replace(x=99))            # Point(x=99, y=4) — returns a NEW one

defaults = {"color": "black", "size": "M"}
overrides = {"size": "L"}
cfg = ChainMap(overrides, defaults)
print(cfg["size"], cfg["color"])   # L black (overrides win)

od = OrderedDict.fromkeys("abc")
od.move_to_end("a")
print(list(od))                    # ['b', 'c', 'a']
```

## 11. heapq (priority queue)

```python
import heapq
h = []
for x in [5, 1, 8, 3, 2]:
    heapq.heappush(h, x)
print(heapq.heappop(h))            # 1 (smallest first)
print(heapq.nsmallest(3, [5,1,8,3,2]))   # [1,2,3]
print(heapq.nlargest(2,  [5,1,8,3,2]))   # [8,5]

# max-heap via negation
maxh = []
for x in [5, 1, 8]:
    heapq.heappush(maxh, -x)
print(-heapq.heappop(maxh))        # 8

# heap of (priority, task)
tasks = []
heapq.heappush(tasks, (2, "email"))
heapq.heappush(tasks, (1, "urgent"))
print(heapq.heappop(tasks))        # (1, 'urgent')
```

## 12. bisect (sorted search)

```python
import bisect
data = [10, 20, 30, 40, 50]
print(bisect.bisect_left(data, 30))    # 2
print(bisect.bisect_right(data, 30))   # 3
bisect.insort(data, 25)
print(data)                            # [10,20,25,30,40,50]

# grade lookup by thresholds
grades = "FDCBA"
cuts = [60, 70, 80, 90]
def grade(s): return grades[bisect.bisect(cuts, s)]
print(grade(85), grade(59), grade(100))   # B F A
```

## 13. array (compact numeric)

```python
from array import array
import sys
a = array("i", range(1000))            # C ints
lst = list(range(1000))                 # Python int objects
print(sys.getsizeof(a), sys.getsizeof(lst))   # array much smaller
```

## 14. Nested collections (real-world shape)

```python
# a mini "database": list of dicts
users = [
    {"name": "Ada", "roles": {"admin", "dev"}},
    {"name": "Bob", "roles": {"dev"}},
]
admins = [u["name"] for u in users if "admin" in u["roles"]]
print(admins)                          # ['Ada']

# dict of lists (index)
by_role = defaultdict(list)
for u in users:
    for r in u["roles"]:
        by_role[r].append(u["name"])
print(dict(by_role))
```

---

## Predict-then-run challenge

```python
print({} == set())                     # False (dict vs set)
print(len({1, 1, 2, 2, 3}))            # 3 (dedup)
print([x for x in range(5)][::-1])     # [4,3,2,1,0]
d = dict.fromkeys("abc", 0); d["a"] += 1
print(d)                               # {'a':1,'b':0,'c':0}
from collections import Counter
print(Counter("aaabb").most_common(1)) # [('a', 3)]
print(sorted({3:1, 1:2, 2:3}))         # [1, 2, 3] (sorts KEYS)
t = ([1, 2], 3)                        # tuple with a LIST inside
t[0].append(9); print(t)               # ([1,2,9], 3) — inner list is mutable!
# print(hash(t))                       # TypeError — unhashable (contains a list)
```
The last one is a favorite: a tuple is immutable at the *top level*, but if it contains a mutable object, that object can still change — and the tuple becomes unhashable.
