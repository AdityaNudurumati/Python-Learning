# Interview Questions — Modules, Packages, Imports

🟢 easy · 🟡 medium · 🔴 hard.

---

## Conceptual

**🟢 Q1. Difference between a module and a package?**
> A module is a single `.py` file. A package is a directory of modules (and sub-packages); a "regular" package contains an `__init__.py`. Packages let you organize modules hierarchically and namespace them.

**🟡 Q2. What happens when you run `import foo`?**
> Python checks the `sys.modules` cache; if present, it binds the cached module. Otherwise it finds `foo` via finders on `sys.meta_path` (searching `sys.path`), gets a loader, creates the module object, inserts it into `sys.modules`, executes the module's top-level code once, and binds the name in the caller. Cached, so later imports don't re-run it.

**🟡 Q3. What is `sys.modules`?**
> A dict caching imported modules by name. It's why a module's code runs only once (later imports reuse the cached object), why modules act as singletons, and why circular imports can see a partially-initialized module.

**🟢 Q4. What does `if __name__ == "__main__":` do?**
> `__name__` is `"__main__"` when a file is run directly and the module's name when imported. The guard runs code only on direct execution — letting a file be both an importable module and a runnable script without side effects on import.

**🟡 Q5. Absolute vs relative imports?**
> Absolute imports use the full path from the top-level package (`from mypkg.utils import x`) — clear and preferred. Relative imports use dots relative to the current module's package (`from .utils import x`, `from ..data import y`) and only work inside a package imported as a package. Running a file directly breaks relative imports.

**🟡 Q6. What is a circular import and how do you fix it?**
> When module A imports B and B imports A (directly or transitively), one may access the other before it's fully loaded → ImportError/AttributeError. Fix by restructuring (shared code into a third module), lazy-importing inside a function, or importing the module rather than names from it. It's usually a design smell.

**🟡 Q7. Why does `python -m package` work when `python package/module.py` fails?**
> Running a file directly sets `__name__="__main__"` with no package context, so relative imports have nothing to resolve against. `python -m package.module` runs the module with its proper `__package__`, so relative imports work and `sys.path` includes the right root.

**🟢 Q8. What is `sys.path`?**
> The ordered list of directories Python searches for modules: the script's directory (or cwd), `PYTHONPATH` entries, then site-packages. First match wins. A wrong working directory or missing install causes `ModuleNotFoundError`.

**🟡 Q9. What is `__init__.py` for?**
> It marks a directory as a regular package and runs when the package is first imported. It's often used to re-export a curated public API (so users import from the top level) and to define `__all__`/`__version__`. Keep it lightweight — it runs on every import.

**🔴 Q10. Regular vs namespace packages?**
> A regular package has `__init__.py` (runs on import, single location). A namespace package (PEP 420) has no `__init__.py` and can span multiple directories on `sys.path` merged into one logical package — useful for splitting a package across distributions. Regular packages are the default; namespace packages for specific multi-part cases.

**🟡 Q11. What does `from module import *` do and why avoid it?**
> It binds all public names (or those in `__all__`) into the current namespace. Avoid it: it pollutes the namespace, can shadow builtins/other names, and hides where names came from. Use `import module as m` instead.

**🟡 Q12. What are the two package distribution formats?**
> An **sdist** (`.tar.gz`) is a source distribution built on the user's machine; a **wheel** (`.whl`) is a pre-built distribution that installs faster and is preferred. `python -m build` produces both.

**🟢 Q13. What is `pyproject.toml`?**
> The modern standardized project manifest (PEP 517/518/621): it declares metadata, dependencies, build backend, entry-point scripts, and optional extras. It replaces `setup.py`/`setup.cfg` for most projects.

**🟡 Q14. Explain semantic versioning.**
> `MAJOR.MINOR.PATCH`: bump MAJOR for incompatible/breaking changes, MINOR for backwards-compatible features, PATCH for backwards-compatible bug fixes. It communicates compatibility to users.

**🔴 Q15. Why do modules behave like singletons, and what's the risk?**
> Because `sys.modules` caches them and executes their code once, module-level state is shared across all importers. Benefit: a natural place for shared config/registries. Risk: hidden global state that's hard to test and reason about; mutations persist across the process.

---

## Practical / scenario

**🟡 Q16. You get `ModuleNotFoundError: No module named 'mypkg'`. How do you debug it?**
> Check whether the package is installed (`pip show mypkg`), whether you're running from the right directory, and inspect `sys.path`. The real fix is usually to package it (`pyproject.toml`) and `pip install -e .`, not to hack `sys.path`.

**🟡 Q17. Your `import random` suddenly fails with `AttributeError`. Why?**
> You likely have a local file named `random.py` shadowing the stdlib because the script directory is first on `sys.path`. Rename your file.

**🟡 Q18. How do you make your package installable and give it a CLI command?**
> Add a `pyproject.toml` with `[project]` metadata and a `[project.scripts]` entry (`mytool = "mypackage.cli:main"`). Then `pip install .` creates the `mytool` console command. Build with `python -m build`, publish with `twine`.

**🔴 Q19. How would you structure a library with a public API and internal helpers?**
> `src/mypackage/` with public modules and `_internal` (underscore-prefixed) helpers; re-export the public API in `__init__.py` with `__all__`; keep internals importable but not exported. Absolute imports internally; `pyproject.toml` for packaging.

**🟡 Q20. How do you publish to PyPI safely?**
> Build with `python -m build`, `twine check dist/*`, upload to **TestPyPI** and install in a clean venv to verify, then `twine upload dist/*` to real PyPI with an API token. Bump the version for any change (can't overwrite a released version).

---

## Rapid-fire

| Q | A |
|---|---|
| module = | one .py file |
| package = | dir + `__init__.py` |
| import cache | `sys.modules` |
| search path | `sys.path` |
| `__name__` when run directly | `"__main__"` |
| run a package | `python -m pkg` |
| preferred imports | absolute |
| `.` in imports means | current package |
| circular import fix | restructure / lazy import |
| modern manifest | `pyproject.toml` |
| built distribution | wheel (`.whl`) |
| publish tool | `twine` |
| practice index | TestPyPI |
| versioning scheme | SemVer |
| dynamic import | `importlib.import_module` |

---

## Practice protocol
Drill Q2 (import sequence), Q4 (`__main__`), Q6 (circular imports), and Q7 (`-m`) — these are the conceptual staples. Be able to *walk through* structuring and publishing a package (Q18/Q20) end to end, since backend/tooling roles ask you to package something live.
