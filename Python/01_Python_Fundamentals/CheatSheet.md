# Cheat Sheet — Python Fundamentals

Dense, printable, interview-ready.

---

## The one idea
> A variable is a **name bound to an object**, not a box. `=` copies a **reference**, never the value.

## Object anatomy
Every object has: **identity** (`id()`), **type** (`type()`), **value**, **refcount**. Everything is an object — ints, strings, functions, classes, modules.

## `is` vs `==`
| | asks | uses |
|---|------|------|
| `==` | same **value**? | `__eq__` |
| `is` | same **object**? | `id()` |

Use `is` **only** for `None`, `True`, `False`, sentinels. Small ints −5..256 and short strings are interned → `is` deceptively True (don't rely on it).

## Mutable vs immutable
| Immutable (new obj on change) | Mutable (change in place) |
|-------------------------------|---------------------------|
| int, float, complex, bool | list |
| str, bytes | dict |
| tuple, frozenset | set, bytearray |
| NoneType | most custom objects |

- Aliasing: `b = a` shares the object. Copy: `a.copy()`, `a[:]`, `list(a)`, `copy.deepcopy(a)`.
- Only **immutable/hashable** → dict keys / set members.
- `x += [..]` mutates a list (aliases see it); `x = x + [..]` makes a new list.
- String concat in loop = **O(n²)** → use `"".join(parts)` = O(n).

## Data types
```python
int   42        # arbitrary precision, no overflow
float 3.14      # 64-bit IEEE-754; 0.1+0.2 != 0.3
complex 2+3j
bool  True      # subclass of int; True==1
str   "hi"      # immutable Unicode
bytes b"hi"     # immutable raw bytes
None            # singleton "no value"
list [] dict {} set() tuple () frozenset()
```
Check: `type(x)`, `isinstance(x, T)`.

## Conversion
```python
int("42"), int(3.9)        # 42, 3 (truncates)
int("ff", 16)              # 255
float("3.14"), str(42)
bool(0/""/[]/None)==False  # falsy values
list("ab") -> ['a','b']
3 + 2.0 -> 5.0             # implicit int→float promotion
```
Falsy: `0 0.0 "" [] {} () set() None False`. Everything else truthy.

## Operators
```python
/  //  %  **        # true, floor, mod, power  (-7//2 == -4)
== != < > <= >=     # comparison; chainable: 0 < x < 10
and or not          # short-circuit; return an OPERAND
is / in             # identity / membership
& | ^ ~ << >>       # bitwise
:=                  # walrus (assign in expression)
```
Short-circuit: `0 or "d"` → `"d"`; `"a" and "b"` → `"b"`.

## I/O
```python
input("prompt")            # ALWAYS returns str — convert!
print(a, b, sep=", ", end="\n")
f"{x:.2f}"  f"{n:05d}"  f"{r:.1%}"  f"{n:,}"  f"{x=}"
```

## Scope — LEGB
```
Local → Enclosing → Global → Built-in
```
- `global x` — rebind module-level name in a function.
- `nonlocal x` — rebind enclosing-function name.
- Assigning a name anywhere in a fn makes it local for the WHOLE fn (→ UnboundLocalError if read before assign).
- Namespaces are dicts: `globals()`, `locals()`, `vars(obj)`.

## Identifiers & keywords
- Start with letter/`_`, then letters/digits/`_`. Case-sensitive.
- `snake_case` vars/funcs, `PascalCase` classes, `UPPER_SNAKE` constants.
- Don't shadow builtins (`list`, `dict`, `sum`, `id`, `type`).
- `import keyword; keyword.kwlist` → the reserved words.

## Gotchas one-liners
- `input()` → str.
- `0.1 + 0.2 != 0.3` → use `math.isclose` / `Decimal`.
- `int(3.99)` → 3 (truncate, not round).
- `True + True` → 2.
- `[0]*3` → `[0,0,0]`; but `[[]]*3` shares one inner list!
- mutable default arg `def f(x, box=[])` → shared across calls; use `None`.
- `b = a` never copies.

## Introspection
```python
id(x) type(x) isinstance(x,T)
dir(x)             # attributes/methods
help(x)            # docs
sys.getrefcount(x) sys.getsizeof(x)
import dis; dis.dis(fn)
```

## 30-second interview answer — "is vs =="
> "`==` compares values via `__eq__`; `is` compares object identity via `id()`. I use `is` only for `None`, `True`, `False`, and sentinels. Small integers −5 to 256 and short strings are interned by CPython, so `is` can accidentally return True for them — but that's an implementation detail, never something to rely on."
