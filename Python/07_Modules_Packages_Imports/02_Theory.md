# Theory — Modules, Packages, Imports

Code organization is how programs scale from one file to a shippable library. This module covers the *units* (modules, packages), the *machinery* (the import system), and the *distribution* (packaging, PyPI).

---

## 1. Modules

**Definition.** A **module** is a single `.py` file containing Python definitions (functions, classes, variables) and statements. It's the basic unit of code organization and reuse.

```python
# mymath.py  — a module
PI = 3.14159
def area(r):
    return PI * r * r
```
```python
# another file
import mymath
print(mymath.area(2))       # 12.56636
print(mymath.PI)
```

### Why modules exist / problem they solve
Putting everything in one file is unmaintainable. Modules let you **group related code**, **reuse** it across programs, and **namespace** it (`mymath.area` vs someone else's `area`) to avoid collisions. Importing a module runs it once and gives you a namespace object.

### Import forms
```python
import mymath                 # bind the module; use mymath.area
import mymath as mm            # alias
from mymath import area        # bind just 'area' into the current namespace
from mymath import area, PI    # multiple names
from mymath import area as a   # alias a name
from mymath import *           # bind everything public — AVOID (pollutes namespace)
```
`import x` is safest (keeps the source visible: `x.thing`). `from x import name` is fine for a few well-known names. `from x import *` is discouraged — it hides where names came from and can shadow builtins.

---

## 2. Packages

**Definition.** A **package** is a *directory* of modules (and sub-packages), letting you organize modules hierarchically. A "regular package" contains an `__init__.py` file.

```
mypackage/                 ← package
├── __init__.py            ← marks it a package; runs on import
├── core.py                ← module: mypackage.core
├── utils.py               ← module: mypackage.utils
└── data/                  ← sub-package
    ├── __init__.py
    └── loader.py          ← module: mypackage.data.loader
```
```python
import mypackage.core
from mypackage.utils import helper
from mypackage.data.loader import load
```

### `__init__.py`
- Marks a directory as a package (for "regular" packages) and **runs when the package is first imported**.
- Often empty; can also **re-export** a curated public API so users import from the top level:
  ```python
  # mypackage/__init__.py
  from .core import MainClass
  from .utils import helper
  __version__ = "1.0.0"
  # now: from mypackage import MainClass
  ```

### `__all__`
Controls what `from package import *` exports (and documents the public API):
```python
__all__ = ["MainClass", "helper"]     # only these are exported by *
```

### Namespace packages (no `__init__.py`)
Since Python 3.3 (PEP 420), a directory *without* `__init__.py` can still be a **namespace package** — useful for splitting one logical package across multiple directories/distributions. For normal projects, prefer regular packages (with `__init__.py`) unless you specifically need namespace packages.

---

## 3. The import system — what `import` actually does

When you write `import foo`, Python performs a precise sequence:

```
   import foo
       │
       ▼
   1. Is 'foo' already in sys.modules (the cache)?  ──yes──▶ bind it, done
       │ no
       ▼
   2. Find it: walk sys.meta_path finders → search sys.path
       │  (built-in? frozen? a .py file on the path? a package dir?)
       ▼
   3. Load it: create a module object, add to sys.modules,
      then EXECUTE the module's code top to bottom
       │
       ▼
   4. Bind the name 'foo' in the current namespace
```

### `sys.path` — the search path
A list of directories Python searches for modules, in order:
1. The directory of the script being run (or `''` = cwd in the REPL).
2. `PYTHONPATH` environment variable directories.
3. Installation-dependent site-packages (where `pip` installs).

```python
import sys
print(sys.path)          # the list; first match wins
sys.path.append("/my/dir")   # (works but avoid hacking sys.path — see Best Practices)
```

### `sys.modules` — the import cache
A dict mapping module names → module objects. **Modules are imported only once** — the second `import foo` just re-binds the cached object; the module's top-level code does *not* run again. This is why imports are cheap after the first, and why module-level state persists across imports (modules are natural singletons).

```python
import sys
import json
print("json" in sys.modules)     # True
print(sys.modules["json"] is json)   # True
```

### Compiled cache (`.pyc`)
The first import compiles the module to bytecode cached in `__pycache__/name.cpython-3XX.pyc` (Module 00). Later imports skip recompilation if the source is unchanged — a startup optimization.

---

## 4. Absolute vs relative imports

**Absolute import** — the full path from the project's top-level package. Clear and unambiguous; **preferred**.
```python
from mypackage.data.loader import load
import mypackage.utils
```

**Relative import** — relative to the *current* module's package, using dots. Only valid *inside a package*.
```python
# inside mypackage/core.py
from .utils import helper          # . = same package (mypackage)
from ..data.loader import load     # .. = parent package
from . import utils                 # import a sibling module
```
- `.` = current package, `..` = parent package, `...` = grandparent.
- Relative imports **only work inside packages** and **only when the module is imported as part of a package** (not run directly as a script — a common `ImportError` cause, see CommonMistakes).

**Guidance:** prefer **absolute imports** for clarity (PEP 8). Use relative imports for intra-package references where they reduce coupling to the package's top-level name.

---

## 5. `__name__` and `__main__`

Every module has a `__name__` attribute:
- When **imported**, `__name__` is the module's name (`"mymodule"`).
- When **run directly** (`python mymodule.py`), `__name__` is `"__main__"`.

```python
def main():
    print("running as a program")

if __name__ == "__main__":     # runs ONLY when executed directly, not when imported
    main()
```

### Why this idiom exists / problem it solves
It lets a file be **both an importable module and a runnable script**. Code under the guard runs only when the file is executed directly — so importing the module (to reuse its functions) doesn't trigger the script behavior. Without it, `import mymodule` would run the whole script as a side effect.

```
   python mymodule.py     →  __name__ == "__main__"  → main() runs
   import mymodule         →  __name__ == "mymodule"  → main() does NOT run
```

### `python -m package` and `__main__.py`
Running `python -m package` executes the package's `__main__.py` (or a module's code as `__main__`). This is the proper way to run a package as an application and to run stdlib tools (`python -m pip`, `python -m http.server`, `python -m pytest`). It also fixes relative-import issues that arise from running a file directly.

```
mypackage/
├── __init__.py
├── __main__.py       ← run via: python -m mypackage
└── core.py
```

---

## 6. Circular imports

**Definition.** A circular import occurs when module A imports B and B imports A (directly or transitively). Because a module is added to `sys.modules` *before* its code finishes executing, a circular import can access a half-initialized module → `ImportError` or `AttributeError`.

```
   a.py:  import b        b.py:  import a
          b.thing()              a.thing()   ← a not fully loaded yet → error
```

**Fixes (in order of preference):**
1. **Restructure** — move shared code into a third module both import (usually the real fix; signals a design issue).
2. **Import inside the function** (lazy import) rather than at module top level — defers the import until call time, by which point both modules are loaded.
3. **Import the module, not names from it** (`import b; ... b.thing()` instead of `from b import thing`) — the module object exists even mid-initialization.

Circular imports are a **design smell** — usually two modules that should be one, or a missing abstraction.

---

## 7. Project structure — the `src/` layout

The professional standard for a distributable project:

```
myproject/
├── pyproject.toml           ← project metadata + build config (the manifest)
├── README.md
├── LICENSE
├── .gitignore
├── src/
│   └── mypackage/           ← the importable package lives under src/
│       ├── __init__.py
│       ├── core.py
│       └── __main__.py
├── tests/
│   └── test_core.py
└── docs/
```

**Why `src/`?** It prevents accidentally importing your package from the working directory instead of the *installed* version — so your tests run against what users will actually get. It forces you to install your package (`pip install -e .`) to import it, catching packaging bugs early. (The flat layout — package at the top level — also works and is common; `src/` is the safer default for libraries.)

---

## 8. Packaging with `pyproject.toml`

**Definition.** `pyproject.toml` (PEP 517/518/621) is the modern, standardized project manifest — it declares metadata, dependencies, and how to build the package. It replaces the legacy `setup.py`/`setup.cfg`.

```toml
[build-system]
requires = ["hatchling"]              # the build backend
build-backend = "hatchling.build"

[project]
name = "mypackage"
version = "0.1.0"
description = "A useful library"
readme = "README.md"
requires-python = ">=3.11"
license = { text = "MIT" }
authors = [{ name = "You", email = "you@example.com" }]
dependencies = ["requests>=2.31", "rich>=13"]

[project.optional-dependencies]
dev = ["pytest>=8", "ruff", "mypy"]

[project.scripts]
mytool = "mypackage.cli:main"         # creates a `mytool` command on install

[project.urls]
Homepage = "https://github.com/you/mypackage"
```

**Build backends:** `hatchling`, `setuptools`, `flit`, or `pdm` — the tool that turns your source into a distributable. `hatchling` and `setuptools` are the common choices.

---

## 9. Building and distributing

Two artifact types:
- **sdist** (`.tar.gz`) — a source distribution (the source + metadata; built on the user's machine).
- **wheel** (`.whl`) — a *built* distribution (pre-built, installs faster; the preferred format).

```bash
# Build both (using the standard `build` tool, or `uv build`)
python -m build            # → dist/mypackage-0.1.0.tar.gz and .whl
uv build                    # faster equivalent

# Install locally to test
pip install dist/mypackage-0.1.0-py3-none-any.whl
# Editable install for development (changes reflect immediately)
pip install -e .
```

---

## 10. Publishing to PyPI

**PyPI** (Python Package Index) is where `pip install X` gets packages. **TestPyPI** is a sandbox for practice.

```bash
pip install twine
# Publish to TestPyPI first (always practice here)
twine upload --repository testpypi dist/*
# Then the real PyPI
twine upload dist/*
```
Use an **API token** (not your password) for authentication. Modern CI uses **trusted publishing** (OIDC) to avoid storing tokens.

### Semantic Versioning (SemVer)
Version numbers `MAJOR.MINOR.PATCH`:
- **MAJOR** — incompatible/breaking API changes.
- **MINOR** — new backwards-compatible functionality.
- **PATCH** — backwards-compatible bug fixes.

`1.4.2` → bump to `2.0.0` for a breaking change, `1.5.0` for a new feature, `1.4.3` for a fix. Communicating change intent through versions is a contract with your users.

---

## Summary

- A **module** is a `.py` file; a **package** is a directory of modules (with `__init__.py` for regular packages).
- `import` = **check `sys.modules` cache → find via `sys.path`/finders → execute & cache → bind name**. Modules run **once**; imports are cached.
- Prefer **absolute imports**; **relative imports** (`.`, `..`) work only inside packages imported as packages.
- **`__name__ == "__main__"`** lets a file be both importable and runnable; `python -m package` runs a package via `__main__.py`.
- **Circular imports** arise from mutual dependencies (a design smell); fix by restructuring, lazy import, or importing the module not names.
- Use the **`src/` layout** for distributable projects.
- **`pyproject.toml`** is the modern manifest; **`python -m build`** produces an **sdist** + **wheel**; **twine** publishes to **PyPI** (practice on **TestPyPI**).
- Version with **SemVer** (MAJOR.MINOR.PATCH).

## Revision notes

1. Module = file; package = dir (+`__init__.py`).
2. Import: cache → find (sys.path) → execute once → bind; `sys.modules` caches.
3. Absolute imports preferred; relative (`.`,`..`) only inside packages.
4. `__name__=="__main__"` → runs only when executed directly; `python -m pkg` runs `__main__.py`.
5. Circular import = design smell; fix by restructure / lazy import / import module not name.
6. `pyproject.toml` = manifest; `build` → wheel+sdist; `twine` → PyPI (TestPyPI first).
7. SemVer: MAJOR (breaking) . MINOR (feature) . PATCH (fix).
