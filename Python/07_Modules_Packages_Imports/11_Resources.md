# Resources — Modules, Packages, Imports

Curated, high-signal. Primary sources first.

---

## Official documentation

- **Modules (Tutorial §6)** — https://docs.python.org/3/tutorial/modules.html — modules, packages, `__init__.py`, `__all__`, the module search path. Start here.
- **The import system (reference)** — https://docs.python.org/3/reference/import.html — the authoritative spec: finders, loaders, `sys.modules`, namespace packages, relative imports. Dense but definitive.
- **`importlib`** — https://docs.python.org/3/library/importlib.html — dynamic import, reload, custom importers, `importlib.metadata`.
- **`__main__` and `python -m`** — https://docs.python.org/3/library/__main__.html and https://docs.python.org/3/using/cmdline.html#cmdoption-m.
- **`sys` (path/modules)** — https://docs.python.org/3/library/sys.html#sys.path.

## Packaging (the canonical source)

- **Python Packaging User Guide** — https://packaging.python.org/ — *the* official guide: tutorials, `pyproject.toml`, building, publishing. Read the "Packaging Python Projects" tutorial end to end.
- **`pyproject.toml` spec (PEP 621)** — https://peps.python.org/pep-0621/ — project metadata.
- **PEP 517 / 518** — build backends and build-system requirements.
- **`build` tool** — https://build.pypa.io/ — `python -m build`.
- **`twine`** — https://twine.readthedocs.io/ — uploading to PyPI.
- **Hatchling / Hatch** — https://hatch.pypa.io/ — a modern build backend + project manager.
- **`uv`** — https://docs.astral.sh/uv/ — fast packaging/build (`uv build`, `uv publish`).
- **TestPyPI** — https://test.pypi.org/ — the sandbox to practice publishing.

## PEPs

- **PEP 328** — absolute and relative imports.
- **PEP 366** — `__package__` and `python -m` relative imports.
- **PEP 420** — namespace packages.
- **PEP 451** — the module spec / import system refactor.
- **PEP 8** — import ordering conventions.

## Books

- **"Fluent Python" (2nd ed.), Ramalho** — modules and the import system context.
- **"Python Distilled", Beazley** — Ch. on modules/packages is crisp and practical.
- **"Publishing Python Packages", Dane Hillard** — a whole book on packaging done right (structure, testing, CI, PyPI).
- **"Effective Python", Slatkin** — items on packages, `__init__.py`, and `__all__`.

## Talks & articles

- **David Beazley — "Modules and Packages: Live and Let Die!"** (PyCon 2015) — *the* deep dive on the import system, live-coded. Watch it.
- **RealPython — "Python Modules and Packages: An Introduction"** — https://realpython.com/python-modules-packages/.
- **RealPython — "Python's import: Advanced Techniques and Tips"** — https://realpython.com/python-import/.
- **"Packaging Python Projects" (RealPython / PyPA tutorial)** — a start-to-finish publish walkthrough.

## Practice

- **Package and publish something small to TestPyPI** — nothing teaches this module like doing it once.
- **Read a real package's structure** — clone `requests` or a small library and study its `src/`/`pyproject.toml`/`__init__.py`.
- **`importlib.metadata`** — explore your installed packages' metadata and entry points.

---

## Suggested reading order for THIS module

1. Official **Tutorial §6** (modules).
2. This module's `02_Theory.md` (all) + `04_Internals.md`.
3. Watch **Beazley's "Modules and Packages: Live and Let Die!"** — it makes the import system click.
4. Skim the **import system reference** for finders/loaders/namespace packages.
5. Do the **PyPA "Packaging Python Projects" tutorial** hands-on — build and publish to TestPyPI.
6. Read the **`importlib.metadata`** docs for entry points (needed for the capstone plugins).

> **Highest-leverage:** **Beazley's import-system talk** (understand the machinery) + the **PyPA Packaging tutorial** done hands-on (publish something real). Package one small thing to TestPyPI and this entire module — the part that trips up most self-taught developers — becomes second nature.
