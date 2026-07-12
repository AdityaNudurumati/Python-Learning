# Resources — Functions

Curated, high-signal. Primary sources first.

---

## Official documentation

- **Defining functions (Tutorial §4.7–4.9)** — https://docs.python.org/3/tutorial/controlflow.html#defining-functions — arguments, defaults, `*args`/`**kwargs`, keyword-only, lambdas.
- **`functools`** — https://docs.python.org/3/library/functools.html — `wraps`, `lru_cache`, `cache`, `partial`, `reduce`, `singledispatch`. Essential.
- **`itertools`** — https://docs.python.org/3/library/itertools.html — the generator toolbox (`islice`, `chain`, `count`, `cycle`, `groupby`, `product`).
- **`operator`** — https://docs.python.org/3/library/operator.html — `itemgetter`, `attrgetter`, `add`, etc. for functional code.
- **Data model — callables & `__call__`** — https://docs.python.org/3/reference/datamodel.html#emulating-callable-objects
- **Generators / yield expressions** — https://docs.python.org/3/reference/expressions.html#yield-expressions — `yield`, `yield from`, `send`, `throw`, `close`.
- **`inspect`** — https://docs.python.org/3/library/inspect.html — introspect signatures/closures (used in DI).

## PEPs

- **PEP 318 — Decorators for functions and methods** — https://peps.python.org/pep-0318/
- **PEP 3102 — Keyword-only arguments** — https://peps.python.org/pep-3102/
- **PEP 570 — Positional-only parameters** — https://peps.python.org/pep-0570/
- **PEP 255 — Simple generators** — https://peps.python.org/pep-0255/
- **PEP 342 — Coroutines via enhanced generators** (`send`) — https://peps.python.org/pep-0342/
- **PEP 380 — `yield from`** — https://peps.python.org/pep-0380/

## Books

- **"Fluent Python" (2nd ed.), Ramalho** — Ch. 7 (first-class functions), Ch. 9 (decorators & closures), Ch. 17 (generators/iterators). *The* reference for this module — read all three.
- **"Python Distilled", Beazley** — functions, generators, coroutines, crisply.
- **"Effective Python", Slatkin** — items on default args, closures & late binding, `*args`/`**kwargs`, generators over lists, and decorators with `wraps`.
- **"Python Cookbook", Beazley & Jones** — Ch. 7 (functions) and Ch. 9 (metaprogramming/decorators) are full of production-grade recipes.

## Talks & videos

- **David Beazley — "Generators: The Final Frontier"** (PyCon 2014) — a legendary deep dive into generators/coroutines. Advanced but transformative.
- **David Beazley — "A Curious Course on Coroutines and Concurrency"** — generators as coroutines.
- **Reuven Lerner / Trey Hunner — decorator tutorials** — clear, incremental decorator building.
- **Raymond Hettinger — "Idiomatic Python"** — functional idioms, `key=`, comprehensions vs map/filter.

## Interactive practice

- **Python Tutor** — https://pythontutor.com/ — visualize closures/cells and recursion frames; superb for the late-binding gotcha.
- **LeetCode** — recursion/backtracking problems (permutations, combinations, generate parentheses).
- **Exercism (Python track)** — HOF and generator exercises with mentor feedback.

---

## Suggested reading order for THIS module

1. Official **Tutorial §4.7–4.9** (arguments, lambda, defaults).
2. This module's `02_Theory.md`; reproduce the closure/late-binding examples in **Python Tutor**.
3. **Fluent Python** Ch. 9 (decorators & closures) — the best written treatment.
4. Read `04_Internals.md` here and run the `dis`/`__closure__`/`gi_frame` snippets.
5. **Fluent Python** Ch. 17 (generators) + skim **David Beazley's generators talk**.
6. `functools` and `itertools` docs — skim, then use them in the exercises.

> **Highest-leverage:** Fluent Python Ch. 9 & 17 (closures/decorators/generators done right) and Beazley's generators talk. These three cover the exact concepts that separate intermediate from advanced Python — and dominate function-topic interviews.
