# Coding Exercises — Object-Oriented Programming

**goal → task → success check.** Design matters as much as correctness here.

---

## Beginner

### B1 — BankAccount
Class with deposit/withdraw/balance; reject overdrafts; `__repr__`.
✅ Can't go negative; clear repr.

### B2 — Rectangle
`__init__(w, h)`, `area()`, `perimeter()`, `__eq__`, `__repr__`.
✅ Equality by dimensions.

### B3 — Temperature with @property
Store celsius; expose `fahrenheit`/`kelvin` as computed properties; validate ≥ absolute zero.
✅ Setter validates; computed props correct.

### B4 — Circle with classmethod
`__init__(radius)`, `area()`, `from_diameter` classmethod, `is_valid` staticmethod.
✅ All three method types used correctly.

### B5 — Animal hierarchy
`Animal` base with `speak()`; `Dog`, `Cat`, `Cow` override; polymorphic loop.
✅ Duck-typed dispatch.

### B6 — Vector2D
`__add__`, `__sub__`, `__mul__` (scalar), `__eq__`, `__abs__`, `__repr__`.
✅ Operator overloading works.

### B7 — Stack & Queue
Implement both with a clean interface (`push/pop/peek`, `__len__`, `__bool__`).
✅ Correct LIFO/FIFO.

### B8 — Book & Library
`Book(title, author)`; `Library` composes a list of books; add/find/remove.
✅ Composition modeled.

### B9 — Shape ABC
`Shape(ABC)` with abstract `area`; `Square`, `Circle`, `Triangle`; can't instantiate `Shape`.
✅ Abstract enforcement.

### B10 — Counter class
Class-level count of instances created (via a class attribute + `__init__`).
✅ `Class.count` tracks instances correctly.

---

## Intermediate

### I1 — Fraction class
`__init__(num, den)` reducing to lowest terms; `__add__`, `__mul__`, `__eq__`, `__repr__`, `__lt__`.
✅ Arithmetic correct; hashable.

### I2 — Matrix class
2D matrix with `__add__`, `__matmul__` (multiply), `__getitem__`, `__repr__`, transpose.
✅ Multiplication dimensions checked.

### I3 — Employee hierarchy (SRP)
`Employee` base; `Manager`, `Engineer` with `pay()`; separate a `PayrollReport` class (SRP).
✅ Responsibilities separated.

### I4 — Observer pattern
`Subject` with subscribe/notify; multiple `Observer`s react to events.
✅ All observers notified.

### I5 — Strategy pattern
A `TextProcessor` that takes a strategy function (upper/reverse/title); swap at runtime.
✅ Behavior swappable.

### I6 — Descriptor: typed field
A `Typed(type)` descriptor enforcing attribute types; use on a class.
✅ Wrong type raises TypeError.

### I7 — Context manager class
A `Timer` class with `__enter__`/`__exit__` printing elapsed time.
✅ Works in a `with` block.

### I8 — Custom iterable
A `Range`-like class implementing `__iter__`/`__next__` (or a generator method).
✅ Usable in a for loop; exhausts correctly.

### I9 — Singleton config
A `Config` singleton via `__new__`; prove one instance.
✅ `Config() is Config()`.

### I10 — Mixin
A `JSONSerializableMixin` adding `to_json()` via `__dict__`; mix into two classes.
✅ Both classes serialize.

---

## Advanced

### A1 — Mini ORM field
Descriptor-based `Field`/`IntegerField`/`CharField` with validation; a `Model` base collecting fields.
✅ Validation + clean API. (Seed of capstone.)

### A2 — Immutable value object
Frozen class (via `__slots__` + property-only access or `@dataclass(frozen=True)`) that's hashable.
✅ Can't mutate; usable as dict key.

### A3 — LRU cache class
Implement an `LRUCache` class (OrderedDict/dict + linked list) with `get`/`put` O(1).
✅ Correct eviction. *Amazon/Google.*

### A4 — State machine
Model a vending machine / traffic light as a class with state transitions.
✅ Invalid transitions rejected.

### A5 — Metaclass registry
A metaclass (or `__init_subclass__`) that auto-registers subclasses into a plugin registry.
✅ Registry populated at definition; then implement it *without* a metaclass to compare.

---

## Real-world / design (system-design-lite)

### R1 — Parking lot system
Classes: `ParkingLot`, `Level`, `Spot`, `Vehicle` hierarchy; assign/free spots; find nearest. Justify composition vs inheritance.
✅ Clean model; handles full lot.

### R2 — Deck of cards + game
`Card`, `Deck` (container protocol, shuffle/deal), a simple game (e.g., War/Blackjack scoring).
✅ Iterable deck; correct dealing.

### R3 — Shopping cart + pricing
`Product`, `Cart`, pluggable `DiscountStrategy` (percentage/BOGO/coupon). Open/Closed via strategy.
✅ New discounts added without editing Cart.

---

## LeetCode / FAANG (OOP design flavor)

1. **LRU Cache** — class design + O(1). *Amazon/Google.*
2. **Design HashMap / HashSet** — implement from scratch. *Meta.*
3. **Design Twitter** — classes + heaps for feed. *Amazon.*
4. **Min Stack** — stack with O(1) min. *Amazon.*
5. **Design Circular Queue**. *Google.*
6. **Implement Trie (Prefix Tree)** — class-based. *Meta/Google.*
7. **Design Underground System** — classes + dicts. *Amazon.*
8. **Design a Parking System**. *Amazon.*
9. **Design Browser History** — two stacks / doubly-linked list. *Meta.*
10. **Design a Rate Limiter** — class + deque (bridges Module 03). *Amazon/Stripe.*

---

## Self-grading

- **Correctness:** dunders behave with real operators/built-ins (`==`, `+`, `len`, `in`, `for`).
- **eq/hash:** if you defined `__eq__`, test the object in a set/dict.
- **Design:** for R1–R3, ask "when a requirement changes, how much breaks?" (SRP/OCP).
- **Composition:** verify you didn't inherit where you should have composed.

**Mastery bar for Module 05:** implement a correct hashable value object (I1/A2), a descriptor-based validated field (A1), and design a parking-lot or card-deck system aloud — justifying every class relationship with SOLID.
