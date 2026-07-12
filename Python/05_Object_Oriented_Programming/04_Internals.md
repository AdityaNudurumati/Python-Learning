# Internals — Object-Oriented Programming

How classes, attribute lookup, the MRO, descriptors, and metaclasses actually work in CPython.

---

## 1. Objects, classes, and `__dict__`

Almost every object stores its attributes in a `__dict__` (a dictionary). Classes do too.

```python
class Dog:
    species = "canine"
    def __init__(self, name): self.name = name

rex = Dog("Rex")
print(rex.__dict__)         # {'name': 'Rex'}          — instance attributes
print(Dog.__dict__.keys()) # ['species', '__init__', ...] — class attributes & methods
print(type(rex))            # <class 'Dog'>
print(type(Dog))            # <class 'type'>            — Dog's metaclass
```
Instance attributes live in `instance.__dict__`; methods and class attributes live in `Class.__dict__`. Attribute *assignment* on an instance writes to the instance dict; *lookup* searches instance then class(es).

### `__slots__` — skip the per-instance dict (memory optimization)
```python
class Point:
    __slots__ = ("x", "y")     # no __dict__; attributes stored in fixed slots
    def __init__(self, x, y): self.x, self.y = x, y
```
`__slots__` saves significant memory for many small objects (no dict per instance) and speeds attribute access, at the cost of no dynamic attributes. Used heavily in performance-sensitive code (and by many stdlib/NumPy-adjacent classes). Deep dive in Module 08.

---

## 2. Attribute lookup order (the full algorithm)

When you access `obj.attr`, CPython (via `type.__getattribute__`) does roughly:

```
   1. Look in type(obj).__mro__ for a DATA descriptor named attr → use its __get__
   2. Look in obj.__dict__ → return it
   3. Look in type(obj).__mro__ for a non-data descriptor or class attr
        - non-data descriptor → call its __get__
        - plain value → return it
   4. Call type(obj).__getattr__(attr) if defined (last resort)
   5. Raise AttributeError
```

**Key consequence:** a **data descriptor** (defines `__set__`/`__delete__`) on the class *overrides* the instance dict, while a **non-data descriptor** (only `__get__`) is *overridden by* the instance dict. This priority is exactly why `@property` (a data descriptor) always runs its getter even if an instance has an attribute of the same name.

```python
class D:                                   # data descriptor
    def __get__(self, o, t=None): return "descriptor"
    def __set__(self, o, v): pass
class E:
    x = D()
e = E()
e.__dict__["x"] = "instance"               # bypass __set__ by writing dict directly
print(e.x)                                  # 'descriptor' — data descriptor wins!
```

---

## 3. Methods ARE descriptors (bound methods explained)

A function stored on a class is a **non-data descriptor**. Accessing it through an instance calls `function.__get__`, which returns a **bound method** — a wrapper that pre-fills `self`.

```python
class C:
    def greet(self): return "hi"

c = C()
print(C.greet)              # <function C.greet ...>          (plain function)
print(c.greet)              # <bound method C.greet of ...>   (bound to c)
print(c.greet.__self__)     # the instance c
print(c.greet() == C.greet(c))   # True — c.greet() is sugar for C.greet(c)
```
This is *why* `self` gets passed automatically: attribute access on an instance triggers the descriptor protocol, binding the function to the instance. `@staticmethod` and `@classmethod` are descriptors that bind differently (no binding / bind to the class).

---

## 4. The MRO and C3 linearization

`Class.__mro__` is a tuple computed once at class creation by the **C3 linearization** algorithm. C3 guarantees:
1. A class precedes its parents.
2. Parent order (left-to-right in the class statement) is preserved.
3. The result is monotonic (consistent across the whole hierarchy).

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
print([c.__name__ for c in D.__mro__])   # ['D', 'B', 'C', 'A', 'object']
```
If C3 can't produce a consistent order (contradictory parent orders), Python **refuses to create the class** with a `TypeError` — catching ambiguous hierarchies at definition time.

### `super()` walks the MRO
`super()` (with no args, since 3.0) captures the current class and instance, and dispatches to the **next** class in `type(instance).__mro__` after the current one — *not* necessarily the lexical parent. In the diamond above, `B`'s `super()` resolves to `C` (the next in D's MRO), which is why cooperative `super().__init__()` visits every class exactly once.

```python
import dis
# super() compiles to LOAD the __class__ cell + the first arg (self)
```

---

## 5. `type` — the metaclass, and dynamic class creation

Classes are objects, created by their **metaclass** (`type` by default). You can create a class *dynamically* by calling `type(name, bases, namespace)`:

```python
def greet(self): return f"hi {self.name}"
Dog = type("Dog", (object,), {"legs": 4, "greet": greet})   # class made at runtime!
d = Dog(); d.name = "Rex"
print(d.legs, d.greet())     # 4 hi Rex
print(type(Dog))             # <class 'type'>
```
The `class` statement is essentially sugar for this: Python collects the class body into a namespace dict and calls the metaclass. A custom metaclass (`class Meta(type): ...`) hooks `__new__`/`__init__` to inspect or transform classes as they're defined.

```python
class AutoRepr(type):
    def __new__(mcs, name, bases, ns):
        cls = super().__new__(mcs, name, bases, ns)
        if "__repr__" not in ns:
            cls.__repr__ = lambda self: f"<{name} {self.__dict__}>"
        return cls

class Widget(metaclass=AutoRepr):
    def __init__(self, id): self.id = id
print(repr(Widget(7)))       # <Widget {'id': 7}>
```

### Lighter alternatives (prefer these)
- **`__init_subclass__`** (3.6+): a hook run when a class is subclassed — covers most "auto-register subclasses" needs without a metaclass.
- **Class decorators**: transform a class after definition (`@dataclass` is one).
- **Descriptors**: for per-attribute behavior.

```python
class Plugin:
    registry = {}
    def __init_subclass__(cls, /, key, **kw):
        super().__init_subclass__(**kw)
        Plugin.registry[key] = cls        # auto-register, no metaclass needed

class CSV(Plugin, key="csv"): pass
print(Plugin.registry)        # {'csv': <class 'CSV'>}
```

---

## 6. `__new__` vs `__init__` in the creation sequence

Calling `MyClass(args)` triggers `type.__call__`, which does:
```
   obj = MyClass.__new__(MyClass, *args, **kwargs)   # allocate/create
   if isinstance(obj, MyClass):
       MyClass.__init__(obj, *args, **kwargs)        # initialize
   return obj
```
- Override `__new__` when you must control *creation* — subclassing immutables (`int`, `str`, `tuple`), singletons, instance caching/interning.
- Override `__init__` for the normal case (setting attributes on an already-created object).

```python
class UpperStr(str):
    def __new__(cls, value):
        return super().__new__(cls, value.upper())   # str is immutable → must use __new__
print(UpperStr("hi"))        # HI
```

---

## 7. `__eq__` / `__hash__` mechanics

- By default, objects hash by `id()` and compare by identity — every instance is distinct and hashable.
- Defining `__eq__` sets `__hash__ = None` (unhashable) unless you also define `__hash__`. This enforces the invariant **equal ⇒ equal hashes** (required for dict/set correctness).

```python
class P:
    def __init__(self, x): self.x = x
    def __eq__(self, o): return self.x == o.x
    # no __hash__ → P is now unhashable
print(P.__hash__)            # None
```
Fix by adding `__hash__ = lambda self: hash(self.x)` (or `@dataclass(frozen=True)`, which does both for you — Module 08).

---

## 8. Memory: instances aren't cheap (unless `__slots__`)

```python
import sys
class Plain:
    def __init__(self, x, y): self.x, self.y = x, y
class Slotted:
    __slots__ = ("x", "y")
    def __init__(self, x, y): self.x, self.y = x, y

print(sys.getsizeof(Plain(1, 2).__dict__))   # the per-instance dict costs bytes
# Slotted has no __dict__ → smaller, faster attribute access
```
For millions of small objects (graph nodes, records), `__slots__` can cut memory 2–3× and speed access — a real optimization in data-heavy code.

---

## Summary

- Attributes live in `__dict__` (instance + class); lookup = **data descriptor → instance dict → class/non-data descriptor → `__getattr__`**.
- **Methods are non-data descriptors**; accessing one binds `self` → a bound method. That's how `self` is auto-passed.
- **MRO = C3 linearization** (computed at class creation; ambiguous hierarchies rejected). `super()` walks the MRO, not the lexical parent.
- **`type`** is the default metaclass; a class is `type(name, bases, ns)`. Prefer `__init_subclass__`/class decorators/descriptors over custom metaclasses.
- **`__new__`** creates (needed for immutables/singletons), **`__init__`** initializes; `type.__call__` orchestrates both.
- **`__eq__` without `__hash__`** → unhashable (protects the equal⇒equal-hash invariant).
- **`__slots__`** removes the per-instance dict → less memory, faster access, no dynamic attrs.

## Revision notes

1. `instance.__dict__` vs `Class.__dict__`; lookup order matters.
2. Data descriptors beat the instance dict; non-data descriptors don't → explains `@property`.
3. Methods are descriptors → bound methods pass `self` automatically.
4. `__mro__` via C3; `super()` = next in MRO.
5. `type(name, bases, ns)` builds a class; metaclass customizes creation (rarely needed).
6. `__new__` creates, `__init__` initializes.
7. `__eq__` ⇒ define `__hash__` too; `__slots__` for memory.
