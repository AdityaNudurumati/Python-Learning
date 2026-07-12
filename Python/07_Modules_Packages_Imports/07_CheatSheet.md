# Cheat Sheet — Modules, Packages, Imports

---

## Import forms
```python
import mod                    # bind 'mod'; use mod.x
import mod as m               # alias
import pkg.sub                # bind 'pkg'; use pkg.sub.x
from mod import x, y          # bind x, y
from mod import x as z        # alias a name
from pkg import sub           # bind 'sub'
from mod import *             # AVOID — pollutes namespace
```

## Module vs package
```
module   = one .py file
package  = directory + __init__.py (regular)  |  no __init__.py (namespace)
```

## __init__.py (public API)
```python
from .core import MainClass       # re-export for clean top-level import
__all__ = ["MainClass"]           # controls `from pkg import *`
__version__ = "1.0.0"
# keep it LIGHT — runs on every import
```

## Absolute vs relative
```python
# absolute (preferred)
from mypkg.data.loader import load
# relative (inside packages only)
from .utils import helper         # . = current package
from ..data import loader         # .. = parent
from . import sibling             # sibling module
```
Relative imports need a package context → run with `python -m pkg.mod`, not `python mod.py`.

## __name__ / __main__
```python
if __name__ == "__main__":        # runs only when executed directly
    main()
# imported → __name__ == 'modname'  → guard block skipped
```
```
mypkg/__main__.py  →  python -m mypkg   (run a package as an app)
```

## The import sequence
```
import foo → check sys.modules cache → find via sys.path/finders
           → execute module ONCE → cache in sys.modules → bind name
```

## Inspecting
```python
import sys
sys.path                      # search dirs (script → PYTHONPATH → site-packages)
sys.modules                   # cache: name → module object
mod.__name__ __file__ __package__ __dict__
import importlib
importlib.reload(mod)         # re-run a module
importlib.import_module("json")   # dynamic import by string
from importlib import metadata
metadata.version("pytest")
```

## src/ layout (distributable)
```
myproj/
├── pyproject.toml
├── README.md · LICENSE · .gitignore
├── src/mypackage/
│   ├── __init__.py
│   ├── core.py
│   └── __main__.py
└── tests/
```

## pyproject.toml (minimal)
```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "mypackage"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["requests>=2.31"]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy"]

[project.scripts]
mytool = "mypackage.cli:main"     # creates a console command
```

## Build & install & publish
```bash
pip install -e .                  # editable dev install
python -m build                    # → dist/*.whl + *.tar.gz  (or: uv build)
pip install dist/pkg-0.1.0-*.whl   # install the wheel
twine check dist/*                 # validate
twine upload --repository testpypi dist/*   # TestPyPI (practice)
twine upload dist/*                # real PyPI
```

## Artifact types
```
sdist  (.tar.gz) = source distribution (built on user's machine)
wheel  (.whl)    = built distribution (installs faster; preferred)
```

## SemVer
```
MAJOR.MINOR.PATCH
  │     │     └ backwards-compatible bug fix
  │     └────── backwards-compatible new feature
  └──────────── incompatible / breaking change
```

## Circular import fixes
1. Restructure → shared code into a 3rd module (best).
2. Lazy import inside the function.
3. `import module` not `from module import name`.

## Gotchas
- `ModuleNotFoundError` → not installed / wrong cwd / `pip install -e .`.
- Local `random.py` shadows stdlib → rename.
- Relative import run directly → `python -m pkg.mod`.
- Re-import won't re-run → `importlib.reload`.
- `import a.b` binds `a` (use `a.b.x`); `from a import b` binds `b`.
- Can't overwrite a PyPI version → bump SemVer.

## 30-second interview answer — "what happens on `import foo`?"
> "Python first checks `sys.modules` — if `foo` is already cached, it just binds it. Otherwise it searches for `foo` by walking the finders on `sys.meta_path`, which search `sys.path` (script dir, PYTHONPATH, site-packages). A finder returns a loader; the loader creates the module object, inserts it into `sys.modules`, and executes the module's top-level code once. Finally the name `foo` is bound in the importing namespace. Because it's cached, later imports don't re-run the code — which is why modules are effectively singletons and why circular imports can see a half-initialized module."
