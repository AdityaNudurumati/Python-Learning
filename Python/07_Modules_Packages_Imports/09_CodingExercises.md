# Coding Exercises — Modules, Packages, Imports

**goal → task → success check.** Many require creating real files/folders — do it.

---

## Beginner

### B1 — First module
Create `mymath.py` with functions + a constant; import it three ways (`import`, `import as`, `from ... import`).
✅ All three work from another file.

### B2 — The main guard
Add `if __name__ == "__main__":` to a module that both defines functions and can run standalone.
✅ Runs when executed, silent when imported.

### B3 — Make a package
Create `mypkg/` with `__init__.py`, `core.py`, `utils.py`; import across them with relative imports.
✅ `import mypkg` works; internal relative imports resolve.

### B4 — Re-export API
In `__init__.py`, re-export a function so `from mypkg import func` works; add `__version__`.
✅ Top-level import + version accessible.

### B5 — Sub-package
Add `mypkg/data/` sub-package with a module; import it absolutely and relatively.
✅ `from mypkg.data.loader import load` works.

### B6 — `__all__`
Define `__all__` in a module; show `from module import *` respects it.
✅ Only listed names exported.

### B7 — Inspect the import system
Print `sys.path`, check a module is in `sys.modules`, show a module runs only once.
✅ You can explain each output.

### B8 — python -m
Add `__main__.py` to a package; run it with `python -m mypkg`.
✅ Package runs as an app.

### B9 — Dynamic import
Use `importlib.import_module` to import a module chosen by a string.
✅ Correct module imported at runtime.

### B10 — Package metadata
Use `importlib.metadata` to print the version of an installed package.
✅ Correct version printed.

---

## Intermediate

### I1 — Reproduce & fix a circular import
Create two mutually-importing modules that error; fix with lazy import, then with restructuring.
✅ Both fixes work; you can explain why.

### I2 — Reproduce shadowing
Create a local `random.py` and show it shadows the stdlib; then fix by renaming.
✅ You diagnosed the shadow.

### I3 — src/ layout project
Build a project with `src/mypackage/`, `pyproject.toml`, and `tests/`; `pip install -e .` and import it.
✅ Importable by real name after install.

### I4 — Console script
Add `[project.scripts]` so installing creates a CLI command; run it.
✅ The command works from anywhere in the venv.

### I5 — Build a wheel
`python -m build`; inspect `dist/`; install the wheel in a fresh venv.
✅ Wheel installs and imports.

### I6 — Optional dependencies
Add a `dev` extra; `pip install -e ".[dev]"`; show dev tools available.
✅ Extras installed only when requested.

### I7 — Plugin loader
Write a system that discovers and imports "plugin" modules from a folder by name.
✅ New plugins picked up without code changes.

### I8 — Lazy heavy import
Defer a heavy import into a function; measure startup time difference.
✅ Faster startup when the feature isn't used.

### I9 — Namespace package
Create a namespace package split across two directories on the path; import both parts.
✅ Both merge into one logical package.

### I10 — Reload workflow
Use `importlib.reload` to pick up changes to a module without restarting.
✅ New behavior reflected after reload.

---

## Advanced

### A1 — Publishable library
Full project: `src/` layout, `pyproject.toml`, tests, README, LICENSE; `twine check` passes; upload to **TestPyPI**; install from TestPyPI.
✅ Round-trips through TestPyPI. (Seed of the capstone.)

### A2 — Custom finder/loader
Write a custom importer (via `importlib.abc`) that imports modules from an unusual source (e.g., a dict of strings or a URL).
✅ `import` works through your finder.

### A3 — Entry-point plugin system
Use `[project.entry-points]` so third-party packages can register plugins your app discovers via `importlib.metadata`.
✅ External package's plugin auto-discovered.

### A4 — Multi-package monorepo
Structure two installable packages in one repo with a shared internal library; correct cross-imports.
✅ Both build and install; no circular deps.

### A5 — Version-aware compatibility shim
Write a module that imports different implementations based on Python version / installed deps (with graceful fallback).
✅ Works across environments.

---

## Real-world

### R1 — Turn a script pile into a package
Take 4–5 loose scripts, refactor into a proper package with a public API, tests, and a CLI; install it.
✅ `pip install -e .` + `mytool` command.

### R2 — Publish a real utility
Build a small genuinely-useful library (e.g., a text/date/CSV helper), document it, and publish to TestPyPI (optionally PyPI).
✅ Installable by others.

### R3 — Package a data-science helper
Bundle reusable EDA/plotting helpers into an installable package with optional `viz` extras; use it in a notebook.
✅ Clean import in a fresh environment.

---

## Practical drills

1. **Diagnose** three `ModuleNotFoundError`s (wrong cwd, not installed, shadowing) and fix each.
2. **Convert** a `setup.py` project to `pyproject.toml`.
3. **Trace** `import numpy` — where is it on disk? (`numpy.__file__`, `find_spec`.)
4. **Break and fix** a relative import by running a file directly vs `python -m`.
5. **Bump** a version through a SemVer scenario (fix / feature / breaking change).

---

## Self-grading

- **Packaging:** does `pip install -e .` make your package importable by its real name from anywhere?
- **Imports:** any `sys.path` hacks? Replace with proper packaging.
- **Circular imports:** did you fix by *design* (restructure) or just band-aid (lazy)?
- **Publishing:** does `twine check` pass? Did you test on TestPyPI in a clean venv?
- **CLI:** does the console script work after install?

**Mastery bar for Module 07:** take loose scripts → a proper `src/`-layout package with `pyproject.toml`, tests, and a CLI → build a wheel → publish to TestPyPI → install it in a fresh venv — end to end, without references.
