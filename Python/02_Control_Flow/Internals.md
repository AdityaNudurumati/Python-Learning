# Internals — Control Flow

How branching and looping actually execute: bytecode jumps, the iterator protocol, and why loops cost what they cost.

---

## 1. `if` compiles to conditional jumps

There is no "if" in bytecode — there are **jumps**. The compiler turns a condition into a test plus a `POP_JUMP_IF_FALSE` that skips over the block when the condition is falsy.

```python
import dis
dis.dis("""
if x > 0:
    y = 1
else:
    y = 2
""")
```
Roughly:
```
  LOAD_NAME    x
  LOAD_CONST   0
  COMPARE_OP   >
  POP_JUMP_IF_FALSE  ->L1     # if false, jump to else
  LOAD_CONST   1
  STORE_NAME   y
  JUMP_FORWARD ->L2
L1: LOAD_CONST 2
    STORE_NAME y
L2: ...
```

**Takeaway:** high-level structure (if/else) is implemented with low-level GOTO-style jumps on the stack machine. The `elif` chain is just nested jumps.

---

## 2. The iterator protocol — what `for` really does

This is *the* internals concept of the module. A `for` loop is syntactic sugar over two functions:

- `iter(obj)` → returns an **iterator** (calls `obj.__iter__()`).
- `next(iterator)` → returns the next item (calls `iterator.__next__()`), or raises **`StopIteration`** when exhausted.

```python
it = iter([10, 20, 30])
print(next(it))   # 10
print(next(it))   # 20
print(next(it))   # 30
print(next(it))   # StopIteration!
```

So this loop:
```python
for x in [10, 20, 30]:
    print(x)
```
is equivalent to:
```python
it = iter([10, 20, 30])
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    print(x)
```

**Iterable vs iterator (interview distinction):**
- An **iterable** can produce an iterator (`__iter__`) — e.g. a list. You can iterate it many times.
- An **iterator** produces values one at a time (`__next__`) and is **exhausted** after one pass — e.g. a generator, `zip`, `enumerate`, a file object.

```python
lst = [1, 2, 3]
list(lst); list(lst)     # [1,2,3] both times — lists are re-iterable

z = zip([1, 2], ["a", "b"])
list(z)   # [(1,'a'),(2,'b')]
list(z)   # []  ← exhausted! iterators are one-shot
```

---

## 3. `for` in bytecode: GET_ITER + FOR_ITER

```python
import dis
def f(seq):
    for x in seq:
        print(x)
dis.dis(f)
```
Key ops:
```
  LOAD_FAST    seq
  GET_ITER                 # iter(seq)
L: FOR_ITER    -> END      # next(); on StopIteration jump to END
  STORE_FAST   x
  ...body...
  JUMP_BACKWARD -> L
END: ...
```
`FOR_ITER` is the heart: it calls `__next__` and either pushes the value or jumps past the loop when `StopIteration` fires. The loop body runs the same bytecode repeatedly, which is exactly why pure-Python loops are slow — per-iteration interpreter overhead.

---

## 4. `range` is lazy

```python
import sys
print(sys.getsizeof(range(1_000_000)))   # tiny (48 bytes-ish) — stores start/stop/step
print(sys.getsizeof(list(range(1_000_000))))  # ~8 MB — materialized
```
`range` computes each value on demand via arithmetic; it doesn't store the sequence. It also supports O(1) `len()`, indexing, and membership tests for the arithmetic sequence. Always prefer `range(n)` over building a list when you only need to iterate.

---

## 5. `enumerate` and `zip` are iterators (lazy, one-shot)

```python
e = enumerate(["a", "b"])
print(next(e))    # (0, 'a')
print(next(e))    # (1, 'b')

# They're lazy generators over the underlying iterables — memory-efficient
# even over huge inputs, because they don't build an intermediate list.
```
This is why `zip`/`enumerate` scale to large data: they yield tuples on demand rather than materializing.

---

## 6. Loop `else` in bytecode

The `else` block is placed *after* the loop's normal exit and *before* the target of `break`. When `break` executes, it jumps *past* the `else`; when the loop ends naturally (FOR_ITER's StopIteration path or while's false test), control falls into the `else`. That jump-target arithmetic is exactly "else = no break."

---

## 7. Why `match` isn't just a chain of `if`s

`match` compiles to specialized opcodes (`MATCH_SEQUENCE`, `MATCH_MAPPING`, `MATCH_CLASS`, `MATCH_KEYS`, and capture stores) that test *structure* efficiently — checking a subject is a sequence of length 2 and binding its elements, or that a mapping has certain keys, without you writing the `isinstance`/length/`__getitem__` boilerplate. For structural dispatch it can be both clearer *and* faster than the equivalent `if isinstance(...) and len(...) == ...` chain.

```python
import dis
dis.dis("""
match p:
    case [a, b]:
        pass
""")
# look for MATCH_SEQUENCE, GET_LEN, UNPACK_SEQUENCE
```

---

## 8. Short-circuit evaluation is control flow too

`and`/`or` are branching in disguise — they compile to jumps, not function calls:

```python
import dis
dis.dis("x = a and b")     # JUMP_IF_FALSE_OR_POP — stops if a is falsy
dis.dis("x = a or b")      # JUMP_IF_TRUE_OR_POP  — stops if a is truthy
```
This is why `a and expensive()` never calls `expensive()` when `a` is falsy — the jump skips it. Useful for guards: `data and data[0]` safely avoids indexing an empty list.

---

## 9. The performance cost, measured

```python
import timeit

# manual loop
t1 = timeit.timeit("total=0\nfor x in r: total+=x",
                   setup="r=range(10000)", number=1000)
# built-in sum (loops in C)
t2 = timeit.timeit("sum(r)", setup="r=range(10000)", number=1000)
print(f"manual: {t1:.3f}s   sum(): {t2:.3f}s")   # sum() several× faster
```

Every manual iteration pays: `FOR_ITER` (a call to `__next__`), `STORE_FAST`, the body ops, `JUMP_BACKWARD` — all through the C eval loop, all touching `PyObject`s. `sum()` runs the whole loop inside one C function. This gap is the entire motivation for vectorization (Module 14).

---

## Summary

- `if`/`elif`/`else` compile to **conditional jumps** (`POP_JUMP_IF_FALSE`); no "if" opcode exists.
- `for` = `GET_ITER` + repeated `FOR_ITER`; it's sugar for `iter()`/`next()` until `StopIteration`.
- **Iterable** (re-iterable, has `__iter__`) vs **iterator** (one-shot, has `__next__`): `zip`/`enumerate`/generators/files are iterators.
- `range`, `enumerate`, `zip` are **lazy** — memory-efficient over huge inputs.
- Loop `else` is placed so `break` jumps past it → "else = no break."
- `match` uses structural opcodes (`MATCH_SEQUENCE`/`MATCH_MAPPING`/`MATCH_CLASS`), not plain `if` chains.
- `and`/`or` are short-circuit **jumps**.
- Pure-Python loop overhead is per-iteration interpreter cost → prefer built-ins/comprehensions/NumPy for hot paths.

## Revision notes

1. `for` ⇒ `iter()` then `next()` until `StopIteration` (`GET_ITER`/`FOR_ITER`).
2. Iterators are exhausted after one pass; iterables aren't.
3. `range`/`enumerate`/`zip` are lazy — don't `list()` them just to loop.
4. `and`/`or` short-circuit via jumps (won't call skipped side).
5. Built-ins (`sum`, `any`, `all`) loop in C — much faster than manual loops.
