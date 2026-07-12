# Common Mistakes — Modules, Packages, Imports

What it looks like, why, and the fix.

---

## 1. `ModuleNotFoundError` — running from the wrong directory

```
ModuleNotFoundError: No module named 'mypackage'
```
**Why:** your package isn't on `sys.path`. Running a script from a different directory, or not installing the package, means Python can't find it.
**Fix:** install your project (`pip install -e .` with a `pyproject.toml`), run from the project root, or use `python -m package`. Avoid hacking `sys.path`.

---

## 2. Naming your file the same as a stdlib/third-party module

```python
# your file: random.py
import random          # ❌ imports YOUR file, not the stdlib random!
random.randint(1, 10)  # AttributeError: module 'random' has no attribute 'randint'
```
**Why:** your local `random.py` shadows the standard library because the script directory is first on `sys.path`.
**Fix:** never name files after known modules (`random.py`, `json.py`, `email.py`, `test.py`, `queue.py`). Rename it.

---

## 3. Circular imports

```
ImportError: cannot import name 'X' from partially initialized module 'a'
(most likely due to a circular import)
```
**Why:** A imports B which imports A; one module accesses the other before it's finished loading.
**Fix:** restructure (move shared code to a third module), or lazy-import inside the function, or `import module` (not `from module import name`). It's usually a design smell — the two modules probably want to be one or share a common base.

---

## 4. Relative import in a script run directly

```python
# mypkg/tool.py
from .utils import helper
```
```
python mypkg/tool.py
ImportError: attempted relative import with no known parent package
```
**Why:** running a file directly sets `__name__="__main__"` and no package context, so `.` has nothing to resolve against.
**Fix:** run it as a module — `python -m mypkg.tool` — or use an absolute import, or add a `__main__.py` and run `python -m mypkg`.

---

## 5. `from module import *`

```python
from numpy import *
from math import *
sqrt = "oops"      # which sqrt? namespace polluted; hard to trace
```
**Why:** wildcard imports dump unknown names into your namespace, shadowing builtins/each other and hiding origins.
**Fix:** `import numpy as np` and use `np.sqrt`. Reserve `*` for interactive use or curated `__all__` re-exports.

---

## 6. Forgetting `__init__.py` (when you need a regular package)

```python
import mypkg.core      # ModuleNotFoundError in some setups
```
**Why:** without `__init__.py`, older tooling / certain layouts don't treat the directory as a regular package (though namespace packages exist).
**Fix:** add an `__init__.py` (even empty) to make it an unambiguous regular package, unless you specifically want a namespace package.

---

## 7. Expecting a re-import to re-run the module

```python
import config       # runs config.py, reads a value
# ... edit config.py or change env ...
import config       # ❌ does NOT re-run — cached in sys.modules
```
**Why:** modules execute only once; the second import returns the cached object.
**Fix:** `importlib.reload(config)` to force re-execution (rare), or restart the process. Don't rely on re-import for fresh state.

---

## 8. Mutable module-level state as a "global"

```python
# state.py
cache = {}          # module-level mutable — shared everywhere it's imported
```
**Why:** because modules are singletons, this `cache` is shared across all importers — sometimes intended, often a surprise (hard-to-test global state).
**Fix:** be deliberate. If you want shared state, document it; if not, encapsulate in a class/function and pass it explicitly.

---

## 9. Hacking `sys.path` to make imports work

```python
import sys, os
sys.path.append(os.path.join(os.path.dirname(__file__), ".."))  # ❌ fragile
```
**Why:** it's brittle (breaks when files move), non-portable, and hides packaging problems.
**Fix:** structure a real package with `pyproject.toml` and `pip install -e .`. The import "just works" everywhere then.

---

## 10. Confusing `import a.b` binding

```python
import package.module
module.func()          # ❌ NameError — the bound name is `package`, not `module`
```
**Why:** `import a.b` binds the top name `a` (you access `a.b.func`). Only `from a import b` binds `b`.
**Fix:** `package.module.func()`, or `from package import module; module.func()`, or `import package.module as pm; pm.func()`.

---

## 11. Publishing without testing on TestPyPI

Uploading a broken package (bad metadata, missing files) straight to PyPI — and you **can't reuse a version number** once uploaded.
**Fix:** `twine check dist/*`, upload to **TestPyPI** first, install from there in a clean venv, *then* publish to real PyPI. Bump the version for any re-upload.

---

## 12. Version not bumped between releases

```
twine upload dist/*
# HTTPError 400: File already exists
```
**Why:** PyPI rejects re-uploading the same version.
**Fix:** bump the `version` in `pyproject.toml` (follow SemVer) before every release; rebuild.

---

## 13. Absolute import assuming the wrong top-level name

```python
from src.mypackage.core import thing   # ❌ 'src' is not the package name
```
**Why:** with a `src/` layout, the package is `mypackage` (installed), not `src.mypackage`.
**Fix:** `from mypackage.core import thing`. Install with `pip install -e .` so the package is importable by its real name.

---

## Debugging checklist

1. `ModuleNotFoundError`? → is the package installed / on `sys.path`? Run from project root or `pip install -e .`.
2. Weird `AttributeError` on a stdlib module? → you have a local file with the same name (shadowing).
3. `cannot import name ... partially initialized`? → circular import; restructure or lazy-import.
4. `attempted relative import with no known parent`? → run with `python -m package.module`.
5. Import changes not taking effect? → module cached; reload or restart.
6. `NameError` after `import a.b`? → the bound name is `a`, use `a.b.thing`.

## Root cause

Import bugs come from three roots: **the search path** (not installed / wrong cwd / shadowing), **the once-and-cached model** (`sys.modules` — reloads, circular imports, singletons), and **package context** (relative imports need a package; `src/` layout needs installation). Understand `sys.path` + `sys.modules` (see `04_Internals.md`) and package your project properly, and these disappear.
