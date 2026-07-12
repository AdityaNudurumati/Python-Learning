# Resources — Python for AI Engineers

Curated, high-signal references. Prefer primary sources (official docs) over blog posts. Everything here is either canonical or exceptional.

---

## Official documentation (bookmark all)

- **Python docs** — https://docs.python.org/3/ — the authoritative source. Start with the Tutorial, keep the Language Reference and Library Reference open forever.
- **The Python Glossary** — https://docs.python.org/3/glossary.html — precise definitions of bytecode, GIL, CPython, iterable, etc. Interview gold.
- **PEP Index** — https://peps.python.org/ — the design documents. Read PEP 8 (style), PEP 20 (Zen), PEP 484 (type hints), PEP 659 (specializing interpreter).
- **`dis` module docs** — https://docs.python.org/3/library/dis.html — every bytecode opcode explained.
- **`sys`, `gc`, `tokenize`, `ast` module docs** — the introspection toolkit.

## Tooling docs

- **uv** — https://docs.astral.sh/uv/ — the modern env/dependency tool.
- **ruff** — https://docs.astral.sh/ruff/ — linter + formatter.
- **black** — https://black.readthedocs.io/ — formatter.
- **mypy** — https://mypy.readthedocs.io/ — static typing.
- **pytest** — https://docs.pytest.org/ — testing.
- **poetry** — https://python-poetry.org/docs/ — dependency/packaging.
- **conda** — https://docs.conda.io/ — env + system deps.
- **pre-commit** — https://pre-commit.com/ — git hook automation.
- **Python Packaging Guide** — https://packaging.python.org/ — the official word on packaging.

## Books

- **"Fluent Python" (2nd ed.), Luciano Ramalho** — *the* book for going from knowing Python to understanding it. Read it after Modules 01–08; parts are relevant now (the data model chapter).
- **"Python Distilled", David Beazley** — concise, deep, opinionated core-language coverage.
- **"CPython Internals", Anthony Shaw** — a guided tour of the CPython source: compiler, VM, GC. The reference for Module 09; skim the intro now.
- **"Effective Python" (2nd ed.), Brett Slatkin** — 90 concrete best-practice items.
- **"The Hitchhiker's Guide to Python", Reitz & Schlusser** — project structure & tooling conventions.

## Talks & videos (free, high value)

- **David Beazley — "Python Concurrency From the Ground Up"** (PyCon) — the clearest GIL/threads/async explanation ever recorded.
- **David Beazley — "Understanding the Python GIL"** (PyCon 2010) — still the definitive GIL talk.
- **Anthony Shaw — talks on CPython internals** — the compiler and VM, visually.
- **Raymond Hettinger — any talk** ("Beyond PEP 8", "Modern Python Dictionaries") — Pythonic idioms from a core dev.
- **"Faster CPython" project updates** — track how CPython 3.11+ is speeding up.

## Interactive & practice

- **The Python REPL and `python -i`** — your first lab.
- **Jupyter / JupyterLab** — https://jupyter.org/ — you'll live here for data science.
- **LeetCode** (leetcode.com) — for the coding-interview muscle (Modules 12–13).
- **Exercism (Python track)** — mentored practice with idiomatic feedback.
- **RealPython** — https://realpython.com/ — reliably good tutorials on tooling and internals.

## CPython source (for the brave / Module 09)

- **CPython on GitHub** — https://github.com/python/cpython — read `Python/ceval.c` (the eval loop), `Objects/` (object implementations), `Include/` (headers). Don't read it all now; know where it is.
- **CPython Developer's Guide** — https://devguide.python.org/ — how the interpreter is built and organized.

## The AI ecosystem (for orientation; deep in later modules)

- **NumPy** — https://numpy.org/doc/ (Module 14)
- **PyTorch** — https://pytorch.org/docs/ (Module 19)
- **Hugging Face** — https://huggingface.co/docs (Modules 20–21)
- **scikit-learn** — https://scikit-learn.org/stable/ (Module 18)
- **Papers With Code** — https://paperswithcode.com/ — SOTA models + their code.

## Staying current

- **Python Weekly** / **PyCoder's Weekly** — newsletters.
- **r/Python**, **Hacker News** — signal + noise; skim.
- **Real Python Podcast**, **Talk Python to Me** — commute learning.
- **Release notes** for each new Python version — https://docs.python.org/3/whatsnew/ — genuinely worth reading; that's where you learn the language is evolving.

---

## Suggested reading order for THIS module

1. This module's `02_Theory.md` and `04_Internals.md` (you're building the mental model).
2. `import this` (Zen of Python) + PEP 20.
3. PEP 8 (skim — tools enforce it) + the official Tutorial §1–3.
4. The `dis` docs while doing the bytecode exercises.
5. David Beazley's GIL talk (30 min, worth every minute).
6. Bookmark the tooling docs; you'll return constantly.

> **Discipline over consumption:** don't binge resources. Read one thing, *apply* it in an exercise, move on. The `03_Examples.md` + `09_CodingExercises.md` in this module already contain everything you need to *do*. Resources are for depth when a specific question arises.
