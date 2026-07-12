# Examples — Modules, Packages, Imports

Type/build each. Some examples require creating real files — do it; packaging is learned by doing.

---

## 1. A module and importing it

```python
# --- file: geometry.py ---
PI = 3.14159
def circle_area(r): return PI * r * r
def square_area(s): return s * s
if __name__ == "__main__":
    print("run directly:", circle_area(2))

# --- file: main.py ---
import geometry
print(geometry.circle_area(3))        # 28.27431
from geometry import square_area
print(square_area(4))                 # 16
import geometry as geo
print(geo.PI)                         # 3.14159
```
Run `python geometry.py` → prints the "run directly" line. Run `python main.py` → it does *not* (the guard).

## 2. Building a package

```
mypkg/
├── __init__.py
├── core.py
└── utils.py
```
```python
# --- mypkg/core.py ---
from .utils import shout            # relative import (sibling module)
def greet(name): return shout(f"hello {name}")

# --- mypkg/utils.py ---
def shout(s): return s.upper() + "!"

# --- mypkg/__init__.py ---
from .core import greet             # re-export for a clean top-level API
__all__ = ["greet"]
__version__ = "0.1.0"
```
```python
# --- from outside, after installing or from parent dir ---
import mypkg
print(mypkg.greet("ada"))           # HELLO ADA!
print(mypkg.__version__)            # 0.1.0
from mypkg.core import greet         # absolute import also works
```

## 3. The `__name__ == "__main__"` idiom

```python
# --- calc.py ---
def add(a, b): return a + b

def main():
    import sys
    print(add(int(sys.argv[1]), int(sys.argv[2])))

if __name__ == "__main__":
    main()                          # only when run as a script
```
```bash
python calc.py 3 4      # 7
# but `import calc` does NOT run main()
```
```python
import calc
print(calc.__name__)                # 'calc'  (not '__main__')
print(calc.add(2, 2))               # 4  — reuse without side effects
```

## 4. Inspecting the import system

```python
import sys
print(sys.path[:3])                 # first search dirs
import json
print("json" in sys.modules)        # True — cached
print(sys.modules["json"] is json)  # True

# modules run only once:
# --- once.py ---  (contains: print("loading once"))
import once      # prints "loading once"
import once      # prints NOTHING — cached
```

## 5. Absolute vs relative imports

```
project/
└── shop/
    ├── __init__.py
    ├── cart.py
    ├── payment.py
    └── db/
        ├── __init__.py
        └── orders.py
```
```python
# --- shop/cart.py ---
from shop.payment import charge         # absolute
from .payment import charge             # relative (same package)
from .db.orders import save_order       # relative (sub-package)

# --- shop/db/orders.py ---
from ..payment import refund            # relative (parent package)
```

## 6. Running a package with `python -m`

```
app/
├── __init__.py
├── __main__.py
└── core.py
```
```python
# --- app/__main__.py ---
from app.core import run
if __name__ == "__main__":
    run()

# --- app/core.py ---
def run(): print("app running")
```
```bash
python -m app          # app running   (runs __main__.py, fixes relative imports)
```

## 7. Circular import — the problem and a fix

```python
# --- a.py (BROKEN) ---
from b import beta
def alpha(): return "alpha " + beta()

# --- b.py (BROKEN) ---
from a import alpha            # circular! a isn't finished loading
def beta(): return "beta"
# import a → ImportError: cannot import name 'alpha' from partially initialized module
```
Fix by lazy import (import inside the function):
```python
# --- b.py (FIXED) ---
def beta():
    from a import alpha        # deferred until called; a is loaded by then
    return "beta"
```
Better fix: move `beta` (or the shared piece) into a third module both import.

## 8. `__all__` controls `import *`

```python
# --- api.py ---
def public_fn(): return "public"
def _private_fn(): return "private"
__all__ = ["public_fn"]        # only this is exported by *

# --- consumer ---
from api import *
print(public_fn())             # works
# print(_private_fn())         # NameError — not exported
```

## 9. A minimal distributable project (files to create)

```
mytool/
├── pyproject.toml
├── README.md
├── LICENSE
├── src/
│   └── mytool/
│       ├── __init__.py
│       ├── cli.py
│       └── __main__.py
└── tests/
    └── test_cli.py
```
```toml
# --- pyproject.toml ---
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "mytool"
version = "0.1.0"
description = "A tiny CLI tool"
readme = "README.md"
requires-python = ">=3.11"
dependencies = []

[project.scripts]
mytool = "mytool.cli:main"     # `mytool` command created on install
```
```python
# --- src/mytool/cli.py ---
def main():
    print("mytool works!")

# --- src/mytool/__main__.py ---
from mytool.cli import main
if __name__ == "__main__":
    main()
```

## 10. Build, install, run

```bash
# from the project root, in a venv
pip install -e .            # editable install (dev)
mytool                       # mytool works!   (the console script)
python -m mytool             # mytool works!   (via __main__.py)

python -m build              # build wheel + sdist into dist/
ls dist/                     # mytool-0.1.0-py3-none-any.whl  mytool-0.1.0.tar.gz

pip install dist/mytool-0.1.0-py3-none-any.whl   # install the built wheel
```

## 11. Publishing (dry run to TestPyPI)

```bash
pip install twine
twine check dist/*                                  # validate metadata
twine upload --repository testpypi dist/*           # upload to the sandbox
# then, from anywhere:
pip install --index-url https://test.pypi.org/simple/ mytool
```

## 12. Inspecting a package's metadata

```python
from importlib import metadata
print(metadata.version("pytest"))          # the installed version
print(metadata.metadata("pytest")["Name"]) # package name
for dist in metadata.distributions():
    print(dist.metadata["Name"])           # list installed packages
```

---

## Predict-then-run challenge

```python
# once.py contains only: print("side effect!")
import once      # prints "side effect!"
import once      # prints nothing (cached in sys.modules)

# in a module run directly:
print(__name__)              # '__main__'
# in the same module imported:
# import thismod → thismod.__name__ == 'thismod'

import sys
before = len(sys.modules)
import math
after = len(sys.modules)
print(after >= before)       # True — math added to the cache
```
