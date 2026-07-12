# Best Practices — Object-Oriented Programming

How to design classes that stay flexible and testable. The overarching theme: **model honestly, keep responsibilities small, and prefer composition.**

---

## 1. Favor composition over inheritance

Inheritance couples subclass to superclass internals and gets rigid fast. Composition assembles behavior from parts you can swap and test independently.
```python
# ❌ inheritance to reuse code
class Logger:
    def log(self, msg): ...
class Service(Logger):        # Service is-a Logger? No.
    ...
# ✅ composition
class Service:
    def __init__(self, logger): self.logger = logger   # Service HAS-A logger
```
Use inheritance for genuine **is-a** + polymorphism; use composition for **has-a** and combining capabilities.

## 2. Keep classes single-responsibility (SRP)

A class should have one reason to change. Don't mix domain logic + persistence + formatting. Split them:
```
❌ class User: validate(), save_to_db(), render_html(), send_email()
✅ User (data/logic) · UserRepository (persistence) · UserView (rendering) · Mailer (email)
```

## 3. Program to an interface, not an implementation (DIP)

Depend on an abstraction (ABC/Protocol) and inject the concrete type:
```python
from abc import ABC, abstractmethod
class Storage(ABC):
    @abstractmethod
    def save(self, key, data): ...
class S3Storage(Storage): ...
class LocalStorage(Storage): ...

class Backup:
    def __init__(self, storage: Storage):   # depends on the abstraction
        self.storage = storage
```
Now `Backup` is testable with a fake `Storage` and swappable in production. This is dependency injection.

## 4. Always define `__repr__`; add `__str__` only if different

`__repr__` should be unambiguous and, ideally, look like a constructor call. It makes debugging, logging, and REPL work sane.
```python
def __repr__(self): return f"{type(self).__name__}(id={self.id!r})"
```

## 5. Honor the `__eq__` / `__hash__` contract

Define them together on the same immutable fields. For value objects, prefer `@dataclass(frozen=True)` which generates both correctly (Module 08).

## 6. Use `@property` for computed/validated attributes — but don't over-engineer

Start with plain public attributes. Add `@property` *when you need* validation or computation. Don't write Java-style `get_x()/set_x()` for everything — that's not Pythonic.

## 7. Use ABCs / Protocols to define contracts

- **ABC** (`abc.ABC` + `@abstractmethod`): nominal — subclasses must inherit and implement.
- **Protocol** (`typing.Protocol`, Module 08): structural/duck-typed — any class with the right methods qualifies, no inheritance needed.

Prefer Protocols for "anything with these methods"; ABCs when you want an explicit hierarchy and shared code.

## 8. Prefer `dataclasses` for data-holding classes

For records with fields, `@dataclass` auto-generates `__init__`, `__repr__`, `__eq__` (and `__hash__` if frozen), removing boilerplate (Module 08). Reach for it before hand-writing these.
```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Point:
    x: int
    y: int
```

## 9. Use `super()` cooperatively (arg-less)

Always `super().__init__(...)`, never `Parent.__init__(self, ...)`. It respects the MRO and keeps multiple inheritance working.

## 10. Keep inheritance shallow

Deep hierarchies (>2–3 levels) are hard to reason about. If you're inheriting to share a *snippet* of code, use composition or a mixin instead. Mixins (small, focused, stateless add-on classes) are the acceptable use of multiple inheritance.

## 11. Encapsulate with `_` convention; reserve `__` for collision-avoidance

Use `_name` to signal "internal." Only use `__name` (mangling) when you genuinely need to avoid clashes with subclasses. Don't pretend Python has private access — it doesn't; it has conventions.

## 12. Make invalid states unrepresentable

Validate in `__init__`/setters so an object can't exist in a broken state. A `BankAccount` should never have a negative balance if that's illegal — enforce it at construction and mutation.

## 13. Recognize patterns; don't force them

Design patterns are vocabulary. In Python, first-class functions collapse many patterns (Strategy = a function argument; Factory = a function; Singleton = a module). Use a pattern when the problem *is* that pattern, not to look sophisticated.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| inheritance for code reuse | composition / mixins |
| god class doing everything | split by responsibility (SRP) |
| `type(x) == C` | `isinstance(x, C)` |
| Java-style getters/setters everywhere | plain attrs, `@property` when needed |
| `__eq__` without `__hash__` | define both / `@dataclass(frozen=True)` |
| mutable class attribute as state | init in `__init__` |
| deep inheritance trees | shallow + composition |
| `Parent.__init__(self)` | `super().__init__()` |
| metaclass for simple needs | `__init_subclass__` / decorator |
| hand-written boilerplate record | `@dataclass` |
| depending on a concrete class | depend on ABC/Protocol, inject |

## The senior mindset

Good OOP is about **managing change**. The question isn't "what's the cleverest hierarchy?" but "when requirements shift, how much breaks?" Small single-responsibility classes, composition over inheritance, dependency injection, and honest interfaces keep the blast radius of every change tiny. That's why senior engineers reach for composition, `@dataclass`, Protocols, and DI — and why they treat deep inheritance and metaclasses as smells until proven necessary. Model the domain truthfully, make invalid states impossible, and let each class do one thing well.
