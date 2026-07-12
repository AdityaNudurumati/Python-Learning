# Resources — Exception Handling

Curated, high-signal. Primary sources first.

---

## Official documentation

- **Errors and Exceptions (Tutorial §8)** — https://docs.python.org/3/tutorial/errors.html — try/except/else/finally, raising, custom exceptions, chaining. Start here.
- **Built-in Exceptions** — https://docs.python.org/3/library/exceptions.html — the full hierarchy and what each means. Bookmark it.
- **`contextlib`** — https://docs.python.org/3/library/contextlib.html — `contextmanager`, `suppress`, `ExitStack`, `closing`, `redirect_stdout`. Essential.
- **The `with` statement / context managers** — https://docs.python.org/3/reference/datamodel.html#context-managers and https://docs.python.org/3/reference/compound_stmts.html#the-with-statement.
- **`logging`** — https://docs.python.org/3/library/logging.html — `logging.exception`, handlers, formatting.
- **`traceback` module** — https://docs.python.org/3/library/traceback.html — formatting/extracting tracebacks.
- **`sys.exc_info` / `sys.excepthook`** — https://docs.python.org/3/library/sys.html.

## PEPs

- **PEP 343 — The `with` statement** — https://peps.python.org/pep-0343/ — the design of context managers.
- **PEP 3134 — Exception chaining and embedded tracebacks** — https://peps.python.org/pep-3134/ — `__cause__`/`__context__`.
- **PEP 654 — Exception Groups and `except*`** — https://peps.python.org/pep-0654/ — concurrent-error handling (3.11+).
- **PEP 8 (error handling notes)** — bare excepts, exception naming conventions.

## Books

- **"Fluent Python" (2nd ed.), Ramalho** — context managers and `with` (the `else`/`with` chapter), plus exception idioms.
- **"Effective Python", Slatkin** — items on `try/except/else/finally`, using exceptions over return codes, and `contextlib`.
- **"Python Cookbook", Beazley & Jones** — Ch. 14 (testing, debugging, exceptions) has production recipes for custom exceptions and context managers.
- **"Robust Python", Patrick Viafore** — a whole book on writing reliable, maintainable Python; excellent on error handling and design-by-contract.

## Talks & articles

- **Raymond Hettinger — context manager / `with` talks** — the idioms behind `contextlib`.
- **"Write Better Python Functions"** and RealPython's **"Python Exceptions: An Introduction"** — https://realpython.com/python-exceptions/ — clear, practical.
- **RealPython — "Context Managers and Python's with Statement"** — https://realpython.com/python-with-statement/.
- **"The Zen of Python"** — `import this` — "Errors should never pass silently. Unless explicitly silenced."

## Practice

- **Exercism (Python track)** — exercises that require input validation and error handling.
- **Build the retry/circuit-breaker exercises** in `09_CodingExercises.md` — the most transferable skills.
- **Read a real library's exceptions module** — e.g. `requests.exceptions`, `sqlalchemy.exc` — to see custom-hierarchy design in production.

---

## Suggested reading order for THIS module

1. Official **Tutorial §8** (errors and exceptions).
2. This module's `02_Theory.md` (all of it) + `04_Internals.md`.
3. Skim the **Built-in Exceptions** hierarchy page — learn the common ones.
4. **PEP 343** (with) + **PEP 3134** (chaining) for the "why."
5. Read the **`contextlib`** docs while doing the context-manager exercises.
6. **RealPython's `with` statement** article, then write both context-manager styles.
7. Study `requests.exceptions` to see a real custom hierarchy.

> **Highest-leverage:** the **Built-in Exceptions hierarchy** page (know what to catch), the **`contextlib`** docs (guaranteed cleanup), and **"Robust Python"** for the mindset. Master these and your code will fail *gracefully and legibly* — a trait senior reviewers notice immediately.
