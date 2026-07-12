# Examples — Python for AI Engineers

Every command here is meant to be **typed into your terminal**, not read. This module's examples are about setting up your real, professional workshop. Do them on your actual machine (Windows shown first, since that's your platform; macOS/Linux noted).

> Convention: lines starting with `$` (or `PS>` on Windows PowerShell) are terminal commands. Lines starting with `>>>` are typed inside the Python REPL.

---

## 1. Installing Python the right way

**Do NOT** rely on the Python that ships with your OS. Install a modern version deliberately.

### Windows (recommended: official installer or `winget`)
```powershell
# Option A: winget (built into Windows 11)
PS> winget install Python.Python.3.12

# Option B: download from python.org and CHECK "Add python.exe to PATH"

# Verify:
PS> python --version
Python 3.12.x
PS> py --version          # the Windows 'py' launcher, lets you pick versions
```

### macOS / Linux
```bash
# macOS (Homebrew)
$ brew install python@3.12

# Ubuntu/Debian
$ sudo apt update && sudo apt install python3.12 python3.12-venv

$ python3 --version
```

> **Best practice for AI work:** many engineers manage *multiple* Python versions with a version manager (`pyenv` on mac/Linux, `py` launcher on Windows, or `uv python install`). You'll want this the day a library only supports 3.11.

---

## 2. The REPL — your instant laboratory

The REPL (Read-Eval-Print Loop) executes code interactively. It *is* the source→bytecode→VM pipeline, running one line at a time.

```powershell
PS> python
```
```python
>>> 1 + 2
3
>>> name = "AI Engineer"
>>> print(f"Hello, {name}")
Hello, AI Engineer
>>> import sys
>>> sys.version           # exactly which Python is running
'3.12.x ...'
>>> import this           # The Zen of Python — read it, it's the culture
>>> exit()                # or Ctrl-Z then Enter (Windows) / Ctrl-D (mac/Linux)
```

**Why it matters for AI:** you constantly poke at objects — `tensor.shape`, `df.head()`, `type(x)`. The REPL (and its cousin Jupyter) is where that exploration lives.

---

## 3. Running a script

Create `hello.py`:
```python
# hello.py
def main() -> None:
    print("Hello from a real script")

if __name__ == "__main__":   # explained fully in Module 07 — run only when executed directly
    main()
```
Run it:
```powershell
PS> python hello.py
Hello from a real script
```

After running an *imported* module you'll see a `__pycache__/` folder appear with a `.pyc` — that's the cached bytecode from Theory §5.

---

## 4. Virtual environments — the single most important habit

**The problem:** Project A needs `numpy==1.24`, Project B needs `numpy==2.0`. Install globally and they collide. A **virtual environment** is an isolated folder with its own Python and its own packages.

```
  GLOBAL PYTHON (never install project packages here!)
        │
        ├── project_a/  → .venv/  (numpy 1.24, torch 2.1)   ← isolated
        └── project_b/  → .venv/  (numpy 2.0,  torch 2.5)   ← isolated
```

### Using the built-in `venv`
```powershell
# Create a project and its environment
PS> mkdir my_ai_project ; cd my_ai_project
PS> python -m venv .venv

# Activate it (Windows PowerShell)
PS> .venv\Scripts\Activate.ps1
# If blocked by execution policy, run once (as your user):
PS> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

# macOS/Linux:
$ source .venv/bin/activate

# Your prompt now shows (.venv). Confirm isolation:
(.venv) PS> python -c "import sys; print(sys.prefix)"   # points inside .venv

# Install into the isolated env
(.venv) PS> pip install numpy
(.venv) PS> python -c "import numpy; print(numpy.__version__)"

# Leave it
(.venv) PS> deactivate
```

> **Rule:** one virtual environment per project. Never `pip install` into your global Python. Add `.venv/` to `.gitignore`.

---

## 5. `pip` — the package installer

```powershell
(.venv) PS> pip install pandas               # install
(.venv) PS> pip install "numpy>=1.24,<2.0"   # version constraints
(.venv) PS> pip install --upgrade pandas     # upgrade
(.venv) PS> pip uninstall pandas             # remove
(.venv) PS> pip list                         # what's installed
(.venv) PS> pip show numpy                   # details of one package

# Reproducibility: freeze exact versions, then reinstall elsewhere
(.venv) PS> pip freeze > requirements.txt
(.venv) PS> pip install -r requirements.txt
```

`requirements.txt` might look like:
```
numpy==1.26.4
pandas==2.2.2
```
This file is how a teammate (or a Docker container) reproduces your exact environment.

---

## 6. `conda` — environments + non-Python dependencies

Conda (via Miniconda/Anaconda) manages Python *and* system libraries (CUDA, MKL). Popular in data science because it solves the "install the right CUDA for this GPU" pain.

```bash
$ conda create -n aienv python=3.12       # create named env
$ conda activate aienv
(aienv)$ conda install numpy pandas scikit-learn
(aienv)$ conda install -c conda-forge jupyterlab
(aienv)$ conda env export > environment.yml   # reproducibility
(aienv)$ conda deactivate
$ conda env create -f environment.yml          # recreate elsewhere
```

> **pip vs conda:** conda resolves non-Python system deps and is common on GPU/data-science machines. pip is universal and lighter. You can use pip *inside* a conda env (install conda packages first, then pip for the rest).

---

## 7. `uv` — the modern, fast tool (Rust-powered)

`uv` (from Astral, makers of `ruff`) is a blazing-fast replacement for `pip`+`venv`+`pip-tools`, written in Rust. It's rapidly becoming the industry default.

```powershell
# Install uv (Windows)
PS> winget install astral-sh.uv
# or: powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# Start a project (creates pyproject.toml, .venv, lockfile)
PS> uv init my_project ; cd my_project

# Add dependencies (fast, resolves + locks automatically)
PS> uv add numpy pandas

# Run code in the env without manual activation
PS> uv run python hello.py

# Reproduce exactly from the lockfile
PS> uv sync

# Even install & pin Python versions
PS> uv python install 3.12
```

> **Why uv matters:** it's 10–100× faster than pip and unifies environment + dependency + Python-version management. For new projects in 2026, reach for `uv` first.

---

## 8. `poetry` — dependency management + packaging

Poetry manages dependencies and *builds/publishes* packages, using `pyproject.toml` and a lockfile.

```bash
$ pipx install poetry            # pipx keeps tools isolated
$ poetry new my_package          # scaffold a package project
$ cd my_package
$ poetry add requests            # add a dependency (updates pyproject + lock)
$ poetry add --group dev pytest  # dev-only dependency
$ poetry install                 # install everything from the lock
$ poetry run pytest              # run inside the env
$ poetry build                   # build wheel/sdist
$ poetry publish                 # publish to PyPI (Module 07)
```

> **Which tool?** For AI/data work in 2026: **`uv`** for speed and general projects, **`conda`** when you fight CUDA/system libs, **`poetry`** when you're publishing a library. All four solve "isolate + reproduce." Pick one per project and be consistent.

---

## 9. `pyproject.toml` — the modern project manifest

The single config file for modern Python projects (PEP 518/621). One example that most later modules will resemble:

```toml
[project]
name = "my-ai-project"
version = "0.1.0"
description = "A learning project"
requires-python = ">=3.11"
dependencies = ["numpy>=1.26", "pandas>=2.2"]

[project.optional-dependencies]
dev = ["pytest>=8", "ruff>=0.5", "mypy>=1.10", "black>=24"]

[tool.ruff]
line-length = 88
target-version = "py312"

[tool.black]
line-length = 88

[tool.mypy]
strict = true
```

---

## 10. Formatting, linting, typing — the quality trio

Install and run the tools every professional Python codebase uses.

```powershell
(.venv) PS> pip install ruff black mypy

# FORMAT: black rewrites your code to a canonical style (no debates)
(.venv) PS> black hello.py

# LINT: ruff catches bugs, unused imports, style issues — extremely fast
(.venv) PS> ruff check hello.py
(.venv) PS> ruff check --fix hello.py     # auto-fix what it can

# TYPE-CHECK: mypy verifies your type hints are consistent
(.venv) PS> mypy hello.py
```

Example the tools care about:
```python
# Before ruff/black: messy, unused import, no types
import os,sys
def add(a,b):return a+b

# After: clean, typed, formatted
def add(a: int, b: int) -> int:
    return a + b
```

Run `mypy` on a type error and see it catch bugs *before* runtime:
```python
def greet(name: str) -> str:
    return "Hi " + name

greet(42)   # mypy error: Argument 1 has incompatible type "int"; expected "str"
```

---

## 11. Logging — never use `print` in real code

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(name)s | %(message)s",
)
log = logging.getLogger(__name__)

log.debug("detailed diagnostic — hidden unless level=DEBUG")
log.info("training started")
log.warning("learning rate is high")
log.error("failed to load checkpoint")
```
Output:
```
2026-07-09 10:00:00,123 | INFO | __main__ | training started
2026-07-09 10:00:00,124 | WARNING | __main__ | learning rate is high
```

> **Why not `print`?** Logging gives you *levels* (filter noise), *timestamps*, *module names*, and *destinations* (file, console, remote) — all controllable without touching your code. In an ML training run, structured logs are how you debug a job that ran overnight.

---

## 12. Debugging with `pdb` / `breakpoint()`

```python
def buggy(values):
    total = 0
    for v in values:
        breakpoint()      # execution pauses here; opens the debugger (Py 3.7+)
        total += v
    return total

buggy([1, 2, 3])
```
At the `(Pdb)` prompt:
```
(Pdb) v          # inspect a variable
(Pdb) total
(Pdb) n          # next line
(Pdb) c          # continue
(Pdb) l          # list surrounding code
(Pdb) q          # quit
```
In VS Code, set a red breakpoint dot in the gutter and press F5 — same idea, graphical.

---

## 13. Inspecting the pipeline yourself (teaser for 04_Internals.md)

```python
>>> import dis
>>> dis.dis("x = 1 + 2")
  0           RESUME                   0
  1           LOAD_CONST               0 (3)      # note: 1+2 already folded to 3!
              STORE_NAME               0 (x)
              RETURN_CONST             1 (None)
```
You just saw the **bytecode** from Theory §5, and witnessed **constant folding**. `04_Internals.md` goes deep on this.

---

## What to actually do now

1. Install Python 3.12+ and verify with `python --version`.
2. Create a project folder, make a `.venv`, activate it.
3. `pip install ruff black mypy pytest`.
4. Write `hello.py`, format it with `black`, lint with `ruff`, type-check with `mypy`.
5. `pip freeze > requirements.txt` and read the file.
6. Run `dis.dis("x = 1 + 2")` and stare at the bytecode.

Do these six and your workshop is real. Now proceed to `04_Internals.md`.
