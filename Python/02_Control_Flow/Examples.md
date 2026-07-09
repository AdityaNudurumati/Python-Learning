# Examples — Control Flow

Type each. Predict output first. Outputs shown as comments.

---

## 1. if / elif / else

```python
score = 82
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"
print(grade)              # B

# Guard-clause style (flat is better than nested)
def process(user):
    if user is None:
        return "no user"
    if not user.get("active"):
        return "inactive"
    return f"processing {user['name']}"
```

## 2. Truthiness in conditions

```python
for value in [0, 1, "", "x", [], [0], None, {}, {"a": 1}]:
    print(f"{value!r:>10} -> {'truthy' if value else 'falsy'}")
# 0 falsy, 1 truthy, '' falsy, 'x' truthy, [] falsy, [0] truthy,
# None falsy, {} falsy, {'a': 1} truthy
```

## 3. Ternary expression

```python
n = 7
parity = "even" if n % 2 == 0 else "odd"
print(parity)             # odd

sign = lambda x: "+" if x > 0 else "-" if x < 0 else "0"
print([sign(x) for x in (-3, 0, 5)])   # ['-', '0', '+']
```

## 4. for over different iterables

```python
for ch in "abc":
    print(ch, end=" ")    # a b c
print()

for k, v in {"x": 1, "y": 2}.items():
    print(k, v)           # x 1 / y 2

for i in range(2, 10, 2):
    print(i, end=" ")     # 2 4 6 8
print()
```

## 5. enumerate and zip (the idioms)

```python
names = ["alice", "bob", "carol"]

# ❌ C-style
for i in range(len(names)):
    print(i, names[i])

# ✅ Pythonic
for i, name in enumerate(names, start=1):
    print(i, name)        # 1 alice / 2 bob / 3 carol

scores = [90, 85, 88]
for name, score in zip(names, scores):
    print(f"{name}: {score}")   # parallel iteration

# zip stops at the shortest; strict=True (3.10+) errors on length mismatch
list(zip([1, 2, 3], ["a", "b"]))          # [(1, 'a'), (2, 'b')]
# list(zip([1,2,3], ["a","b"], strict=True))  # ValueError
```

## 6. reversed, sorted, and unpacking in loops

```python
for x in reversed(range(5)):
    print(x, end=" ")     # 4 3 2 1 0
print()

pairs = [(3, "c"), (1, "a"), (2, "b")]
for num, letter in sorted(pairs):        # sorts by first element
    print(num, letter)   # 1 a / 2 b / 3 c
```

## 7. while loops

```python
# Countdown
n = 3
while n > 0:
    print(n, end=" ")
    n -= 1                # ← the crucial update; without it, infinite loop
print("liftoff")          # 3 2 1 liftoff

# Retry with a cap
import random
attempts, MAX = 0, 5
while attempts < MAX:
    attempts += 1
    if random.random() > 0.7:     # pretend success
        print(f"success on attempt {attempts}")
        break
else:
    print("gave up after max retries")   # while-else: ran without break
```

## 8. break / continue / pass

```python
total = 0
for x in [4, -1, 7, None, 2, 999]:
    if x is None:
        continue          # skip
    if x == 999:
        break             # stop
    total += x
print(total)              # 4 + (-1) + 7 + 2 = 12

def not_implemented_yet():
    pass                  # placeholder, no-op
```

## 9. Loop else — search without a flag

```python
def find(seq, target):
    for i, x in enumerate(seq):
        if x == target:
            print(f"found {target} at index {i}")
            break
    else:
        print(f"{target} not present")

find([10, 20, 30], 20)    # found 20 at index 1
find([10, 20, 30], 99)    # 99 not present
```

## 10. Nested loops — a multiplication grid

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i*j:2}", end=" ")
    print()
#  1  2  3
#  2  4  6
#  3  6  9

# Breaking out of nested loops cleanly with return
def first_negative_cell(grid):
    for r, row in enumerate(grid):
        for c, val in enumerate(row):
            if val < 0:
                return (r, c)
    return None

print(first_negative_cell([[1, 2], [3, -4]]))   # (1, 1)
```

## 11. match / case — command parser

```python
def handle(command: str) -> str:
    match command.split():
        case ["go", direction]:
            return f"moving {direction}"
        case ["take", *items]:
            return f"taking {items}"
        case ["quit" | "exit" | "q"]:
            return "goodbye"
        case []:
            return "say something"
        case _:
            return "unknown command"

print(handle("go north"))        # moving north
print(handle("take sword shield"))  # taking ['sword', 'shield']
print(handle("exit"))            # goodbye
print(handle("dance"))           # unknown command
```

## 12. match — destructuring dicts and guards

```python
def handle_event(event: dict) -> str:
    match event:
        case {"type": "click", "x": x, "y": y}:
            return f"click at ({x}, {y})"
        case {"type": "key", "code": code} if code < 32:
            return f"control key {code}"
        case {"type": "key", "code": code}:
            return f"key {chr(code)}"
        case {"type": t}:
            return f"unhandled event type {t}"
        case _:
            return "malformed event"

print(handle_event({"type": "click", "x": 10, "y": 20}))  # click at (10, 20)
print(handle_event({"type": "key", "code": 65}))           # key A
print(handle_event({"type": "key", "code": 9}))            # control key 9
```

## 13. match — class patterns (with a dataclass preview)

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

def describe(p: Point) -> str:
    match p:
        case Point(x=0, y=0):
            return "origin"
        case Point(x=0, y=y):
            return f"on Y-axis at {y}"
        case Point(x=x, y=0):
            return f"on X-axis at {x}"
        case Point(x=x, y=y) if x == y:
            return "on the diagonal"
        case Point():
            return "somewhere else"

print(describe(Point(0, 0)))   # origin
print(describe(Point(0, 5)))   # on Y-axis at 5
print(describe(Point(3, 3)))   # on the diagonal
```

## 14. Performance idioms

```python
data = list(range(1_000_000))

# built-ins loop in C — prefer them
print(sum(data))                       # fast
print(any(x < 0 for x in data))        # short-circuits at first True
print(all(x >= 0 for x in data))       # short-circuits at first False
print(max(data), min(data))

# comprehension vs manual loop (comprehension is faster & clearer)
squares = [x * x for x in range(10)]   # ✅
# vs
squares = []
for x in range(10):
    squares.append(x * x)              # works, but more code
```

## 15. The classic pitfall — mutating a list while iterating

```python
nums = [1, 2, 3, 4, 5, 6]
# ❌ removing during iteration skips elements / corrupts indices
for x in nums:
    if x % 2 == 0:
        nums.remove(x)
print(nums)          # [1, 3, 5]?? actually [1, 3, 5] here but FRAGILE/buggy in general

# ✅ iterate a copy, or build a new list
nums = [1, 2, 3, 4, 5, 6]
nums = [x for x in nums if x % 2 != 0]
print(nums)          # [1, 3, 5]  — correct and clear
```

---

## Predict-then-run challenge

```python
for i in range(3):
    for j in range(3):
        if j == 1: break
        print(i, j)
# → 0 0 / 1 0 / 2 0   (inner breaks at j==1 each time)

x = 5
while x:                 # truthiness: loops while x != 0
    print(x, end=" ")
    x -= 1               # 5 4 3 2 1

print([i for i in range(10) if i % 3 == 0])   # [0, 3, 6, 9]

for n in range(2, 10):
    for d in range(2, n):
        if n % d == 0:
            break
    else:
        print(n, end=" ")   # primes: 2 3 5 7
```
