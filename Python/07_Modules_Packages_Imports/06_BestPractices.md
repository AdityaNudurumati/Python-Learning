# Best Practices — Modules, Packages, Imports

How to organize, import, and ship Python code professionally.

---

## 1. Use the `src/` layout for anything distributable

Put your package under `src/mypackage/`. It prevents accidental imports from the working directory, forces you to install the package to test it (`pip install -e .`), and catches packaging bugs before your users do. Flat layout is fine for tiny scripts; `src/` is the safe default for libraries.

## 2. Prefer absolute imports

```python
from mypackage.data.loader import load     # ✅ clear, unambiguous
```
Absolute imports read clearly and don't break when files move within the package. Use relative imports (`from .utils import x`) only for tight intra-package references, and keep them shallow (`.` and `..`, rarely deeper).

## 3. Never use `from module import *`

It pollutes the namespace and hides where names come from. `import numpy as np`; use `np.array`. If you must export a curated set from a package, define `__all__` and let users opt in.

## 4. Keep imports at the top, grouped and ordered

Per PEP 8, group imports: **stdlib**, then **third-party**, then **local** — each group alphabetized, separated by a blank line. Let `ruff`/`isort` enforce it automatically.
```python
import os
import sys

import numpy as np
import requests

from mypackage.core import run
```
Reserve function-level (lazy) imports for breaking cycles or deferring heavy/optional dependencies.

## 5. Make `__init__.py` a deliberate public API

Use it to re-export the names you want users to import from the top level, and define `__all__` and `__version__`. Keep heavy work *out* of `__init__.py` (it runs on every import) — no expensive computation or side effects at import time.
```python
# mypackage/__init__.py
from .core import MainClass
__all__ = ["MainClass"]
__version__ = "1.2.0"
```

## 6. Always guard runnable code with `if __name__ == "__main__":`

So a file can be imported without executing its script behavior. Keep the guarded block tiny — call a `main()` function so the logic stays importable and testable.

## 7. Provide a `__main__.py` for runnable packages

Let users run your package with `python -m mypackage`. This is more robust than `python path/to/script.py` (fixes relative imports) and is how professional tools are invoked.

## 8. Don't hack `sys.path`

If imports "only work" after appending to `sys.path`, your project isn't packaged correctly. Fix the structure and `pip install -e .` instead. `sys.path` manipulation is brittle and non-portable.

## 9. Avoid circular imports by design

They signal that two modules are too entangled. Extract shared code into a lower-level module both depend on, or invert a dependency (pass an object in rather than importing it). Lazy imports are a band-aid, not a cure.

## 10. Use `pyproject.toml` (not `setup.py`)

The modern standard. Declare metadata, dependencies, entry-point scripts, and optional dev extras there. Pick a build backend (`hatchling` or `setuptools`). Keep `setup.py` only for legacy/complex C-extension builds.

## 11. Pin dependencies for apps; range for libraries

- **Applications** (deployed): pin exact versions via a lockfile (`uv.lock`/`poetry.lock`) for reproducibility.
- **Libraries** (published): use *ranges* (`requests>=2.31,<3`) so they compose with other packages in users' environments. Over-pinning a library causes dependency conflicts downstream.

## 12. Version with SemVer and keep a changelog

`MAJOR.MINOR.PATCH`: bump MAJOR for breaking changes, MINOR for features, PATCH for fixes. Maintain a `CHANGELOG.md`. Your version number is a promise to users about compatibility.

## 13. Test on TestPyPI before PyPI

Always `twine check dist/*`, upload to TestPyPI, install in a clean venv, verify it works — *then* publish to PyPI. You can't overwrite a released version, so a mistake means burning a version number.

## 14. Name things to avoid collisions

Don't name modules after stdlib/popular packages (`random.py`, `email.py`, `test.py`). Choose a distinct, available name for your PyPI package (check PyPI first). Use a namespace (`yourorg-tool`) if the plain name is taken.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| `sys.path.append(...)` hacks | `pip install -e .` + `src/` layout |
| `from x import *` | `import x as short` / `__all__` |
| relative import in a run-directly script | `python -m package.module` |
| heavy work in `__init__.py` | keep it light; lazy-load |
| naming a file `random.py`/`json.py` | distinct names |
| circular imports | restructure / shared module |
| `setup.py` for new projects | `pyproject.toml` |
| over-pinning a library's deps | version ranges |
| publishing straight to PyPI | TestPyPI first, `twine check` |
| script logic at top level | `main()` under `if __name__ == "__main__"` |

## The senior mindset

Good project structure is invisible when it works and agonizing when it doesn't. Senior engineers treat their code as a **package from day one** — proper layout, `pyproject.toml`, absolute imports, a clean `__init__.py` API — so it installs, tests, and ships without surprises. They understand `sys.path` and `sys.modules` well enough to debug any import error in seconds, and they design module boundaries to avoid circular dependencies rather than patching them. The payoff: code that a teammate can `pip install` and use immediately, and a library others can build on — the mark of engineering, not scripting.
