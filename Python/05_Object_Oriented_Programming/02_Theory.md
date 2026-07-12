# Theory — Object-Oriented Programming

OOP models a problem as interacting **objects** — bundles of *state* (data) and *behavior* (methods). Python's OOP is unusually deep and unusually flexible. This is a long module; read it in sittings, but read all of it.

---

## 1. Classes and objects

**Definition.** A **class** is a blueprint that defines the attributes (data) and methods (behavior) shared by a category of objects. An **object (instance)** is a concrete realization of that blueprint.

```python
class Dog:
    species = "Canis familiaris"        # CLASS attribute (shared by all)

    def __init__(self, name, age):      # constructor / initializer
        self.name = name                # INSTANCE attribute (per object)
        self.age = age

    def bark(self):                     # instance METHOD
        return f"{self.name} says woof"

rex = Dog("Rex", 3)                     # create an instance
print(rex.name, rex.bark())             # Rex  Rex says woof
```

### Class vs instance attributes
```
   Dog (class)                    rex (instance)      buddy (instance)
   ┌────────────────┐             ┌──────────┐        ┌──────────┐
   │ species="Canis"│◀────────────│ name=Rex │        │name=Buddy│
   │ __init__, bark │   both      │ age=3    │        │ age=5    │
   └────────────────┘  share ─────└──────────┘        └──────────┘
```
- **Class attributes** live on the class, shared by all instances (`Dog.species`).
- **Instance attributes** live on each object (`rex.name`), set in `__init__`.
- ⚠️ **Never use a mutable class attribute as per-instance state** — it's shared across all instances (a classic bug, see CommonMistakes).

### `self`
`self` is the instance, passed automatically as the first argument. `rex.bark()` is sugar for `Dog.bark(rex)`. It's not a keyword — just a naming convention (but *always* use `self`).

### Why OOP exists / problem it solves
Procedural code scatters related data and functions. OOP **encapsulates** them together, models real-world entities intuitively, and enables reuse (inheritance) and flexibility (polymorphism). For complex domains (a game, a bank, a neural network), objects are the natural unit of thought.

---

## 2. Instance, class, and static methods

```python
class Circle:
    pi = 3.14159

    def __init__(self, radius):
        self.radius = radius

    def area(self):                     # INSTANCE method — needs self
        return Circle.pi * self.radius ** 2

    @classmethod
    def from_diameter(cls, d):           # CLASS method — receives the class (cls)
        return cls(d / 2)                # alternative constructor; respects subclasses

    @staticmethod
    def is_valid_radius(r):              # STATIC method — no self/cls; just namespaced
        return r > 0
```

| Method type | First arg | Access | Use for |
|-------------|-----------|--------|---------|
| instance | `self` | instance + class data | normal behavior |
| `@classmethod` | `cls` | class data | alternative constructors, factory methods |
| `@staticmethod` | none | neither | utility fn logically grouped with the class |

`@classmethod` is the idiomatic way to write **alternative constructors** (`dict.fromkeys`, `datetime.now`, `pd.DataFrame.from_records` are all classmethods).

---

## 3. The four pillars

### Pillar 1 — Encapsulation
Bundling data + methods, and controlling access to internal state.

Python uses **convention, not enforcement** ("we're all consenting adults"):
```python
class Account:
    def __init__(self, balance):
        self.owner = "public"       # public
        self._balance = balance     # _protected (convention: "internal, don't touch")
        self.__pin = "1234"         # __private → name-mangled to _Account__pin
```
- One underscore `_x`: "internal; use at your own risk." Not enforced.
- Two underscores `__x`: **name mangling** → becomes `_ClassName__x`, avoiding accidental clashes in subclasses. Not true privacy (you *can* access `obj._Account__pin`), but it discourages and de-collides.
- Expose controlled access via `@property` (§8) rather than raw attributes when you need validation.

### Pillar 2 — Abstraction
Exposing *what* an object does, hiding *how*. Achieved with clear interfaces and **abstract base classes**:
```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...        # subclasses MUST implement

class Square(Shape):
    def __init__(self, side): self.side = side
    def area(self): return self.side ** 2

# Shape()          # TypeError — can't instantiate an abstract class
Square(4).area()   # 16
```
`ABC` + `@abstractmethod` define a **contract**: any concrete subclass must implement the abstract methods, or it too is abstract. This is how you specify "an interface."

### Pillar 3 — Inheritance
A class (**subclass/child**) derives from another (**superclass/parent**), reusing and specializing its behavior.
```python
class Animal:
    def __init__(self, name): self.name = name
    def speak(self): return "..."

class Cat(Animal):                       # Cat IS-A Animal
    def speak(self): return "meow"       # override

class Kitten(Cat):
    def speak(self):
        return super().speak() + " (tiny)"   # extend parent behavior
```
- **`super()`** calls the parent's method — essential for cooperative extension and calling `super().__init__(...)`.
- Use inheritance only for genuine **"is-a"** relationships. A `Cat` is-a `Animal`. A `Car` is *not* an `Engine` — that's composition (§6).

### Pillar 4 — Polymorphism
Different types responding to the **same interface**, so code works with any of them.
```python
def make_it_speak(animal):
    print(animal.speak())        # works for Cat, Dog, Kitten — any 'speak'-able

for a in [Cat("x"), Animal("y")]:
    make_it_speak(a)
```
Python uses **duck typing**: "if it walks like a duck and quacks like a duck, it's a duck." An object is usable if it has the right methods — no shared base class required. This is why `for x in obj` works on lists, files, and generators alike (they all implement `__iter__`).

---

## 4. Inheritance mechanics and the MRO

When you access `obj.attr`, Python searches: the instance `__dict__`, then the class, then base classes in a specific order — the **Method Resolution Order (MRO)**.

### Multiple inheritance and the diamond problem
```
        A
       / \
      B   C          Both B and C inherit from A.
       \ /           D inherits from both. Whose method wins?
        D
```
Python resolves this with **C3 linearization**, producing a consistent, predictable order:
```python
class A:  pass
class B(A):  pass
class C(A):  pass
class D(B, C):  pass
print(D.__mro__)     # (D, B, C, A, object)  — each class appears once, children before parents
print(D.mro())        # same
```
Rules C3 guarantees: a class comes before its parents, and the order of parents is preserved (left to right). `super()` follows the **MRO**, not just "the parent" — in cooperative multiple inheritance, `super()` in B may call C's method (whatever is next in the MRO), which is why every `__init__` in the chain should call `super().__init__()`.

### `super()` is MRO-aware
```python
class Base:
    def __init__(self): print("Base"); 
class Left(Base):
    def __init__(self): print("Left"); super().__init__()
class Right(Base):
    def __init__(self): print("Right"); super().__init__()
class Child(Left, Right):
    def __init__(self): print("Child"); super().__init__()
Child()      # Child, Left, Right, Base — each once, via the MRO
```
`super()` doesn't mean "my parent" — it means "the next class in the MRO." This cooperative pattern is why you never hardcode `Left.__init__(self)`.

---

## 5. Encapsulation details — name mangling

```python
class C:
    def __init__(self):
        self.__x = 1
c = C()
# print(c.__x)          # AttributeError
print(c._C__x)          # 1 — mangled name; "privacy" is a naming convention
print(c.__dict__)       # {'_C__x': 1}
```
Name mangling (`__x` → `_C__x`) exists to prevent *accidental* name collisions between a class and its subclasses, not to enforce security. Use `_single` for "internal," `__double` only when you specifically need collision-avoidance.

---

## 6. Composition and aggregation

**Composition** — an object is *built from* other objects it owns ("has-a", strong ownership; parts die with the whole).
**Aggregation** — an object *references* other objects it doesn't own (weaker; parts outlive the whole).

```python
class Engine:
    def start(self): return "vroom"

class Car:                               # Car HAS-A Engine (composition)
    def __init__(self):
        self.engine = Engine()           # Car owns/creates its Engine
    def start(self): return self.engine.start()

class Playlist:                          # aggregation
    def __init__(self, songs):
        self.songs = songs               # references songs it doesn't own
```

### "Favor composition over inheritance" (a core OOP principle)
Deep inheritance is rigid: a change in a base class ripples everywhere, and multiple inheritance gets tangled. Composition is flexible: swap a part without touching the whole, and combine behaviors freely.
- Use **inheritance** for true "is-a" + when you want polymorphism through a shared interface.
- Use **composition** for "has-a" and to combine capabilities. When unsure, prefer composition.

```
   INHERITANCE ("is-a"):  Cat ──is-a──▶ Animal
   COMPOSITION ("has-a"): Car ──has-a─▶ Engine, Wheels, Radio
```

---

## 7. Magic (dunder) methods — making objects behave like built-ins

**Definition.** Special methods named `__x__` that Python calls implicitly to integrate your object with language operators and built-ins. Implementing them is how your class becomes "Pythonic."

```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __repr__(self):                 # unambiguous, for developers/debugging
        return f"Vector({self.x}, {self.y})"
    def __str__(self):                  # readable, for end users (print)
        return f"({self.x}, {self.y})"
    def __eq__(self, other):            # ==
        return (self.x, self.y) == (other.x, other.y)
    def __hash__(self):                 # needed to use in sets/dict keys
        return hash((self.x, self.y))
    def __add__(self, other):           # +
        return Vector(self.x + other.x, self.y + other.y)
    def __len__(self):                  # len()
        return 2
    def __getitem__(self, i):           # indexing / iteration fallback
        return (self.x, self.y)[i]
    def __bool__(self):                 # truthiness
        return self.x != 0 or self.y != 0
```

### Key dunder families
| Category | Methods |
|----------|---------|
| construction | `__new__`, `__init__`, `__del__` |
| representation | `__repr__`, `__str__`, `__format__` |
| comparison | `__eq__`, `__lt__`, `__le__`, `__gt__`, `__hash__` |
| arithmetic | `__add__`, `__sub__`, `__mul__`, `__matmul__` (`@`), `__truediv__` |
| container | `__len__`, `__getitem__`, `__setitem__`, `__contains__`, `__iter__` |
| callable | `__call__` (makes an instance callable like a function) |
| context mgr | `__enter__`, `__exit__` (the `with` statement — Module 06) |
| attribute | `__getattr__`, `__setattr__`, `__getattribute__` |

### The `__eq__` / `__hash__` contract (critical)
If you define `__eq__`, Python sets `__hash__` to `None` (your object becomes unhashable) unless you also define `__hash__`. **Equal objects must have equal hashes.** Define both together, based on the same immutable fields — or your object breaks in sets/dicts.

### `__repr__` vs `__str__`
`__repr__` is for developers (unambiguous, ideally `eval`-able); `__str__` is for users (readable). Always define `__repr__`; define `__str__` only if user-facing display differs. If only `__repr__` exists, `print` uses it.

---

## 8. `@property` — computed and validated attributes

**Definition.** `@property` turns a method into a *managed attribute*, letting you add validation or computation behind normal attribute-access syntax — without changing the public API.

```python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius

    @property
    def celsius(self):                  # getter — accessed as t.celsius
        return self._celsius

    @celsius.setter
    def celsius(self, value):           # setter — validates on t.celsius = ...
        if value < -273.15:
            raise ValueError("below absolute zero")
        self._celsius = value

    @property
    def fahrenheit(self):               # computed, read-only
        return self._celsius * 9/5 + 32

t = Temperature(25)
print(t.fahrenheit)     # 77.0
t.celsius = 30          # runs the setter (validates)
# t.celsius = -300      # ValueError
```
**Why:** you start with a plain attribute and later need validation/computation — `@property` lets you add it *without breaking callers* who still write `t.celsius`. This is encapsulation done Pythonically (no Java-style getters/setters up front).

---

## 9. Descriptors — the protocol under `property` and methods

**Definition.** A **descriptor** is an object that defines `__get__`, `__set__`, and/or `__delete__`, controlling attribute access when it lives on a class. It's the low-level mechanism that powers `property`, `classmethod`, `staticmethod`, bound methods, and ORM/validation fields.

```python
class Positive:                          # a reusable validating descriptor
    def __set_name__(self, owner, name):
        self.name = f"_{name}"
    def __get__(self, obj, objtype=None):
        if obj is None: return self
        return getattr(obj, self.name)
    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError(f"{self.name} must be positive")
        setattr(obj, self.name, value)

class Product:
    price = Positive()                   # descriptor instance as a class attribute
    qty = Positive()
    def __init__(self, price, qty):
        self.price = price               # triggers Positive.__set__ (validates)
        self.qty = qty

# Product(-5, 1)   # ValueError
```
- **Data descriptor** (has `__set__`/`__delete__`) takes priority over the instance `__dict__`; **non-data descriptor** (only `__get__`) is overridden by instance attributes. This priority explains a lot of attribute-lookup behavior (Internals).
- You'll meet descriptors again in ORMs (Django/SQLAlchemy fields), dataclasses, and validation libraries. `@property` is just a convenient built-in data descriptor.

---

## 10. Metaclasses and `__new__`

**Definition.** A **metaclass** is "the class of a class" — it controls how classes themselves are created, just as a class controls how instances are created. `type` is the default metaclass.

```python
print(type(5))          # <class 'int'>      — the class of 5
print(type(int))        # <class 'type'>     — the class of int (its metaclass)
```

### `__new__` vs `__init__`
- `__new__(cls, ...)` **creates** and returns the new instance (rarely overridden — for immutables, singletons, caching).
- `__init__(self, ...)` **initializes** the already-created instance (the usual place for setup).

```python
class Singleton:
    _instance = None
    def __new__(cls, *a, **k):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance            # always the same object
```

### Metaclasses (advanced, rarely needed)
A metaclass customizes class *creation* — validating class definitions, auto-registering subclasses, injecting methods. Frameworks use them (ORMs, ABCs use `ABCMeta`), but in application code they're usually overkill.
```python
class Meta(type):
    def __new__(mcs, name, bases, namespace):
        # inspect/modify the class being defined
        return super().__new__(mcs, name, bases, namespace)

class MyClass(metaclass=Meta): ...
```
> **Tim Peters' rule:** *"Metaclasses are deeper magic than 99% of users should ever worry about. If you wonder whether you need them, you don't."* Know what they are; reach for class decorators, `__init_subclass__`, or descriptors first.

---

## 11. SOLID principles

Five design principles for maintainable OOP:

- **S — Single Responsibility:** a class should have one reason to change. Don't mix persistence, business logic, and formatting in one class.
- **O — Open/Closed:** open for extension, closed for modification. Add behavior via new subclasses/strategies, not by editing existing code.
- **L — Liskov Substitution:** a subclass must be usable anywhere its base class is, without surprises. Don't override a method to do something contradictory (a `Square` that breaks `Rectangle`'s contract).
- **I — Interface Segregation:** many small, focused interfaces beat one fat one. Don't force classes to implement methods they don't use.
- **D — Dependency Inversion:** depend on abstractions, not concretions. High-level code should depend on an interface, with concrete implementations injected.

These are heuristics, not laws — but they explain *why* good designs feel good and bad ones rot.

---

## 12. Design patterns (the common ones)

Reusable solutions to recurring design problems. The five you must know:

- **Factory** — a method/class that creates objects, deciding the concrete type at runtime (`@classmethod` constructors; a `create_shape(kind)` function).
- **Singleton** — exactly one instance (config, logger). Via `__new__` or a module-level object (Python modules are natural singletons).
- **Strategy** — encapsulate interchangeable algorithms behind a common interface; swap at runtime (a `sort(key=...)` is strategy; different loss functions in ML).
- **Observer** — objects subscribe to an event source and get notified on changes (event systems, PyTorch hooks, GUI callbacks).
- **Adapter** — wrap an incompatible interface to match the one your code expects (wrapping a third-party API).

> Patterns are **vocabulary**, not goals. Don't force patterns; recognize when a problem *is* one. In Python, first-class functions often replace pattern boilerplate (a Strategy is often just a function argument).

---

## Summary

- A **class** bundles state + behavior; **instances** realize it. `self` is the instance; class vs instance attributes differ (don't share mutable class attrs).
- **Method types:** instance (`self`), `@classmethod` (`cls`, alt constructors), `@staticmethod` (neither).
- **Four pillars:** encapsulation (convention + name mangling + `@property`), abstraction (ABCs), inheritance (`super()`, MRO), polymorphism (duck typing).
- **MRO** is **C3 linearization**; `super()` follows the MRO, not just "the parent" — call `super().__init__()` cooperatively.
- **Composition (has-a)** over **inheritance (is-a)** when in doubt.
- **Dunder methods** integrate your objects with operators/built-ins; honor the `__eq__`/`__hash__` contract.
- **`@property`** adds validation/computation behind attribute syntax; **descriptors** are the general protocol beneath it.
- **Metaclasses** create classes; `__new__` creates instances, `__init__` initializes — metaclasses are rarely needed.
- **SOLID** and **design patterns** guide flexible, maintainable design.

## Revision notes

1. Class attr shared; instance attr per object; never mutable class attr as instance state.
2. `@classmethod` = alt constructors (`cls`); `@staticmethod` = namespaced utility.
3. MRO = C3; `super()` = next in MRO; always cooperative `super().__init__()`.
4. Define `__repr__` always; `__eq__` + `__hash__` together on same fields.
5. `@property` = managed attribute; descriptor = `__get__/__set__/__delete__` protocol.
6. `__new__` creates, `__init__` initializes; metaclass = class of a class (`type`).
7. Favor composition over inheritance; SOLID = maintainability heuristics.
