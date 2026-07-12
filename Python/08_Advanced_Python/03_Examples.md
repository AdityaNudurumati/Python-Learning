# Examples — Advanced Python

Type each; predict output first. Outputs/timings as comments.

---

## 1. The GIL: threads don't speed up CPU-bound work

```python
import time
from threading import Thread

def cpu_task(n):
    x = 0
    for _ in range(n):
        x += 1

N = 20_000_000
# sequential
start = time.perf_counter()
cpu_task(N); cpu_task(N)
print(f"sequential: {time.perf_counter()-start:.2f}s")

# threaded — NOT faster (GIL serializes bytecode)
start = time.perf_counter()
t1, t2 = Thread(target=cpu_task, args=(N,)), Thread(target=cpu_task, args=(N,))
t1.start(); t2.start(); t1.join(); t2.join()
print(f"threaded:   {time.perf_counter()-start:.2f}s")   # ~same or worse!
```

## 2. Processes DO speed up CPU-bound work

```python
import time
from concurrent.futures import ProcessPoolExecutor

def cpu_task(n):
    x = 0
    for _ in range(n): x += 1
    return x

if __name__ == "__main__":                 # required for multiprocessing on Windows
    N = 20_000_000
    start = time.perf_counter()
    with ProcessPoolExecutor() as ex:
        list(ex.map(cpu_task, [N, N, N, N]))
    print(f"processes: {time.perf_counter()-start:.2f}s")   # ~N/cores — true parallel
```

## 3. Threads DO help I/O-bound work

```python
import time
from concurrent.futures import ThreadPoolExecutor

def io_task(x):
    time.sleep(1)          # simulates network/disk — GIL released while waiting
    return x

start = time.perf_counter()
with ThreadPoolExecutor(max_workers=5) as ex:
    list(ex.map(io_task, range(5)))
print(f"threaded I/O: {time.perf_counter()-start:.2f}s")   # ~1s, not 5s!
```

## 4. asyncio basics

```python
import asyncio, time

async def fetch(name, delay):
    print(f"start {name}")
    await asyncio.sleep(delay)      # yields to the loop
    print(f"done {name}")
    return name

async def main():
    start = time.perf_counter()
    results = await asyncio.gather(
        fetch("a", 1), fetch("b", 2), fetch("c", 1),
    )
    print(results, f"in {time.perf_counter()-start:.1f}s")   # ~2s (concurrent!)

asyncio.run(main())
# start a / start b / start c / done a / done c / done b / ['a','b','c'] in 2.0s
```

## 5. TaskGroup (structured concurrency, 3.11+)

```python
import asyncio

async def work(n):
    await asyncio.sleep(0.1)
    return n * n

async def main():
    async with asyncio.TaskGroup() as tg:      # all tasks awaited at block exit
        tasks = [tg.create_task(work(i)) for i in range(5)]
    print([t.result() for t in tasks])         # [0,1,4,9,16]
    # if any task raised, you'd get an ExceptionGroup (Module 06)

asyncio.run(main())
```

## 6. Don't block the event loop

```python
import asyncio, time

async def bad():
    time.sleep(1)          # ❌ BLOCKS the whole loop — nothing else runs!

async def good():
    await asyncio.sleep(1) # ✅ yields
    # for real blocking work:
    result = await asyncio.to_thread(time.sleep, 1)   # runs in a thread, loop free
```

## 7. concurrent.futures — submit + as_completed

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time

def task(n):
    time.sleep(n * 0.1)
    return n

with ThreadPoolExecutor() as ex:
    futures = [ex.submit(task, n) for n in [3, 1, 2]]
    for fut in as_completed(futures):          # yields as they finish
        print("done:", fut.result())           # 1, 2, 3 (completion order)
```

## 8. Dataclasses

```python
from dataclasses import dataclass, field

@dataclass
class Product:
    name: str
    price: float
    tags: list[str] = field(default_factory=list)   # mutable default → factory!
    def __post_init__(self):
        if self.price < 0:
            raise ValueError("price must be non-negative")

p = Product("book", 9.99)
print(p)                       # Product(name='book', price=9.99, tags=[])
print(p == Product("book", 9.99))   # True

@dataclass(frozen=True, slots=True)   # immutable, hashable, memory-efficient
class Point:
    x: int
    y: int

pt = Point(1, 2)
print({pt})                    # {Point(x=1, y=2)} — hashable
# pt.x = 5                     # FrozenInstanceError
```

## 9. Typing basics + mypy would catch errors

```python
def repeat(text: str, n: int) -> str:
    return text * n

x: list[int] = []
y: dict[str, float] = {}
z: int | None = None           # Optional

# mypy flags this before runtime:
# repeat("hi", "3")   # error: Argument 2 has incompatible type "str"; expected "int"
```

## 10. Generics with TypeVar

```python
from typing import TypeVar
T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

a = first([1, 2, 3])       # mypy infers a: int
b = first(["x", "y"])      # mypy infers b: str

# Python 3.12+ built-in syntax:
def last[T](items: list[T]) -> T:
    return items[-1]
```

## 11. Protocol (structural typing)

```python
from typing import Protocol

class Drawable(Protocol):
    def draw(self) -> str: ...

class Circle:
    def draw(self) -> str: return "○"      # no inheritance from Drawable!

class Square:
    def draw(self) -> str: return "□"

def render(shape: Drawable) -> None:        # accepts anything with draw()
    print(shape.draw())

render(Circle())   # ○
render(Square())   # □   — both match structurally
```

## 12. __slots__ memory savings

```python
import sys

class Plain:
    def __init__(self, x, y): self.x, self.y = x, y

class Slotted:
    __slots__ = ("x", "y")
    def __init__(self, x, y): self.x, self.y = x, y

p, s = Plain(1, 2), Slotted(1, 2)
print(sys.getsizeof(p) + sys.getsizeof(p.__dict__))   # plain: object + dict
print(sys.getsizeof(s))                                # slotted: smaller, no dict
# s.z = 5   # AttributeError — no dynamic attributes
```

## 13. Weak references

```python
import weakref

class Big:
    def __init__(self, name): self.name = name

obj = Big("data")
ref = weakref.ref(obj)
print(ref().name)          # data — still alive
del obj
print(ref())               # None — collected (weakref didn't keep it alive)

# WeakValueDictionary cache that doesn't prevent GC:
cache = weakref.WeakValueDictionary()
a = Big("x"); cache["key"] = a
print("key" in cache)      # True
del a
print("key" in cache)      # False — evicted when the object died
```

## 14. Profiling

```python
import cProfile, timeit

def slow(): return sum(i*i for i in range(1_000_000))

# micro-benchmark
print(timeit.timeit(slow, number=10))

# whole-function profile
cProfile.run("slow()")     # shows calls, time per function, cumulative time
# CLI: python -m cProfile -s cumtime myscript.py
```

## 15. Optimization ladder in action

```python
import numpy as np, timeit

data = list(range(1_000_000))

# 1. pure python loop
def s1():
    total = 0
    for x in data: total += x
    return total

# 2. built-in
def s2(): return sum(data)

# 3. vectorized (NumPy) — loop runs in C
arr = np.array(data)
def s3(): return arr.sum()

for f in (s1, s2, s3):
    print(f.__name__, timeit.timeit(f, number=10))   # s3 << s2 < s1
```

---

## Predict-then-run challenge

```python
async def f():
    return 42
coro = f()
print(type(coro))          # <class 'coroutine'>  (not 42 — must await it)
# print(asyncio.run(f()))  # 42

from dataclasses import dataclass
@dataclass
class A:
    items: list = []       # ❌ ValueError at class def: mutable default not allowed
# fix: items: list = field(default_factory=list)

import weakref
lst = [1, 2]
# weakref.ref(lst)         # TypeError — lists don't support weak refs (no __weakref__)

class S:
    __slots__ = ("a",)
s = S(); s.a = 1
# s.b = 2                   # AttributeError — 'S' object has no attribute 'b'
```
The dataclass mutable-default case actually *raises at class definition* (dataclasses detect it), unlike plain functions — a helpful guardrail.
