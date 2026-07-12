# Interview Questions — Object-Oriented Programming

🟢 easy · 🟡 medium · 🔴 hard. OOP is tested both conceptually (MRO, dunders) and via design ("design X system").

---

## Conceptual

**🟢 Q1. What are the four pillars of OOP?**
> Encapsulation (bundle data+behavior, control access), Abstraction (expose what, hide how — ABCs), Inheritance (derive/specialize via is-a), Polymorphism (one interface, many types — duck typing in Python).

**🟢 Q2. Difference between class and instance attributes?**
> Class attributes live on the class, shared by all instances. Instance attributes live on each object (set in `__init__`). Mutating a shared mutable class attribute affects all instances — a common bug.

**🟢 Q3. instance vs class vs static methods?**
> Instance methods take `self` and access instance+class state. `@classmethod` takes `cls` and is used for alternative constructors/factories. `@staticmethod` takes neither — a utility function namespaced under the class.

**🟡 Q4. What is `self`? Is it a keyword?**
> `self` is the instance, passed automatically as the first argument to instance methods. `obj.method()` is sugar for `Class.method(obj)`. It's a naming convention, not a keyword — but always use it.

**🟡 Q5. Explain the MRO and C3 linearization.**
> The MRO is the order Python searches classes for an attribute. C3 linearization computes it at class creation, guaranteeing each class precedes its parents and left-to-right parent order is preserved. `super()` follows the MRO. Inspect via `Class.__mro__`.

**🟡 Q6. What does `super()` actually do?**
> It dispatches to the **next class in the instance's MRO** after the current one — not necessarily the lexical parent. This enables cooperative multiple inheritance where each class's `super().__init__()` visits every ancestor once.

**🟡 Q7. `__new__` vs `__init__`?**
> `__new__(cls, ...)` creates and returns the instance (override for immutables, singletons, caching). `__init__(self, ...)` initializes the already-created instance (the normal case). `type.__call__` calls `__new__` then `__init__`.

**🟡 Q8. `__repr__` vs `__str__`?**
> `__repr__` is the unambiguous developer representation (ideally eval-able), used in the REPL, debugging, and containers. `__str__` is the readable user-facing form used by `print`/`str`. If only `__repr__` exists, it's used for both. Always define `__repr__`.

**🔴 Q9. Why must `__eq__` and `__hash__` be defined together?**
> Equal objects must have equal hashes for dicts/sets to work. Defining `__eq__` alone sets `__hash__ = None`, making the object unhashable (to prevent the invariant being violated). Define both on the same immutable fields, or use `@dataclass(frozen=True)`.

**🟡 Q10. What is a `@property`?**
> A built-in descriptor that turns a method into a managed attribute, letting you add validation/computation behind normal attribute-access syntax without changing the public API. Getter, setter, deleter via `@property`, `@x.setter`, `@x.deleter`.

**🔴 Q11. What is a descriptor?**
> An object defining `__get__`/`__set__`/`__delete__` that controls attribute access when placed on a class. It's the mechanism behind `property`, methods (bound methods), `classmethod`, `staticmethod`, and ORM fields. Data descriptors (with `__set__`) take priority over the instance dict; non-data descriptors don't.

**🔴 Q12. What is a metaclass?**
> The class of a class — it controls class creation like a class controls instance creation. `type` is the default. Used by frameworks (ORMs, ABCs) for validation/auto-registration. In app code, prefer `__init_subclass__`, class decorators, or descriptors — metaclasses are rarely needed.

**🟡 Q13. Composition vs inheritance — when each?**
> Inheritance for genuine "is-a" relationships + polymorphism. Composition for "has-a" and to combine behaviors. Favor composition when unsure: it's more flexible, avoids rigid hierarchies, and is easier to test.

**🟢 Q14. How does Python implement "private" attributes?**
> By convention, not enforcement. `_name` signals "internal." `__name` triggers name mangling (→ `_Class__name`) to avoid subclass collisions, but it's still accessible. Python has no true private access ("we're all adults").

**🟡 Q15. What is duck typing?**
> "If it walks like a duck and quacks like a duck, it's a duck." An object is usable based on the methods it has, not its class. `for x in obj` works on anything with `__iter__`, regardless of type — no shared base class required.

**🟡 Q16. Explain SOLID.**
> Single Responsibility (one reason to change), Open/Closed (extend not modify), Liskov Substitution (subclass usable as base), Interface Segregation (small focused interfaces), Dependency Inversion (depend on abstractions, inject concretes). Heuristics for maintainable OOP.

**🟡 Q17. `abc.ABC` vs `typing.Protocol`?**
> ABC is nominal — a class must explicitly inherit and implement abstract methods. Protocol is structural (duck-typed) — any class with the matching methods satisfies it, no inheritance needed. Protocols suit "anything with these methods"; ABCs suit explicit hierarchies with shared code.

---

## Coding / design

**🟡 Q18. Implement a class usable in a set and as a dict key.**
```python
class Point:
    def __init__(self, x, y): self.x, self.y = x, y
    def __eq__(self, o): return isinstance(o, Point) and (self.x, self.y) == (o.x, o.y)
    def __hash__(self): return hash((self.x, self.y))
    def __repr__(self): return f"Point({self.x}, {self.y})"
```

**🟡 Q19. Implement a Stack class with a Pythonic interface.**
```python
class Stack:
    def __init__(self): self._items = []
    def push(self, x): self._items.append(x)
    def pop(self): return self._items.pop()
    def peek(self): return self._items[-1]
    def __len__(self): return len(self._items)
    def __bool__(self): return bool(self._items)
    def __repr__(self): return f"Stack({self._items})"
```

**🟡 Q20. Implement a Singleton.**
```python
class Singleton:
    _instance = None
    def __new__(cls, *a, **k):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```

**🔴 Q21. Design a deck of cards / card game (classic).**
> Card (rank, suit) with `__repr__`/`__eq__`; Deck with `__len__`, `__getitem__` (enables iteration, slicing, `random.shuffle`), `deal()`. Shows the container protocol.

**🔴 Q22. Design a parking lot / elevator / library system (system-design-lite).**
> Identify entities (classes), relationships (composition vs inheritance), interfaces (ABCs), and behaviors. E.g. ParkingLot has-a list of Levels, each has-a list of Spots; Vehicle is-a hierarchy (Car/Bike/Truck); a strategy for spot assignment. Interviewers watch for SRP, composition, and clean interfaces.

**🟡 Q23. Trace the MRO.**
```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
# D.__mro__ == (D, B, C, A, object)
```

---

## Rapid-fire

| Q | A |
|---|---|
| first arg of instance method | `self` |
| alt constructor decorator | `@classmethod` |
| no self/cls | `@staticmethod` |
| MRO algorithm | C3 linearization |
| `super()` calls | next in MRO |
| creates instance | `__new__` |
| initializes instance | `__init__` |
| `+` operator dunder | `__add__` |
| makes instance callable | `__call__` |
| define eq → also define | `__hash__` |
| private → mangled to | `_Class__name` |
| class of a class | metaclass (`type`) |
| favor over inheritance | composition |
| check type respecting hierarchy | `isinstance` |
| abstract method decorator | `@abstractmethod` |

---

## Practice protocol
Drill Q5 (MRO), Q6 (super), Q9 (eq/hash), Q11 (descriptors), and design questions Q21/Q22 — these separate candidates. Be able to *design* a small system (parking lot, card deck) aloud, naming your class relationships and justifying composition vs inheritance.
