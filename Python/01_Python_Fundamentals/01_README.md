# Module 01 — Python Fundamentals

> **Goal:** Build the correct *mental model* of what a Python program is made of — not just "how to declare a variable," but *what a variable actually is*, where values live in memory, when two things are "the same," and why some values can change and others cannot. This is the bedrock. Every later module — OOP, collections, internals, NumPy, PyTorch — stands on the ideas here.

---

## Why this module exists

Most beginners learn `x = 5` as "put 5 into a box called x." **That model is wrong**, and it will cause you real bugs within a week — the moment you write `b = a` with a list and are shocked when changing `b` changes `a`. Python does not have boxes. It has **objects** floating in memory and **names** that point at them. Get this one idea right and half of Python's "surprises" evaporate.

This module replaces the box model with the true model: **names → references → objects**.

---

## Learning objectives

By the end you will be able to:

1. Explain that in Python a variable is a **name bound to an object**, not a container.
2. Define **identifiers** and list/recognize the reserved **keywords**.
3. Read input and produce formatted output (`input`, `print`, f-strings).
4. Use all **operator** families and understand **expressions** vs statements.
5. Name Python's core **data types** and classify them as mutable/immutable.
6. Draw the **memory model**: names in a namespace pointing to heap objects.
7. Explain **"everything is an object"** and what every object carries (id, type, value, refcount).
8. Perform and reason about **type conversion** (implicit vs explicit).
9. Distinguish **identity (`is`, `id()`)** from **equality (`==`)**.
10. Explain **mutability vs immutability** and predict aliasing behavior.
11. Explain **namespaces** and resolve names using the **LEGB** scope rule.

---

## Prerequisites

- [Module 00 — Python for AI Engineers](../00_Python_for_AI_Engineers/) (you should have a working Python install and understand the source→bytecode→VM pipeline).

---

## Concept map

```
                          PYTHON FUNDAMENTALS
                                   │
     ┌─────────────────┬───────────┼───────────────┬────────────────┐
     ▼                 ▼           ▼               ▼                ▼
  THE BASICS      DATA TYPES   THE MEMORY      IDENTITY &         SCOPE &
                               MODEL           MUTABILITY         NAMESPACES
  ┌─────────┐    ┌──────────┐ ┌───────────┐  ┌────────────┐   ┌──────────┐
  │variables│    │int float │ │everything │  │ is vs ==   │   │ LEGB     │
  │keywords │    │str bool  │ │is object  │  │ id()       │   │ global   │
  │operators│    │None bytes│ │name→object│  │ mutable    │   │ nonlocal │
  │I/O      │    │complex   │ │heap/stack │  │ immutable  │   │namespaces│
  │comments │    │convert   │ │refcount   │  │ aliasing   │   │as dicts  │
  └─────────┘    └──────────┘ └───────────┘  └────────────┘   └──────────┘
```

The five pillars, in the order you should read `02_Theory.md`.

---

## How to work through this module

| Order | File | Focus |
|-------|------|-------|
| 1 | `02_Theory.md` | The name→object model is everything. Read it twice. |
| 2 | `04_Internals.md` | See `id()`, interning, refcounts with your own eyes. |
| 3 | `03_Examples.md` | Type every snippet. Predict output *before* running. |
| 4 | `05_CommonMistakes.md` | The aliasing/mutability traps — pre-empt them. |
| 5 | `06_BestPractices.md` | Naming, constants, when to use `is`. |
| 6 | `07_CheatSheet.md` | Revision. |
| 7 | `09_CodingExercises.md` | Build reflexes. |
| 8 | `08_InterviewQuestions.md` | `is` vs `==`, mutability — asked constantly. |
| 9 | `10_CapstoneProjects.md` | Build the "Object Inspector" capstone. |
| 10 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You have *finished* Module 01 when you can, without notes:

1. Draw the memory diagram for `a = [1, 2]; b = a; b.append(3)` and explain why `a` changed.
2. Correctly predict every `is` / `==` result for small ints, big ints, and strings.
3. Explain the LEGB rule and predict which variable a name resolves to.
4. State which built-in types are mutable and which are immutable, and *why it matters*.
5. Explain "everything is an object" and list what every object carries.

Tick Module 01 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
