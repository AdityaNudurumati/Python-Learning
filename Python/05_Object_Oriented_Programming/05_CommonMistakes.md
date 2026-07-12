# Common Mistakes — Object-Oriented Programming

What it looks like, why, and the fix.

---

## 1. Mutable class attribute used as instance state

```python
class Cart:
    items = []                # ❌ ONE list shared by every Cart
    def add(self, x): self.items.append(x)

a, b = Cart(), Cart()
a.add("x")
print(b.items)               # ['x'] — leaked!
```
**Why:** class attributes are shared. Appending mutates the single shared list.
**Fix:** initialize per-instance mutable state in `__init__`:
```python
def __init__(self): self.items = []
```

---

## 2. Defining `__eq__` without `__hash__`

```python
class Point:
    def __init__(self, x): self.x = x
    def __eq__(self, o): return self.x == o.x
p = Point(1)
# {p}          # TypeError: unhashable type: 'Point'
```
**Why:** defining `__eq__` sets `__hash__ = None`.
**Fix:** define `__hash__` too (same fields), or use `@dataclass(frozen=True)`:
```python
def __hash__(self): return hash(self.x)
```

---

## 3. Forgetting `super().__init__()`

```python
class Base:
    def __init__(self): self.ready = True
class Child(Base):
    def __init__(self): self.name = "x"    # ❌ Base.__init__ never runs
c = Child()
# c.ready       # AttributeError
```
**Fix:** call `super().__init__()` in the child's `__init__`. In multiple inheritance, *every* class must call super for cooperative init.

---

## 4. Mutable default argument in a method (same as functions)

```python
class Log:
    def __init__(self, entries=[]):    # ❌ shared across instances
        self.entries = entries
```
**Fix:** `entries=None`; `self.entries = entries if entries is not None else []`.

---

## 5. Confusing class and instance method signatures

```python
class C:
    def method():                       # ❌ missing self
        return 1
C().method()                            # TypeError: takes 0 args but 1 given
```
**Why:** instance methods receive `self` automatically.
**Fix:** add `self`, or make it `@staticmethod` if it needs no instance.

---

## 6. Overusing inheritance (deep/wrong hierarchies)

```python
class Car(Engine):    # ❌ a Car is NOT an Engine (wrong is-a)
    ...
```
**Why:** inheritance implies "is-a." A car *has* an engine.
**Fix:** compose — `self.engine = Engine()`. Favor composition over inheritance.

---

## 7. Violating Liskov (subclass breaks parent's contract)

```python
class Rectangle:
    def __init__(self, w, h): self.w, self.h = w, h
    def set_width(self, w): self.w = w
class Square(Rectangle):
    def set_width(self, w): self.w = self.h = w   # ❌ breaks Rectangle's contract
```
**Why:** code expecting a Rectangle (set width, height independent) breaks with a Square.
**Fix:** don't force an is-a that violates behavior; use composition or a common abstraction.

---

## 8. Modifying a class attribute via an instance by accident

```python
class Counter:
    count = 0
c = Counter()
c.count += 1            # ❌ creates an INSTANCE attr count=1; class count stays 0
print(Counter.count)    # 0
```
**Why:** `c.count += 1` reads the class attr (0), then *assigns* to a new instance attr.
**Fix:** to mutate shared state use `Counter.count += 1` or a `@classmethod`.

---

## 9. `__repr__` missing → useless debugging

```python
class User:
    def __init__(self, name): self.name = name
print([User("a"), User("b")])   # [<__main__.User object at 0x...>, ...]  useless
```
**Fix:** always define `__repr__`:
```python
def __repr__(self): return f"User({self.name!r})"
```

---

## 10. Comparing types with `==` instead of `isinstance`

```python
if type(obj) == Animal:      # ❌ fails for subclasses
    ...
```
**Fix:** `if isinstance(obj, Animal):` — respects the hierarchy (Liskov-friendly).

---

## 11. Name mangling confusion

```python
class Base:
    def __init__(self): self.__x = 1     # mangled to _Base__x
class Sub(Base):
    def show(self): return self.__x       # ❌ looks for _Sub__x → AttributeError
```
**Why:** `__x` in `Sub` mangles to `_Sub__x`, not `_Base__x`.
**Fix:** use single underscore `_x` for "protected" state you intend subclasses to use; reserve `__x` for genuine collision avoidance.

---

## 12. Calling `super()` with wrong/legacy args

```python
class Child(Parent):
    def __init__(self):
        super(Child, self).__init__()    # works but verbose (Python 2 style)
        # Parent.__init__(self)          # ❌ breaks cooperative multiple inheritance
```
**Fix:** use the arg-less `super().__init__()` (Python 3). Never hardcode `Parent.__init__(self)` in a hierarchy that uses multiple inheritance.

---

## 13. Property setter referencing itself (infinite recursion)

```python
class T:
    @property
    def x(self): return self.x           # ❌ infinite recursion
    @x.setter
    def x(self, v): self.x = v           # ❌ recursion again
```
**Why:** `self.x` re-triggers the property.
**Fix:** store in a *different* backing attribute (`self._x`):
```python
@property
def x(self): return self._x
@x.setter
def x(self, v): self._x = v
```

---

## 14. Metaclass when you didn't need one

Reaching for a metaclass to auto-register subclasses or add methods.
**Fix:** use `__init_subclass__`, a class decorator, or a descriptor first. Metaclasses are rarely the right tool in application code.

---

## Debugging checklist

1. State leaking between instances? → mutable class attribute; move to `__init__`.
2. `unhashable type`? → you defined `__eq__` without `__hash__`.
3. `AttributeError` on a parent attr? → forgot `super().__init__()`.
4. Class counter not incrementing? → `instance.attr += 1` made an instance attr.
5. Subclass breaks callers? → Liskov violation; rethink is-a.
6. Ugly `<object at 0x...>`? → add `__repr__`.
7. `RecursionError` in a property? → self-referential getter/setter; use `_backing`.
8. Wrong method resolved? → check `Class.__mro__`.

## Root cause

OOP mistakes cluster around: **shared vs per-instance state** (class vs instance attributes), the **`__eq__`/`__hash__` contract**, **cooperative `super()`/MRO**, and **wrong is-a relationships**. Internalize the object model (`04_Internals.md`) and "composition over inheritance," and these stop biting.
