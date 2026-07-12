# Internals — Modules, Packages, Imports

The import machinery in detail: `sys.modules`, `sys.path`, finders, loaders, and what a module object actually is.

---

## 1. A module is an object

An imported module is a `module` object whose attributes are its top-level names:

```python
import json
print(type(json))           # <class 'module'>
print(json.__name__)        # 'json'
print(json.__file__)        # path to json/__init__.py
print(json.__package__)     # 'json'
print([n for n in dir(json) if not n.startswith("_")][:5])  # its public names
print(json.__dict__.keys()) # the module's namespace (a dict)
```
Module-level names live in `module.__dict__` — a namespace (Module 01). `import json; json.loads` is a dict lookup in that namespace.

---

## 2. `sys.modules` — the import cache

```python
import sys
print(len(sys.modules))          # dozens already loaded at startup
import mymod                       # runs mymod's code, adds to sys.modules
print("mymod" in sys.modules)     # True
del sys.modules["mymod"]           # force re-import next time (rarely needed)
import importlib
importlib.reload(mymod)            # re-execute the module's code
```
**The cache is why:**
- Importing a module executes it **once**; later imports reuse the cached object.
- Modules are natural **singletons** — module-level state persists across imports.
- **Circular imports** can see a *partially built* module: the module is inserted into `sys.modules` before its body finishes running, so a mutual import may find it half-initialized.

---

## 3. `sys.path` — where modules are found

```python
import sys
for p in sys.path:
    print(p)
```
Order (first match wins):
1. Directory of the entry script (or `''`/cwd interactively).
2. `PYTHONPATH` env var entries.
3. The interpreter's default paths + `site-packages` (where pip installs).

`sys.path` is just a list — you *can* mutate it, but doing so in code is fragile (see Best Practices; prefer proper installs / `pip install -e .`). It's why "run from the wrong directory" causes `ModuleNotFoundError`: your package isn't on the path.

---

## 4. The import protocol: finders and loaders

`import foo` delegates to `importlib`, which walks **`sys.meta_path`** — a list of **finders**. Each finder answers "can I locate `foo`?" and, if so, returns a **loader** (packaged in a *module spec*). The loader then creates and executes the module.

```
   import foo
       │
       ▼
   sys.meta_path finders (in order):
     1. BuiltinImporter    → built-in C modules (sys, math)
     2. FrozenImporter     → frozen modules
     3. PathFinder         → searches sys.path entries via path hooks
       │
       ▼ (found → returns a ModuleSpec with a loader)
   loader.create_module() → loader.exec_module()  (runs the code)
       │
       ▼
   module added to sys.modules, name bound in caller
```

```python
import importlib.util
spec = importlib.util.find_spec("json")
print(spec.name)          # 'json'
print(spec.origin)        # path to the source
print(spec.loader)        # the loader object
```

**Path-based finding** uses **path entry finders** and **path hooks** to handle directories, zip files, etc. This pluggable architecture (PEP 302/451) is why tools can add custom importers (importing from URLs, encrypted files, databases).

---

## 5. Regular vs namespace packages

- **Regular package**: a directory with `__init__.py`. On import, `__init__.py` runs; the package has a single `__file__`/`__path__`.
- **Namespace package** (PEP 420): a directory *without* `__init__.py`. Python can merge multiple directories on `sys.path` into one logical package — its `__path__` spans several locations, and it has **no** `__init__.py` to run.

```python
import mypkg
print(mypkg.__path__)      # list of directories the package spans
```
Namespace packages let large projects split one package (`company.tools`, `company.data`) across separate installs. Regular packages are simpler and the default for most projects.

---

## 6. `.pyc` bytecode cache (revisited)

```
mypkg/
├── module.py
└── __pycache__/
    └── module.cpython-312.pyc      # cached compiled bytecode
```
On first import, the loader compiles `module.py` → bytecode and writes the `.pyc` (tagged by interpreter version). On later imports, if the source's hash/mtime is unchanged, it loads the `.pyc` directly, skipping compilation. Only *imported* modules are cached, not the top-level script. (Module 00 §5.)

---

## 7. What `from x import y` compiles to

```python
import dis
dis.dis("from math import sqrt")
```
```
  IMPORT_NAME  math          # import the module (via the machinery above)
  IMPORT_FROM  sqrt          # get attribute 'sqrt' from it
  STORE_NAME   sqrt          # bind 'sqrt' locally
```
`import math` compiles to `IMPORT_NAME math; STORE_NAME math`. So `from x import y` still imports the whole module `x` (running its code and caching it) — it just binds a specific attribute instead of the module. There's no "partial import" that avoids running `x`.

---

## 8. Relative imports resolve via `__package__`

A relative import (`from . import sibling`) is resolved using the module's `__package__`/`__name__`. If a module is run *directly* (`python mymod.py`), its `__name__` is `"__main__"` and `__package__` is `None`/empty — so relative imports fail with *"attempted relative import with no known parent package."* Running via `python -m package.module` sets `__package__` correctly, which is why `-m` fixes relative-import errors.

```python
# inside a package module:
print(__name__)        # 'mypkg.core'
print(__package__)     # 'mypkg'   → '.' resolves to mypkg
```

---

## 9. Import time cost and lazy importing

Every top-level `import` runs the imported module's code at *import time* — heavy libraries (`pandas`, `torch`) can add seconds to startup. Techniques:
- **Lazy import**: import inside the function that needs it, so the cost is paid only if/when used (also breaks some circular imports).
- **`importlib.import_module(name)`**: import by string at runtime (plugins, dynamic dispatch).
- Modern tools (and PEP 690 discussions) explore lazy imports at the language level.

```python
import importlib
mod = importlib.import_module("json")     # dynamic import by name
```

---

## Summary

- A module is a **`module` object**; its top-level names live in `module.__dict__`.
- **`sys.modules`** caches modules → executed once, singletons, and the reason circular imports can see half-built modules.
- **`sys.path`** (script dir → PYTHONPATH → site-packages) is where modules are found; wrong cwd → `ModuleNotFoundError`.
- Import protocol: **finders** on `sys.meta_path` locate a module (returning a spec+**loader**); the loader **execs** it. Pluggable (PEP 451).
- **Regular packages** run `__init__.py`; **namespace packages** (no `__init__.py`) span multiple dirs.
- `from x import y` still **imports and runs** module `x`, then binds attribute `y`.
- Relative imports resolve via **`__package__`**; running a file directly breaks them (use `python -m`).
- Heavy imports cost startup time; use **lazy imports** / `importlib.import_module`.

## Revision notes

1. Module object; names in `module.__dict__`.
2. `sys.modules` = cache → once, singleton, circular-import half-state.
3. `sys.path` order; wrong dir → ModuleNotFoundError.
4. Finders (`sys.meta_path`) find → loader execs the module.
5. `from x import y` runs all of `x`, then binds `y`.
6. Relative imports need a package context (`__package__`); `-m` provides it.
7. Lazy import to defer cost / break cycles.
