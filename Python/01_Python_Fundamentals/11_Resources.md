# Resources — Python Fundamentals

Curated, high-signal. Prefer primary sources. Focused on the object model, memory, and core language semantics.

---

## Official documentation

- **The Python Tutorial §3 (An Informal Introduction)** — https://docs.python.org/3/tutorial/introduction.html — numbers, strings, the basics done right.
- **The Python Data Model** — https://docs.python.org/3/reference/datamodel.html — *the* reference for "everything is an object." Dense but foundational; return to it after Module 05.
- **Built-in Types** — https://docs.python.org/3/library/stdtypes.html — every method of int, float, str, list, dict, etc.
- **Naming & keywords** — https://docs.python.org/3/reference/lexical_analysis.html#keywords — the reserved words and identifier rules.
- **Execution model / naming and binding** — https://docs.python.org/3/reference/executionmodel.html — the authoritative word on scope, LEGB, `global`/`nonlocal`.
- **`copy` module** — https://docs.python.org/3/library/copy.html — shallow vs deep copy.
- **`sys` module** — https://docs.python.org/3/library/sys.html — `getrefcount`, `getsizeof`, `intern`.
- **`decimal` module** — https://docs.python.org/3/library/decimal.html — exact arithmetic.
- **PEP 8** — https://peps.python.org/pep-0008/ — naming conventions.
- **PEP 3107 / 484** — type hints (used lightly here, deep in Module 08).

## Books

- **"Fluent Python" (2nd ed.), Luciano Ramalho** — Chapter 6 ("Object References, Mutability, and Recycling") is the single best written treatment of everything in this module. Read it now.
- **"Python Distilled", David Beazley** — Ch. 1–3 cover the object model and data types crisply.
- **"Effective Python", Brett Slatkin** — items on `is`/`==`, mutable defaults, and scope.
- **"Think Python", Allen Downey** (free online) — gentle, correct fundamentals for true beginners.

## Talks & videos

- **Ned Batchelder — "Facts and Myths about Python names and values"** (PyCon 2015) — *watch this.* It is the definitive, visual explanation of the name→object model. If you watch one thing for this module, watch this.
- **Ned Batchelder — "Python Names and Values" (text version)** — https://nedbatchelder.com/text/names.html — the same content to read.
- **Raymond Hettinger — "Modern Dictionaries"** — deeper than this module but shows the object/hash model beautifully (revisit in Module 04).

## Interactive practice

- **Python Tutor** — https://pythontutor.com/ — *essential for this module.* It visualizes names, objects, and references step by step as your code runs. Paste the `03_Examples.md` aliasing snippets and watch the arrows. Nothing teaches the memory model faster.
- **Exercism (Python track)** — mentored fundamentals exercises with idiomatic feedback.
- **RealPython — "Variables in Python"** — https://realpython.com/python-variables/ — solid supplementary reading.

## Reference cards

- **Python Cheat Sheet (official-ish)** — https://www.pythoncheatsheet.org/ — quick syntax lookups.

---

## Suggested reading order for THIS module

1. Watch **Ned Batchelder's "Facts and Myths about Python names and values"** (30 min) — it front-loads the whole module.
2. Read this module's `02_Theory.md` §1–§10, then reproduce the diagrams in **Python Tutor**.
3. Read **Fluent Python** Ch. 6.
4. Do the `03_Examples.md` "predict-then-run" section in **Python Tutor**.
5. Skim the official **Execution model** page for `global`/`nonlocal`/LEGB.
6. Keep **Python Tutor** open through all the `09_CodingExercises.md` aliasing tasks.

> **The one resource to not skip:** Ned Batchelder's talk + Python Tutor. Together they make the name→object model *visual*, which is exactly how it should be learned.
