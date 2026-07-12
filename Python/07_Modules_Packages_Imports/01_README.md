# Module 07 — Modules, Packages, Imports

> **Goal:** Understand how Python code is *organized*, *found*, *loaded*, and *shared* — from a single `.py` module to a multi-package project to a library published on PyPI. Master the import system (`sys.modules`, the search path, finders/loaders), absolute vs relative imports, the `__name__ == "__main__"` idiom, and modern packaging with `pyproject.toml`. This is the difference between a pile of scripts and a real, installable, distributable project.

---

## Why this module exists

Every non-trivial program spans many files. How Python finds and loads them — and how you package your own code so others (or a Docker container, or `pip`) can install it — is a constant source of confusion (`ModuleNotFoundError`, circular imports, "works in my folder but not when installed"). This module demystifies the import machinery and teaches the modern, professional packaging workflow. Every library you import (`numpy`, `torch`, `requests`) is a package built with these exact mechanics; understanding them lets you structure, ship, and debug real projects.

---

## Learning objectives

By the end you will be able to:

1. Distinguish a **module** from a **package** and create both.
2. Explain the **import system**: the search path (`sys.path`), `sys.modules` cache, finders and loaders.
3. Use **absolute vs relative** imports correctly and know when each applies.
4. Use `__init__.py`, `__all__`, and understand **namespace packages**.
5. Explain and use the **`__name__ == "__main__"`** idiom.
6. Diagnose and fix **`ModuleNotFoundError`** and **circular imports**.
7. Structure a project with the **`src/` layout**.
8. Build a distributable package with **`pyproject.toml`** → wheel + sdist.
9. **Publish** to TestPyPI/PyPI and version with **semantic versioning**.
10. Run code as a script vs a module (`python -m package`).

---

## Prerequisites

- [Module 00](../00_Python_for_AI_Engineers/) (interpreter, `.pyc` cache), [Module 03](../03_Functions/), [Module 05](../05_Object_Oriented_Programming/).

---

## Concept map

```
                    MODULES · PACKAGES · IMPORTS
                               │
      ┌───────────────┬────────┼──────────┬──────────────────┐
      ▼               ▼        ▼          ▼                  ▼
   THE UNITS     THE IMPORT  IMPORT     PROJECT           PACKAGING &
                 SYSTEM      STYLES     STRUCTURE         PUBLISHING
  ┌──────────┐  ┌─────────┐ ┌────────┐ ┌───────────┐   ┌────────────┐
  │ module   │  │sys.path │ │absolute│ │src/ layout│   │pyproject   │
  │ package  │  │sys.     │ │relative│ │__init__.py│   │  .toml     │
  │__init__  │  │ modules │ │__all__ │ │__main__.py│   │build wheel │
  │__name__/ │  │finders/ │ │        │ │python -m  │   │sdist       │
  │__main__  │  │ loaders │ │circular│ │           │   │PyPI/TestPyPI│
  │          │  │.pyc     │ │imports │ │           │   │semver      │
  └──────────┘  └─────────┘ └────────┘ └───────────┘   └────────────┘
```

---

## How to work through this module (numbered = study order)

| Order | File | Focus |
|-------|------|-------|
| 1 | `01_README.md` | This overview. |
| 2 | `02_Theory.md` | Modules, packages, import system, packaging. |
| 3 | `03_Examples.md` | Build a package; import it every way. |
| 4 | `04_Internals.md` | `sys.modules`, finders/loaders, import machinery. |
| 5 | `05_CommonMistakes.md` | Circular imports, ModuleNotFoundError, `__init__` traps. |
| 6 | `06_BestPractices.md` | Layout, import style, packaging hygiene. |
| 7 | `07_CheatSheet.md` | Import + packaging command reference. |
| 8 | `08_InterviewQuestions.md` | Import system, `__main__`, packaging. |
| 9 | `09_CodingExercises.md` | Build packages + a publishable library. |
| 10 | `10_CapstoneProjects.md` | Build & publish the "CLI Toolkit" capstone. |
| 11 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 07 when you can, without notes:

1. Create a package with subpackages and import across them with absolute + relative imports.
2. Explain what happens, step by step, when you run `import foo` (path search → cache → load → bind).
3. Diagnose and fix a circular import and a `ModuleNotFoundError`.
4. Explain the `__name__ == "__main__"` idiom and `python -m package`.
5. Build a wheel from a `pyproject.toml` and (dry-run) publish to TestPyPI.

Tick Module 07 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
