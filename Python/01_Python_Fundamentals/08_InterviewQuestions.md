# Interview Questions — Python Fundamentals

Answer aloud first, then check. Difficulty: 🟢 easy · 🟡 medium · 🔴 hard. These fundamentals questions appear in *screening* rounds at every company — get them automatic.

---

## Conceptual

**🟢 Q1. Is a Python variable a container for a value?**
> No. A variable is a **name bound to an object**. Assignment binds the name to an object (copying a reference); it doesn't copy the value into a box. `y = x` makes `y` refer to the same object as `x`.

**🟢 Q2. Difference between `is` and `==`?**
> `==` compares **values** (via `__eq__`); `is` compares **identity** (same object, via `id()`). Use `is` only for `None`, `True`, `False`, and sentinels.

**🟡 Q3. Why does `256 is 256` return True but `257 is 257` may return False?**
> CPython pre-creates and caches ("interns") small integers from −5 to 256 because they're used constantly, so both names reference the same cached object. 257 is outside that range, so two separate objects may be created. It's a CPython implementation detail, not a language guarantee.

**🟢 Q4. Name Python's immutable and mutable built-in types.**
> Immutable: `int, float, complex, bool, str, bytes, tuple, frozenset, NoneType`. Mutable: `list, dict, set, bytearray` (and most custom objects).

**🟡 Q5. Why can't a list be a dictionary key?**
> Dict keys must be **hashable**, and hashability requires immutability (the hash must never change). Lists are mutable, so they're unhashable. Use a `tuple` instead.

**🟡 Q6. What is the LEGB rule?**
> The order Python resolves a name: **Local → Enclosing → Global → Built-in**. It stops at the first scope where the name is found.

**🟡 Q7. What does `global` vs `nonlocal` do?**
> `global x` lets a function rebind a *module-level* name. `nonlocal x` lets a nested function rebind a name in the nearest *enclosing function* scope. Without them, assigning to a name creates a new local.

**🔴 Q8. Explain "everything is an object" and its consequences.**
> Every value — ints, strings, functions, classes, modules, types — is an object with an identity, type, value, and (in CPython) refcount. Consequences: functions/classes are first-class (storable, passable, returnable → decorators, callbacks, functional programming); and every value carries object overhead, which is why Python uses more memory than C.

**🟡 Q9. What's the difference between `x = x + [1]` and `x += [1]` for a list?**
> `x + [1]` calls `__add__`, creating a **new** list and rebinding `x`. `x += [1]` calls `__iadd__`, mutating the **existing** list in place. If another name aliases the list, only `+=` is visible through it.

**🟢 Q10. What does `input()` return?**
> Always a `str`, regardless of what the user types. You must convert explicitly (`int(...)`, `float(...)`).

**🟡 Q11. Why is `0.1 + 0.2 == 0.3` False?**
> Floats are 64-bit binary approximations (IEEE-754); 0.1, 0.2, 0.3 have no exact binary representation, so the sum is `0.30000000000000004`. Compare with `math.isclose` or use `decimal.Decimal` for exact arithmetic.

**🟢 Q12. Is `bool` related to `int`?**
> Yes — `bool` is a **subclass** of `int`. `True == 1`, `False == 0`, `isinstance(True, int)` is True, and `True + True == 2`.

**🟡 Q13. What are falsy values in Python?**
> `0, 0.0, 0j, "", [], {}, (), set(), None, False`, and any object whose `__bool__` returns False (or `__len__` returns 0). Everything else is truthy.

**🔴 Q14. How does CPython know when to free an object?**
> Primarily **reference counting**: each object counts references to it; when the count reaches 0 it's freed immediately. A cyclic **garbage collector** handles reference cycles that refcounting can't reclaim. (Deep dive: Module 09.)

**🟡 Q15. What's the difference between a shallow and a deep copy?**
> A shallow copy (`a[:]`, `a.copy()`, `list(a)`) duplicates the top-level container but shares the nested objects. A deep copy (`copy.deepcopy(a)`) recursively duplicates everything, producing a fully independent structure.

**🟢 Q16. What is a namespace?**
> A mapping from names to objects — implemented as a dictionary. `globals()` and `locals()` expose them. Namespaces prevent name collisions between modules and give functions private name spaces.

---

## Coding / predict-the-output (very common in screens)

**🟡 Q17. What does this print and why?**
```python
def f(x, lst=[]):
    lst.append(x)
    return lst
print(f(1)); print(f(2))
```
> `[1]` then `[1, 2]`. The default list is created once at definition time and shared across calls. Fix with `lst=None`.

**🟡 Q18. Output?**
```python
a = [1, 2, 3]
b = a
c = a[:]
b.append(4)
c.append(5)
print(a, b, c)
```
> `[1, 2, 3, 4] [1, 2, 3, 4] [1, 2, 3, 5]`. `b` aliases `a` (mutation shared); `c` is a copy (independent).

**🟡 Q19. Output?**
```python
x = 5
def outer():
    x = 10
    def inner():
        nonlocal x
        x += 1
    inner()
    return x
print(outer(), x)
```
> `11 5`. `nonlocal` rebinds `outer`'s `x` (5→...→11); module `x` untouched.

**🔴 Q20. Output and explanation?**
```python
matrix = [[0] * 3] * 3
matrix[0][0] = 1
print(matrix)
```
> `[[1, 0, 0], [1, 0, 0], [1, 0, 0]]`. The outer `* 3` copies the *reference* to one inner list three times, so all rows are the same object. Use `[[0]*3 for _ in range(3)]`.

**🟢 Q21. Output?**
```python
print(2 ** 3 ** 2)      # ?
print(-3 // 2)          # ?
print(7 % -3)           # ?
```
> `512` (`**` is right-associative: `3**2=9`, `2**9=512`); `-2` (floor division rounds toward −∞); `-2` (result takes the sign of the divisor in Python).

**🟡 Q22. Swap two variables without a temp.**
```python
a, b = b, a     # tuple packing/unpacking — Pythonic and atomic
```
> The right side builds a tuple `(b, a)` first, then unpacks it into `a, b`.

---

## Rapid-fire (know cold)

| Q | A |
|---|---|
| `type(None)` | `NoneType` |
| `is` compares? | identity (`id`) |
| `==` compares? | value |
| Small ints cached range | −5 to 256 |
| Mutable: list/dict/set? | yes |
| Immutable: tuple/str/int? | yes |
| Dict key must be? | hashable (immutable) |
| `input()` returns? | `str` |
| `True + True` | `2` |
| `int(3.9)` | `3` (truncates) |
| Scope rule | LEGB |
| Copy a list independently | `a[:]` / `a.copy()` / `list(a)` |
| Falsy values | `0 0.0 "" [] {} () set() None False` |
| Namespace is a? | dict |

---

## Practice protocol

1. Cover answers; speak yours in 2–3 sentences.
2. For predict-the-output, write your guess, *then* run the code.
3. Drill Q1, Q2, Q4, Q5, Q9, Q17, Q20 until instant — these are the screening staples.
4. Whenever you're unsure, `print(id(x), type(x))` — the object model settles every argument.
