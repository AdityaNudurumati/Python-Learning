# Module 05 — Object-Oriented Programming

> **Goal:** Master OOP in Python — from `class`/`__init__` to the deep machinery (magic methods, `@property`, descriptors, metaclasses, MRO) and the design wisdom (SOLID, composition-over-inheritance, design patterns). OOP is how you model complex domains and how nearly every library you'll use (PyTorch's `nn.Module`, scikit-learn's estimators, Django models) is built. Understanding it deeply is the difference between *using* those libraries and *extending* them.

---

## Why this module exists

Everything in Python is an object (Module 01), so OOP isn't optional — it's the substrate. But OOP done badly produces rigid, tangled code (deep inheritance hierarchies, god classes). OOP done well produces flexible, testable systems. This module teaches both the mechanics (how classes work down to the metaclass) and the judgment (when to use inheritance vs composition, how to apply SOLID). Senior interviews probe both: "explain the MRO" *and* "design a parking-lot system."

---

## Learning objectives

By the end you will be able to:

1. Define classes with `__init__`, and distinguish **instance / class / static** methods.
2. Explain the **four pillars**: encapsulation, abstraction, inheritance, polymorphism.
3. Use **inheritance** and `super()`, and explain the **MRO (C3 linearization)** for multiple inheritance.
4. Implement **encapsulation** (public/`_protected`/`__private` name mangling) — and Python's "we're all adults" philosophy.
5. Model with **composition and aggregation**, and know *why "favor composition over inheritance."*
6. Implement **magic/dunder methods** (`__repr__`, `__eq__`, `__hash__`, `__len__`, `__iter__`, operator overloading, context managers).
7. Use **`@property`** for computed/validated attributes.
8. Understand and write **descriptors** (the protocol behind `property`, methods, and ORM fields).
9. Understand **metaclasses** and `__new__` vs `__init__` — and when (rarely) to reach for them.
10. Apply the **SOLID** principles and common **design patterns** (Factory, Singleton, Strategy, Observer, Adapter).

---

## Prerequisites

- [Module 01](../01_Python_Fundamentals/) (objects, identity, namespaces), [Module 03](../03_Functions/) (decorators — `@property`/`@classmethod` are decorators; closures underlie descriptors).

---

## Concept map

```
                     OBJECT-ORIENTED PROGRAMMING
                                │
     ┌──────────────┬───────────┼────────────┬────────────────┐
     ▼              ▼           ▼            ▼                ▼
   BASICS      FOUR PILLARS  RELATIONSHIPS  PROTOCOLS       DESIGN
                                            & MAGIC          WISDOM
  ┌─────────┐ ┌──────────┐ ┌───────────┐ ┌───────────┐  ┌───────────┐
  │ class   │ │encapsulat│ │inheritance│ │dunder     │  │ SOLID     │
  │__init__ │ │abstraction│ │  + MRO    │ │methods    │  │ patterns  │
  │ self    │ │inheritance│ │ super()   │ │@property  │  │ composit. │
  │instance/│ │polymorph. │ │composition│ │descriptors│  │  over     │
  │class/   │ │           │ │aggregation│ │metaclasses│  │ inherit.  │
  │static   │ │           │ │           │ │__new__    │  │           │
  └─────────┘ └──────────┘ └───────────┘ └───────────┘  └───────────┘
```

---

## How to work through this module (numbered = study order)

| Order | File | Focus |
|-------|------|-------|
| 1 | `01_README.md` | This overview. |
| 2 | `02_Theory.md` | The core — read in full, it's dense. |
| 3 | `03_Examples.md` | Type each; build real classes. |
| 4 | `04_Internals.md` | MRO, `__dict__`, descriptors, metaclasses under the hood. |
| 5 | `05_CommonMistakes.md` | Mutable class attrs, `__eq__`/`__hash__`, super pitfalls. |
| 6 | `06_BestPractices.md` | Composition over inheritance; SOLID in practice. |
| 7 | `07_CheatSheet.md` | Dunder & keyword reference. |
| 8 | `08_InterviewQuestions.md` | MRO, dunders, patterns — heavily tested. |
| 9 | `09_CodingExercises.md` | Model design + LeetCode OOP. |
| 10 | `10_CapstoneProjects.md` | Build the "ORM / Parking System" capstone. |
| 11 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 05 when you can, without notes:

1. Explain the four pillars with a concrete example of each.
2. Trace the MRO of a diamond hierarchy and explain how `super()` follows it.
3. Implement a class with `__repr__`, `__eq__`, `__hash__`, and an operator overload, correctly.
4. Explain what a descriptor is and how `@property` is one.
5. Refactor a deep inheritance hierarchy into composition and justify it with SOLID.

Tick Module 05 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
