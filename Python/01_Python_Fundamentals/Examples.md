# Examples — Python Fundamentals

Type every snippet into a REPL or file. **Predict the output before you run it** — that prediction is where learning happens. Outputs shown as comments.

---

## 1. Names bind to objects (the core demo)

```python
a = [1, 2, 3]
b = a                 # b points to the SAME object as a
print(a is b)         # True
b.append(4)
print(a)              # [1, 2, 3, 4]   ← surprised? reread Theory §1 & §10
print(b)              # [1, 2, 3, 4]

# To get independence, copy:
c = a.copy()          # or a[:]  or list(a)
c.append(99)
print(a)              # [1, 2, 3, 4]      unchanged
print(c)              # [1, 2, 3, 4, 99]
```

## 2. `id()` and identity

```python
x = 1000
y = 1000
print(id(x), id(y))   # two different ids (1000 not cached)
print(x is y)         # False (usually)
print(x == y)         # True  (same value)

n = None
print(n is None)      # True  — the correct use of `is`
```

## 3. The small-int / string cache

```python
a = 256; b = 256
print(a is b)         # True  — cached (-5..256)
a = 257; b = 257
print(a is b)         # False (usually) — not cached

s1 = "hello"; s2 = "hello"
print(s1 is s2)       # True — short identifier-like strings interned
s3 = "hello world!"; s4 = "hello world!"
print(s3 is s4)       # may be False — not guaranteed
```

## 4. Immutability creates new objects

```python
s = "cat"
print(id(s))
s += "s"
print(id(s))          # DIFFERENT id — new string object

n = 5
print(id(n))
n += 1
print(id(n))          # DIFFERENT id — ints are immutable too
```

## 5. Type inspection and conversion

```python
print(type(42))            # <class 'int'>
print(type(3.14))          # <class 'float'>
print(type("hi"))          # <class 'str'>
print(type(True))          # <class 'bool'>
print(isinstance(True, int))  # True — bool IS an int subclass!

# Explicit conversion
print(int("42"))           # 42
print(float("3.14"))       # 3.14
print(str(42))             # "42"
print(int(3.99))           # 3  — truncates toward zero, does NOT round
print(bool(0), bool(""), bool([]), bool("x"), bool([1]))  # False False False True True
print(list("abc"))         # ['a', 'b', 'c']
print(int("ff", 16))       # 255 — parse hex

# Implicit conversion (Python promotes int→float in mixed arithmetic)
print(3 + 2.0)             # 5.0  (float)
print(type(3 + 2.0))       # <class 'float'>
```

## 6. Arbitrary-precision integers

```python
big = 2 ** 200
print(big)                 # a 61-digit number — no overflow, ever
print(type(big))           # <class 'int'>
import sys
print(sys.getsizeof(0), sys.getsizeof(2**100))  # bigger ints use more bytes
```

## 7. Float gotcha (know this cold)

```python
print(0.1 + 0.2)                 # 0.30000000000000004  (binary float error)
print(0.1 + 0.2 == 0.3)          # False!
import math
print(math.isclose(0.1 + 0.2, 0.3))   # True — the correct comparison

from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))  # 0.3  — exact, for money/precision
```

## 8. Operators in action

```python
print(7 / 2)      # 3.5    true division (always float)
print(7 // 2)     # 3      floor division
print(7 % 2)      # 1      modulo
print(-7 // 2)    # -4     floors toward negative infinity!
print(2 ** 10)    # 1024   power

# Chained comparison
x = 5
print(0 < x < 10)         # True — reads like math
print(1 == 1 == 1)        # True

# Logical short-circuit returns an operand, not always a bool
print(0 or "fallback")    # "fallback"
print("a" and "b")        # "b"
print(None or 0 or "" or "first truthy")  # "first truthy"

# Walrus — assign inside an expression
data = [1, 2, 3, 4]
if (n := len(data)) > 3:
    print(f"list has {n} items")   # list has 4 items
```

## 9. Input / output

```python
# I/O demo (run in a terminal)
name = input("Your name: ")          # returns a str
age_str = input("Your age: ")
age = int(age_str)                    # convert!
print(f"Hi {name}, next year you'll be {age + 1}")

# print options
print("a", "b", "c", sep=" | ", end=" <END>\n")   # a | b | c <END>
```

## 10. f-strings (formatting mastery)

```python
pi = 3.14159265
n = 42
ratio = 0.8734

print(f"{pi:.2f}")        # 3.14      2 decimal places
print(f"{n:05d}")         # 00042     zero-padded width 5
print(f"{n:>8}")          # '      42' right-align width 8
print(f"{ratio:.1%}")     # 87.3%     percent
print(f"{1_000_000:,}")   # 1,000,000 thousands separator
print(f"{255:#x}")        # 0xff      hex with prefix
print(f"{pi=:.3f}")       # pi=3.142  debug form (3.8+)
```

## 11. Mutable default argument trap (preview of Module 03, but see it now)

```python
def bad(item, box=[]):        # ❌ box created ONCE at def time
    box.append(item)
    return box

print(bad(1))   # [1]
print(bad(2))   # [1, 2]  ← the SAME list persists across calls!

def good(item, box=None):     # ✅
    if box is None:
        box = []
    box.append(item)
    return box

print(good(1))  # [1]
print(good(2))  # [2]
```

## 12. LEGB scope resolution

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        print(x)          # 'enclosing' — found in Enclosing scope (no local x)
    inner()
outer()

# global keyword
counter = 0
def bump():
    global counter
    counter += 1
bump(); bump()
print(counter)            # 2

# nonlocal keyword
def make_counter():
    count = 0
    def increment():
        nonlocal count
        count += 1
        return count
    return increment

c = make_counter()
print(c(), c(), c())      # 1 2 3
```

## 13. The classic UnboundLocalError

```python
y = 10
def f():
    print(y)      # UnboundLocalError!
    y = 20        # this assignment makes y LOCAL for the whole function,
                  # so the print above refers to the (not-yet-assigned) local y
f()
# Fix: either don't assign y in f, or declare `global y` if you mean the module one.
```

## 14. Hashability = which objects can be keys

```python
d = {}
d[(1, 2)] = "tuple key ok"       # ✅ tuple is immutable/hashable
d["str"] = "str key ok"          # ✅
d[42] = "int key ok"             # ✅
try:
    d[[1, 2]] = "no"             # ❌ list is unhashable
except TypeError as e:
    print(e)                     # unhashable type: 'list'
```

## 15. Everything is an object (functions too)

```python
def square(n):
    return n * n

f = square              # bind another name to the function object
print(f(5))             # 25
print(type(square))     # <class 'function'>
funcs = [square, len, str]   # store functions in a list
print(funcs[0](6))      # 36

# even an int has methods and attributes
print((255).bit_length())    # 8
print((10).__add__(5))       # 15  — `+` is really a method call
```

---

## Predict-then-run challenge

Cover the outputs and predict each. Score yourself.

```python
a = [1]; b = a; b = b + [2]      # what is a?         → [1]  (rebinding, not mutating)
a = [1]; b = a; b += [2]          # what is a?         → [1, 2]  (+= mutates in place!)
print(1 == 1.0)                   # True
print(1 is 1.0)                   # False
print(True + True)                # 2
print("5" * 3)                    # '555'
print([0] * 3)                    # [0, 0, 0]
print(bool(-1))                   # True (only 0 is falsy among ints)
```

The `b = b + [2]` vs `b += [2]` difference is a top interview trap — `+` on a list creates a new list (rebinds `b`), while `+=` calls `__iadd__` and **mutates in place** (so the aliased `a` sees it). Understand *why* using the name→object model.
