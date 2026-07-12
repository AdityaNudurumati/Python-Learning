# Resources — Object-Oriented Programming

Curated, high-signal. Primary sources first.

---

## Official documentation

- **Classes (Tutorial §9)** — https://docs.python.org/3/tutorial/classes.html — the official intro: scopes, inheritance, private variables.
- **Data model** — https://docs.python.org/3/reference/datamodel.html — *the* reference for every dunder method, descriptors, `__new__`, metaclasses, attribute access. Dense but authoritative; return to it repeatedly.
- **Descriptor HowTo Guide** — https://docs.python.org/3/howto/descriptor.html — Raymond Hettinger's guide; the clearest explanation of descriptors, properties, and how methods/classmethods are built. **Read this.**
- **`abc` module** — https://docs.python.org/3/library/abc.html — abstract base classes.
- **`functools.total_ordering`, `singledispatch`** — https://docs.python.org/3/library/functools.html — comparison helpers, single-dispatch polymorphism.
- **`dataclasses`** — https://docs.python.org/3/library/dataclasses.html — auto-generated `__init__`/`__repr__`/`__eq__` (Module 08).
- **`typing.Protocol`** — https://docs.python.org/3/library/typing.html#typing.Protocol — structural subtyping.

## Books

- **"Fluent Python" (2nd ed.), Ramalho** — the definitive OOP internals: Part IV (Object-Oriented Idioms) — dunder methods, references, inheritance, operator overloading; and the descriptors/metaprogramming chapters. Essential.
- **"Python Distilled", Beazley** — Ch. 4–7 on objects, classes, protocols, and the object model.
- **"Effective Python", Slatkin** — items on `@property`, descriptors, mixins, `__init_subclass__`, and metaclasses.
- **"Design Patterns" (GoF)** — the classic; read for vocabulary, but see the Python-specific critique below.
- **"Head First Design Patterns"** — friendlier patterns intro (Java examples, but concepts transfer).
- **"Clean Code" / "Clean Architecture", Robert Martin** — SOLID and dependency inversion in depth.

## Talks & videos

- **Raymond Hettinger — "Python's Class Development Toolkit"** (PyCon 2013) — how to actually design classes: when class methods, properties, subclassing. *Watch this.*
- **Raymond Hettinger — "Super considered super!"** — the definitive explanation of `super()` and cooperative multiple inheritance / MRO.
- **Jack Diederich — "Stop Writing Classes"** (PyCon 2012) — a healthy counterweight: don't over-OOP; sometimes a function is better.
- **James Powell — "So you want to be a Python expert?"** — dunder methods and the data model, live-coded.
- **Sandi Metz — "Nothing is Something" / "SOLID Object-Oriented Design"** — Ruby examples, but the best OOP-design thinking anywhere.

## Interactive / practice

- **Python Tutor** — https://pythontutor.com/ — visualize objects, `__dict__`, and inheritance.
- **LeetCode "Design" tag** — LRU Cache, Design Twitter, Min Stack, Trie — OOP design under constraints.
- **Refactoring Guru** — https://refactoring.guru/design-patterns/python — every design pattern with Python examples and diagrams.
- **Exercism (Python track)** — class-design exercises with mentor feedback.

---

## Suggested reading order for THIS module

1. Official **Tutorial §9** (classes) end to end.
2. This module's `02_Theory.md` (all of it) + `04_Internals.md`.
3. **Descriptor HowTo Guide** — the single best descriptor resource.
4. Watch **Hettinger's "Class Development Toolkit"** and **"Super considered super!"**
5. Skim the **Data model** reference for dunder methods while doing `03_Examples.md`.
6. Watch **"Stop Writing Classes"** to calibrate *when not to* use OOP.
7. **Refactoring Guru** for the five key patterns; grind LeetCode "Design" problems.

> **Highest-leverage:** Hettinger's **Descriptor HowTo** + **"Super considered super!"** (the two hardest OOP internals, explained by a core dev) and **"Class Development Toolkit"** (how to design classes well). Balance them with **"Stop Writing Classes"** so you learn restraint, not just mechanics.
