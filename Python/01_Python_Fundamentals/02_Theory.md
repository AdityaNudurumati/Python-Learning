# Theory — Python Fundamentals

This is the most important conceptual module in the entire Core-Python sequence. If the *name → object* model clicks here, everything downstream is easier. Read slowly. Draw the diagrams yourself.

---

## 1. Variables — names, not boxes

**Definition.** A variable in Python is a **name** (a label) that is **bound** to an **object** (a value living in memory). Assignment (`=`) does not copy a value into a container; it makes a name **refer to** an object.

### Why it exists / problem it solves
Programs need to refer to values by name so we can reuse and manipulate them. Every language provides this. Python's specific choice — names bind to objects rather than naming fixed memory slots — is what makes it dynamic and flexible.

### The wrong model vs the right model

```
   WRONG (the "box" model, from C-like languages):
   ┌─────┐
   │  5  │   x is a box containing 5
   └─────┘
     x

   RIGHT (Python's reference model):
   x ───────▶ ┌───────────────┐
              │  int object    │
   y ───────▶ │  value: 5      │   both names point to the SAME object
              │  id: 0x7f..    │
              └───────────────┘
```

**Assignment binds a name to an object.** `x = 5` creates (or reuses) an integer object `5` and binds the name `x` to it. `y = x` binds `y` to the *same object* — it does **not** copy.

### Real-world analogy
An object is a **person**. A variable is a **nickname**. `x = 5` is like saying "I'll call this person 'x'." `y = x` is giving the *same person* a second nickname, "y." There's still one person. If that person gets a haircut (mutation), both nicknames see the new haircut — because they name the same person.

### Execution flow of `x = 5`
1. The compiler emits bytecode: `LOAD_CONST 5`, `STORE_NAME x`.
2. `LOAD_CONST 5` puts a reference to the integer object `5` on the stack.
3. `STORE_NAME x` binds the name `x` (an entry in the current namespace dict) to that object.
4. The object's reference count increases by 1.

### Advantages
- Flexible, dynamic; no need to declare types.
- Cheap assignment (copies a reference/pointer, not the data).

### Disadvantages
- Aliasing surprises (`b = a` shares the object — see §10).
- A name gives no compile-time guarantee about the object's type.

---

## 2. Identifiers

**Definition.** An *identifier* is the name you give to a variable, function, class, or module.

**Rules:**
- Must start with a letter (a–z, A–Z) or underscore `_`.
- Then any number of letters, digits, or underscores.
- Case-sensitive (`age` ≠ `Age`).
- Cannot be a **keyword** (§3).
- Unicode letters are allowed (`café = 1` is legal) but stick to ASCII in professional code.

**Conventions (PEP 8):**
| Kind | Style | Example |
|------|-------|---------|
| variable / function | `snake_case` | `learning_rate`, `train_model` |
| class | `PascalCase` | `NeuralNetwork` |
| constant | `UPPER_SNAKE` | `MAX_EPOCHS` |
| "internal" | leading `_` | `_cache` |
| avoid shadowing builtins | — | not `list`, `dict`, `sum`, `id` |

The single underscore `_` is conventionally a "throwaway" name (`for _ in range(3):`).

---

## 3. Keywords

**Definition.** *Keywords* are reserved words that form the language's grammar. You cannot use them as identifiers.

```python
import keyword
print(keyword.kwlist)
```
The ~35 keywords include: `False True None and or not is in`, `if elif else`, `for while break continue`, `def return lambda yield`, `class`, `try except finally raise`, `with as`, `import from`, `global nonlocal`, `pass del assert`, `async await`, `match`/`case` (soft keywords — contextual). 

**Why they exist:** the parser needs unambiguous words to recognize structure. `if` must always mean "if," never a variable.

---

## 4. Input and Output

**Output — `print()`**
```python
print("Hello", "World")          # Hello World  (space-separated by default)
print("a", "b", sep="-")          # a-b
print("no newline", end="")       # controls the trailing character
```

**Formatted output — f-strings (the modern default, Python 3.6+)**
```python
name, acc = "model", 0.9137
print(f"{name} reached {acc:.2%}")     # model reached 91.37%
print(f"{name=}")                       # name='model'  (debug form, 3.8+)
```
f-strings are evaluated at runtime, are fast, and read naturally. Prefer them over `%` formatting and `str.format()`.

**Input — `input()`**
```python
raw = input("Enter a number: ")   # ALWAYS returns a str
n = int(raw)                       # convert explicitly
```
> **Critical:** `input()` returns a **string**, always. Forgetting to convert is the #1 beginner I/O bug.

---

## 5. Operators and expressions

An **expression** is anything that evaluates to a value (`2 + 3`, `x > 0`, `f(1)`). A **statement** performs an action (`x = 5`, `if ...:`, `return`). Expressions *produce*; statements *do*.

**Operator families:**

| Family | Operators | Notes |
|--------|-----------|-------|
| Arithmetic | `+ - * / // % **` | `/` is float division, `//` floor, `**` power |
| Comparison | `== != < > <= >=` | return `bool`; can be **chained**: `0 < x < 10` |
| Logical | `and or not` | short-circuit; return an *operand*, not always bool |
| Assignment | `= += -= *= /= //= %= **= &= |=` | augmented forms |
| Identity | `is`, `is not` | same object? (§9) |
| Membership | `in`, `not in` | is it contained? |
| Bitwise | `& | ^ ~ << >>` | operate on bits of ints |
| Walrus | `:=` | assign *within* an expression (3.8+) |

**Short-circuit subtlety** (interview favorite):
```python
0 or "default"     # "default"  — returns the first truthy operand
"a" and "b"         # "b"        — returns the last if all truthy
x = value or fallback   # common idiom, but careful: 0/""/[] are falsy!
```

**Chained comparison** is real Python, not a bug:
```python
if 0 <= index < len(arr):   # reads like math; evaluates left to right
    ...
```

**Operator precedence** (high→low, abbreviated): `**` → unary `-` `~` → `* / // %` → `+ -` → bit shifts → `&` → `^` → `|` → comparisons/`is`/`in` → `not` → `and` → `or`. When in doubt, parenthesize.

---

## 6. Comments

```python
# single-line comment
x = 5  # inline comment (two spaces before #, per PEP 8)

"""
This triple-quoted string is NOT a comment — it's a string object.
As the first statement in a module/function/class it becomes the DOCSTRING.
"""
```
- Comments explain **why**, not **what** (the code says what).
- Docstrings (`"""..."""` as the first statement) document modules, functions, classes and are accessible via `obj.__doc__` and `help()`.

---

## 7. Data types — the core built-ins

```
                        BUILT-IN TYPES
        ┌──────────────────────┬─────────────────────────┐
    IMMUTABLE                              MUTABLE
   (cannot change after creation)   (can change in place)
   ┌──────────────────────┐        ┌──────────────────────┐
   │ int      42           │        │ list     [1, 2, 3]    │
   │ float    3.14         │        │ dict     {"a": 1}     │
   │ complex  2+3j         │        │ set      {1, 2}       │
   │ bool     True/False   │        │ bytearray             │
   │ str      "hi"         │        │ (most custom objects) │
   │ bytes    b"hi"        │        └──────────────────────┘
   │ tuple    (1, 2)       │
   │ frozenset             │
   │ NoneType None         │
   └──────────────────────┘
```

Quick tour (collections get a full module — [04](../04_Python_Collections/)):
- **int** — arbitrary precision! `2**1000` just works, no overflow.
- **float** — 64-bit IEEE-754 double. Beware `0.1 + 0.2 != 0.3` (§ CommonMistakes).
- **complex** — `2 + 3j`, real/imag parts.
- **bool** — subclass of `int`; `True == 1`, `False == 0`.
- **str** — immutable Unicode text.
- **bytes** — immutable raw bytes (for files, networks, encodings).
- **NoneType** — the single object `None`, meaning "no value."
- Containers: **list, tuple, set, frozenset, dict** (Module 04).

Check any type: `type(x)`, `isinstance(x, int)`.

---

## 8. Everything is an object

**Definition.** In Python, *every* value — an integer, a string, a function, a class, a module, even a type — is an **object**: a bundle of data with an identity, a type, and a value.

Every object carries (in CPython):
```
   ┌───────────────────────────────┐
   │  Python Object                 │
   │  ├─ identity (id) ── its address / unique id
   │  ├─ type      ── what kind it is (int, str, ...)
   │  ├─ value     ── the data it holds
   │  └─ refcount  ── how many names/refs point to it
   └───────────────────────────────┘
```
```python
x = 42
id(x)          # identity: unique for the object's lifetime
type(x)        # <class 'int'>
x.bit_length() # yes — even an int has methods, because it's an object
```

**Why this matters:** because functions and classes are objects too, you can store them in lists, pass them as arguments, and return them — this is what makes decorators, callbacks, and functional programming (Module 03) possible. It also explains Python's memory cost: every tiny value is a full heap object with overhead (Module 09).

### Real-world analogy
Everything in a well-organized warehouse has a barcode (id), a category (type), and contents (value), and a log of who's using it (refcount). Nothing is "just a raw number on the floor" — it's always a catalogued item.

---

## 9. Identity vs equality — `is` vs `==`

This is *the* fundamental distinction and a guaranteed interview question.

- `==` asks **"do these have the same value?"** — calls `__eq__`.
- `is` asks **"are these the exact same object?"** — compares `id()`.

```python
a = [1, 2, 3]
b = [1, 2, 3]
a == b      # True  — same contents
a is b      # False — two distinct list objects in memory

c = a
a is c      # True  — same object (c is an alias)
```

```
   a ──▶ [1,2,3]  (object #1)          a ──▶ [1,2,3] (obj #1) ◀── c
   b ──▶ [1,2,3]  (object #2)
   a == b: True   a is b: False        a is c: True
```

**Rule:** use `==` for value comparison; use `is` **only** for singletons — `None`, `True`, `False`, and sentinel objects:
```python
if result is None: ...     # ✅ correct
if x == None: ...           # ❌ works but wrong style
```

### The integer/string caching gotcha
CPython pre-creates ("interns") small integers **−5 to 256** and many short strings, so `is` accidentally returns `True` for them:
```python
a = 256; b = 256;  a is b   # True  (cached)
a = 257; b = 257;  a is b   # often False (not cached)
```
This is a CPython *implementation detail*, not a language guarantee. Never rely on it. (04_Internals.md shows it live.)

---

## 10. Mutability and immutability

**Definition.**
- **Mutable** object: its value **can change in place** after creation (its id stays the same). Examples: `list`, `dict`, `set`, `bytearray`.
- **Immutable** object: its value **cannot change**; any "modification" creates a *new* object. Examples: `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`, `bool`.

### Why it exists / problem it solves
Immutability enables safety (a value can't be changed under you), hashability (immutables can be dict keys / set members), and optimization (the interpreter can cache and share them). Mutability enables efficient in-place updates without reallocating.

### Immutable "change" creates a new object
```python
s = "cat"
print(id(s))
s += "s"          # does NOT modify "cat"; builds new str "cats"
print(id(s))      # DIFFERENT id — s now names a new object
```
```
   before:  s ──▶ "cat"  (id A)
   after:   s ──▶ "cats" (id B)   ; "cat" is now unreferenced → GC'd
```

### Mutation happens in place (same object)
```python
lst = [1, 2]
print(id(lst))
lst.append(3)     # modifies the SAME list object
print(id(lst))    # SAME id
```

### Aliasing — the trap that mutability creates
```python
a = [1, 2, 3]
b = a             # b is NOT a copy — it's the same object
b.append(4)
print(a)          # [1, 2, 3, 4]  ← a changed too!
```
```
   a ──▶ ┌───────────┐ ◀── b     one object, two names
         │ [1,2,3,4] │            append via b is visible via a
         └───────────┘
```
To actually copy: `b = a.copy()` / `b = a[:]` (shallow) or `copy.deepcopy(a)` (deep). Immutable objects have no such trap — you can't mutate them, so sharing is always safe.

### Time/space implications
- Mutating a list in place: **O(1)** amortized append, no reallocation of unchanged elements, no new object.
- "Mutating" a string (concatenation in a loop): each `+=` builds a **new** string of length n → **O(n²)** total for n appends. Use `"".join(list_of_strings)` instead → **O(n)**. (Classic performance bug.)

### Mutability × hashability
Only immutable (hashable) objects can be dict keys or set members:
```python
d = {(1, 2): "ok"}     # tuple key — fine
d = {[1, 2]: "no"}     # TypeError: unhashable type: 'list'
```

---

## 10.5 What happens to the old object? — references & garbage collection

Once you accept that variables hold **references** (not values), a natural question follows: *when I reassign a variable, what happens to the object it used to point at?* Understanding this is exactly how you understand dynamic typing and memory. Let's walk through it step by step. (The full machinery — reference counting + the cyclic collector — is [Module 09](../09_Python_Internals/); this is the intuition.)

### Step 1 — initially
```python
x = 10
```
Python creates an integer object and `x` stores a **reference** (address) to it:
```
   Variable
   x ───────▶ [ Integer Object: 10 ]
```

### Step 2 — reassign
```python
x = "Python"
```
Python creates a **new** string object and points `x` at it:
```
   Variable
   x ───────▶ [ String Object: "Python" ]

              [ Integer Object: 10 ]   ← still exists, but nothing points to it
```
Notice: the integer object `10` still exists in memory, but **nothing refers to it anymore**. It is now an **unreachable object** (garbage).

### Step 3 — why isn't it removed instantly?
Python doesn't necessarily delete it the microsecond it becomes unreferenced. Memory is managed by **garbage collection (GC)**. Python's question is:

> *"Is any variable or object still referring to this object?"*

If the answer is **No**, Python is free to reclaim its memory.
```
   Before GC                     After GC
   x ─────▶ "Python"             x ─────▶ "Python"
            10  ← nobody here              (memory for 10 released)
```

### What if another variable also points to it?
```python
x = 10
y = x
```
```
      x ─┐
         ▼
       [ 10 ]
         ▲
      y ─┘
```
Now reassign only `x`:
```python
x = "Python"
```
```
   x ─────▶ "Python"
   y ─────▶ 10          ← still referenced by y!
```
The integer `10` **cannot** be reclaimed, because `y` still uses it. **Only when no references remain** can Python reclaim an object. (This is literally reference counting: the object's count of references drops to 0 → it's freed.)

### The "bytes" picture — is that memory wasted?
Suppose (just for illustration) an integer object takes 2 bytes and a string takes 4:
```python
x = 10          # x ──▶ Integer (2 bytes)
x = "Hello"     # x ──▶ String (4 bytes) ;  Integer (2 bytes) now unused
```
Those 2 bytes are **not permanently wasted**. After GC, Python marks that region **free** so it can be reused by future objects:
```
   Before             After GC
   +---------+        +---------+
   | Integer |   →    |  FREE   |   ← the next object may reuse this space
   +---------+        +---------+
```

### Does Python always create a *new* object on reassignment?
For **immutable** types (`int`, `str`, `tuple`, `bool`, `float`, `frozenset`, `bytes`): **yes** — you can't change the object, so reassignment points the name at a *different* object.
```python
x = 10          # x ──▶ 10
x = 20          # x ──▶ 20 ;  10 now unreferenced → eligible for GC
```

### The exception — mutable objects
For **mutable** types (`list`, `dict`, `set`), an in-place operation does **not** create a new object — it modifies the existing one:
```python
nums = [1, 2, 3]     # nums ──▶ [1, 2, 3]
nums.append(4)       # nums ──▶ [1, 2, 3, 4]   (SAME object, mutated in place)
```
The variable still points to the same object; only its *contents* changed. (This is exactly why aliasing bites with mutables — §10.)

### Summary of the memory model
- Variables hold **references**, not the actual values.
- Reassigning a variable usually points it at a **different** object (and, for immutables, that's the *only* way to "change" it).
- The **old** object stays in memory *only if something still references it*.
- When **no references remain**, the object becomes eligible for **garbage collection**, and Python eventually reclaims its memory **for reuse**.
- This **automatic memory management** is a big reason Python is convenient — you don't manually `free()` memory as you would in C.

> **Depth pointer:** *how* Python knows the reference count hit zero (reference counting), and how it catches **reference cycles** that counting alone can't, is the subject of [Module 09 — Python Internals](../09_Python_Internals/). For now, the intuition above is exactly right.

---

## 11. Namespaces and scope (LEGB)

**Definition.** A **namespace** is a mapping from names to objects — literally a dictionary. When you write `x = 5`, you add the entry `"x" → <object 5>` to the *current* namespace.

**Scope** is the *region of code* where a namespace is directly accessible. Python resolves a name using the **LEGB rule**, searching in this order:

```
        NAME LOOKUP ORDER (LEGB)
   ┌────────────────────────────────────────────┐
   │ L  Local     — names inside the current fn  │  searched
   │ E  Enclosing — names in outer (nested) fns  │  first
   │ G  Global    — names at module top level    │    │
   │ B  Built-in  — print, len, int, ...         │  last
   └────────────────────────────────────────────┘
                    ↓ stops at first match
```

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)     # local
    inner()
    print(x)         # enclosing
outer()
print(x)             # global
```

- **`global x`** inside a function lets you *rebind* a module-level name.
- **`nonlocal x`** lets a nested function rebind a name in the *enclosing* function.
- Assigning to a name *anywhere* in a function makes it **local for the whole function** (a frequent `UnboundLocalError` source — see CommonMistakes).

**Why it exists:** namespaces prevent name collisions (your `len` in one module doesn't clobber another's) and give functions private workspaces. "Namespaces are one honking great idea" — the Zen of Python.

### Inspecting namespaces
```python
globals()     # the module namespace (a dict)
locals()      # the current local namespace
vars(obj)     # an object's __dict__
```

---

## Summary

- A variable is a **name bound to an object**, not a box. Assignment copies a *reference*, not the value.
- **Everything is an object** with an **identity, type, value, and refcount**.
- `==` compares **value**; `is` compares **identity**. Use `is` only for `None`/`True`/`False`/sentinels.
- Small ints (−5..256) and short strings are **interned/cached** — an implementation detail; never rely on `is` for them.
- **Immutable** (int, float, str, tuple, bytes, frozenset, bool): "changes" make new objects. **Mutable** (list, dict, set, bytearray): change in place → **aliasing** matters.
- Only **immutable/hashable** objects can be dict keys or set members.
- Names resolve by **LEGB**; `global`/`nonlocal` control rebinding; namespaces are dicts.

## Revision notes

1. `b = a` never copies — it aliases. Copy explicitly if you need independence.
2. `is` = identity (`id()`), `==` = value. Singletons use `is`.
3. Interned small ints/strings make `is` *look* like `==` — don't be fooled.
4. Immutable "mutation" = new object (new id); string concat in a loop is O(n²) → use `join`.
5. LEGB: Local → Enclosing → Global → Built-in. Assignment makes a name local for the whole function.
6. `input()` returns `str`. Always convert.
7. `bool` is a subclass of `int`; `True == 1`.
