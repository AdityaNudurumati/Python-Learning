# Cheat Sheet — Object-Oriented Programming

---

## Class anatomy
```python
class Dog(Animal):                 # inherits Animal
    species = "canine"             # class attribute (shared)
    __slots__ = ("name", "age")    # optional: no __dict__ (memory)

    def __init__(self, name):      # constructor
        super().__init__()         # cooperative parent init
        self.name = name           # instance attribute

    def bark(self): ...            # instance method (self)
    @classmethod
    def from_x(cls, x): ...        # class method (cls) — alt constructor
    @staticmethod
    def util(a): ...               # static method (no self/cls)
    @property
    def age(self): return self._age  # managed attribute
```

## Method types
| Decorator | 1st arg | Use |
|-----------|---------|-----|
| (none) | `self` | normal behavior |
| `@classmethod` | `cls` | alt constructors, factories |
| `@staticmethod` | — | namespaced utility |

## Four pillars
- **Encapsulation**: `_protected`, `__private`(→`_Class__private`), `@property`.
- **Abstraction**: `abc.ABC` + `@abstractmethod`.
- **Inheritance**: `class Sub(Base)`, `super()`, MRO.
- **Polymorphism**: duck typing — same interface, different types.

## Inheritance & MRO
```python
super().__init__(...)              # next in MRO (not just parent!)
Class.__mro__                      # method resolution order (C3)
isinstance(obj, Base)              # respects hierarchy (use over type ==)
issubclass(Sub, Base)
```
MRO = C3 linearization: class before parents, left-to-right preserved.

## Encapsulation
```python
self.public
self._protected       # convention: internal
self.__private        # name-mangled → self._Class__private
```

## Composition vs inheritance
```
is-a  → inheritance    (Cat is-a Animal)
has-a → composition    (Car has-a Engine)   ← favor this when unsure
```

## Essential dunder methods
```python
__init__ __new__ __del__            # lifecycle
__repr__ __str__ __format__         # display (always define __repr__)
__eq__ __hash__ __lt__ __le__ ...   # comparison (eq+hash together!)
__add__ __sub__ __mul__ __matmul__  # operators (+ - * @)
__len__ __getitem__ __setitem__     # container
__contains__ __iter__ __next__      # membership/iteration
__call__                            # callable instance
__enter__ __exit__                  # context manager (with)
__getattr__ __setattr__             # attribute access
__bool__                            # truthiness
```

## The eq/hash rule
Define `__eq__` → MUST define `__hash__` (or object becomes unhashable). Both on the same immutable fields. Or `@dataclass(frozen=True)`.

## @property
```python
@property
def x(self): return self._x        # getter
@x.setter
def x(self, v): self._x = v        # setter (store in DIFFERENT attr!)
@x.deleter
def x(self): del self._x
```

## Descriptor protocol
```python
class D:
    def __set_name__(self, owner, name): ...
    def __get__(self, obj, objtype=None): ...
    def __set__(self, obj, value): ...     # data descriptor (beats instance dict)
    def __delete__(self, obj): ...
```
`@property`, methods, `classmethod`, `staticmethod` are all descriptors.

## __new__ vs __init__
```python
def __new__(cls, *a):   # CREATES (immutables, singletons, caching)
    return super().__new__(cls)
def __init__(self, *a): # INITIALIZES (normal setup)
    ...
```

## Metaclass (rarely needed)
```python
class Meta(type):
    def __new__(mcs, name, bases, ns): ...
class C(metaclass=Meta): ...
# Prefer: __init_subclass__, class decorators, descriptors
```

## SOLID
- **S**ingle Responsibility — one reason to change.
- **O**pen/Closed — extend, don't modify.
- **L**iskov — subclass substitutable for base.
- **I**nterface Segregation — small focused interfaces.
- **D**ependency Inversion — depend on abstractions, inject concretes.

## Patterns (know 5)
- **Factory** — object creation abstracted (classmethod/function).
- **Singleton** — one instance (`__new__` / module).
- **Strategy** — swappable algorithms (often just a function arg).
- **Observer** — subscribe + notify (events, hooks).
- **Adapter** — wrap incompatible interface.

## Gotchas
- Mutable class attr = shared state → init in `__init__`.
- `__eq__` w/o `__hash__` = unhashable.
- Forgot `super().__init__()` = missing parent state.
- `instance.count += 1` on class attr = makes instance attr.
- `@property` getter returning `self.x` = infinite recursion (use `_x`).
- `type(x)==C` misses subclasses → `isinstance`.

## 30-second interview answer — "explain the MRO"
> "The Method Resolution Order is the sequence Python searches base classes for an attribute, computed by the C3 linearization algorithm at class creation. It guarantees a class comes before its parents and preserves left-to-right parent order. `super()` follows the MRO — it dispatches to the *next* class in `type(self).__mro__`, not necessarily the lexical parent — which is why cooperative multiple inheritance works when every class calls `super().__init__()`. You can inspect it with `Class.__mro__`."
