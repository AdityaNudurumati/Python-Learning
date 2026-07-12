# Projects & Capstones — Python Fundamentals

The ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Everything here uses only fundamentals (names, objects, types, operators, scope) plus the standard library — no third-party packages. Build them in order.

---

## 10 Beginner projects

1. **Unit converter** — CLI converting temperature, length, weight (input → convert → formatted output).
2. **Tip calculator** — bill + tip% + split count → per-person amount, formatted currency.
3. **BMI calculator** — with category classification via if/elif.
4. **Simple interest / compound interest** calculator.
5. **Number properties** — for an input int, report even/odd, positive/negative, digit count, sum of digits.
6. **Character stats** — for a string, report length, vowels, consonants, digits, spaces.
7. **Countdown printer** — from n to 0 using a loop (preview of Module 02).
8. **Currency formatter** — format numbers with thousands separators and 2 decimals.
9. **Truthiness demonstrator** — print the truthiness and type of a curated list of values.
10. **Identifier validator** — check if a string is a valid, non-keyword Python identifier.

## 10 Intermediate projects

1. **Object inspector v1** — print type, id, size, mutability, truthiness of any value.
2. **Alias vs copy visualizer** — take a nested structure, show id() before/after shallow and deep copy.
3. **Config string parser** — parse `key=value` lines into a typed dict (ints/floats/bools/strings).
4. **Base converter tool** — convert between binary/octal/decimal/hex both ways.
5. **Float precision explorer** — show representation errors and Decimal fixes for a set of values.
6. **Scope demonstrator** — interactive LEGB tracer that prints where each name resolves.
7. **Interning experiment tool** — report which values in a dataset are interned/share identity.
8. **Refcount monitor** — a small utility that reports how binding/deleting affects `getrefcount`.
9. **Safe input library** — `read_int`, `read_float`, `read_choice` functions with validation loops.
10. **Expression evaluator (safe)** — evaluate simple arithmetic expressions from a string using `ast.literal_eval` (never `eval`), explaining why.

## 5 Advanced projects

1. **Memory-model visualizer** — given a short script, print an ASCII diagram of names→objects and which are shared (using `id()`).
2. **Mutability auditor** — scan a data structure and classify every contained object as mutable/immutable/hashable.
3. **String-concat profiler** — benchmark and chart (ASCII bar) `+=` vs `join` across sizes; explain the complexity crossover.
4. **Namespace explorer** — walk `globals()`, a module's `__dict__`, and a class's `__dict__`, printing the name→object mappings.
5. **Type-conversion matrix** — attempt every sensible conversion between core types and produce a success/failure/result matrix with explanations.

## 3 Production-level projects

1. **`pyobject` — an object-introspection CLI** (packaged, typed, tested): given a Python expression, report identity, type, mutability, hashability, size, refcount, and truthiness; `--json` mode; ≥85% test coverage.
2. **`safeconfig` — a typed config loader library**: parse `.env`/`key=value`/simple INI into validated, correctly-typed Python objects, with clear error messages and full tests. Publishable.
3. **`reproverse` — a reproducible value-inspector service** (FastAPI, containerized): POST a literal, get back a full object report as JSON — turning your capstone into a web service.

---

## 🏆 ENTERPRISE CAPSTONE — "PyModel: The Python Object & Memory Model Explainer"

An educational CLI + library that takes short Python snippets and *explains the memory model* — names, objects, identity, mutability, aliasing, and scope — the way this module explains them. Building it forces you to master every concept here, and it becomes a genuine teaching tool for your portfolio.

### Requirements

**Functional**
- `pymodel trace "<code>"` — execute a snippet line by line and, after each line, show every live name, the object it points to (with `id`), whether objects are shared (aliased), and whether each is mutable/immutable.
- `pymodel diagram "<code>"` — render an ASCII name→object diagram (like the ones in `04_Internals.md`).
- `pymodel identity "<expr1>" "<expr2>"` — report `is` and `==` and explain the difference (including interning).
- `pymodel scope "<code>"` — analyze the snippet and report the LEGB resolution of each name.
- `pymodel size "<expr>"` — report `sys.getsizeof`, type, mutability, hashability, truthiness.
- `--json` mode for all commands.

**Non-functional**
- Pure standard library only (`ast`, `sys`, `dis`, `gc`, `copy`, `argparse`).
- Fully type-hinted; passes `mypy --strict`, `ruff`, `black`.
- ≥85% test coverage.
- Safe execution: use `ast` analysis + a restricted namespace; never run untrusted code with full builtins. Document the sandboxing limits honestly.
- Cross-platform.

### Architecture diagram

```
                    ┌─────────────────────────────┐
   user @ terminal ─▶│        pymodel CLI          │ (argparse dispatch)
                    └───────────────┬─────────────┘
        ┌──────────────┬────────────┼───────────────┬──────────────┐
        ▼              ▼            ▼               ▼              ▼
   ┌─────────┐   ┌──────────┐  ┌──────────┐   ┌──────────┐  ┌────────────┐
   │ tracer  │   │ diagram  │  │ identity │   │  scope   │  │  reporters │
   │(step +  │   │(ascii    │  │(is/==/   │   │(LEGB via │  │(text/json) │
   │ id/alias│   │ name→obj)│  │ intern)  │   │ ast walk)│  │            │
   │ engine) │   │          │  │          │   │          │  │            │
   └────┬────┘   └────┬─────┘  └────┬─────┘   └────┬─────┘  └─────┬──────┘
        │             │             │              │              │
        ▼             ▼             ▼              ▼              ▼
   safe-exec      id() graph    interning        ast.NodeVisitor  format
   namespace      builder       explainer        name analysis    output
```

### Folder structure

```
pymodel/
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/pymodel/
│   ├── __init__.py
│   ├── __main__.py
│   ├── cli.py
│   ├── tracer.py          # step execution, capture names/ids/aliases
│   ├── diagram.py         # ASCII name→object rendering
│   ├── identity.py        # is/==/interning explainer
│   ├── scope.py           # LEGB analysis via ast
│   ├── objectinfo.py      # size/type/mutability/hashability/truthiness
│   ├── safeexec.py        # restricted execution + limits
│   └── reporters.py       # text + JSON output
├── tests/
│   ├── test_tracer.py
│   ├── test_identity.py
│   ├── test_scope.py
│   └── test_objectinfo.py
└── docs/usage.md
```

### Implementation plan / milestones

- **M1 (day 1–2):** package skeleton, `pymodel --help`, CLI dispatch, `objectinfo` (size/type/mutability/hashability/truthiness) + tests.
- **M2 (day 3):** `identity` command — `is`/`==`/interning explanation + tests.
- **M3 (day 4–5):** `safeexec` — restricted namespace execution; document limits. Then `tracer` capturing names→ids per line.
- **M4 (day 6):** `diagram` — ASCII rendering of the name→object graph, marking shared/aliased objects.
- **M5 (day 7–8):** `scope` — `ast.NodeVisitor` to classify each name's LEGB resolution.
- **M6 (day 9):** `--json` for all commands; unify reporters.
- **M7 (day 10):** polish, coverage ≥85%, mypy strict, docs, CI, README with example transcripts.

### Best practices to enforce
- Never `eval`/`exec` untrusted input with full builtins; restrict the namespace and document what's *not* sandboxed (be honest — true sandboxing is hard).
- Pure stdlib; type hints everywhere; `logging` not `print` internally (CLI output goes through reporters).
- Small, single-responsibility modules; each independently testable.

### Testing strategy
- Unit-test each analyzer with known snippets and asserted reports.
- Golden-file tests for diagram output.
- Test identity explanations across cached vs uncached ints and interned vs non-interned strings.
- Test scope analysis on nested functions with `global`/`nonlocal`.
- Run across Python 3.11/3.12 in CI (note: interning behavior can differ — assert on documented guarantees, not implementation details).

### Deployment
- Build wheel/sdist (`uv build` / `python -m build`), install into a clean venv, verify CLI.
- Optional: publish to TestPyPI (Module 07).
- Optional: wrap `objectinfo`/`identity` as the FastAPI service (production project #3).

### Interview questions this project prepares you for
- "Explain the difference between `is` and `==`, including interning." (Your `identity` command.)
- "Walk me through what happens in memory for `b = a; b.append(1)`." (Your `tracer`/`diagram`.)
- "What is the LEGB rule?" (Your `scope` command.)
- "Which objects are hashable and why?" (Your `objectinfo`.)
- "How would you safely execute user-provided Python?" (Your `safeexec` design + honest limits.)

### Possible improvements (stretch)
- Visualize reference *counts* changing per line.
- Render diagrams as SVG/HTML in addition to ASCII.
- Add a `gc`-cycle detector demo.
- A `--quiz` mode that hides an output and asks the user to predict it.
- Integrate with Jupyter as a magic command.

---

## How to treat these
- Beginner/Intermediate: 30–90 min; build fluency with the object model.
- Advanced/Production: 1–3 days each; polished, tested, README'd.
- **Capstone: ~1.5 weeks.** Put it on GitHub. It proves you understand Python's memory model *and* can build clean, tested, packaged tools — and it doubles as a teaching artifact that stands out in interviews.
