# Best Practices — Python for AI Engineers

How senior engineers actually set up and run Python. Adopt these on day one; they compound over a career.

---

## 1. Environment isolation is non-negotiable

- **One virtual environment per project.** Never install project packages into your system/global Python.
- Name it `.venv` in the project root (VS Code and tools auto-detect this).
- Add `.venv/` to `.gitignore`. Commit `requirements.txt` / `pyproject.toml` / lockfile — never the env itself.
- **Reproducibility:** pin versions. `pip freeze > requirements.txt`, or better, use a lockfile (`uv.lock`, `poetry.lock`, `conda env export`). A colleague should reproduce your environment with one command.

```
✅  project/.venv/         (isolated, gitignored)
✅  project/requirements.txt or pyproject.toml + lockfile (committed)
❌  pip install numpy      (into global python)
```

## 2. Use a modern toolchain

For 2026, the recommended default stack:
- **`uv`** — environments, dependencies, Python versions (fast, unified).
- **`ruff`** — linting + import sorting + many autofixes (replaces flake8, isort, pyupgrade, etc.).
- **`black`** — formatting (or `ruff format`, which is compatible).
- **`mypy`** (or `pyright`) — static type checking.
- **`pytest`** — testing.
- **`pre-commit`** — run all of the above automatically before each git commit.

## 3. Write PEP 8-compliant code — but let tools enforce it

PEP 8 is the style guide. **Don't memorize it; automate it.** `black` + `ruff` make your code compliant without thought. Key points worth knowing:
- 4 spaces per indent, never tabs.
- `snake_case` for functions/variables, `PascalCase` for classes, `UPPER_CASE` for constants.
- Line length ~88 (black default) or 79 (strict PEP 8).
- Imports grouped: stdlib, third-party, local — each group alphabetized (ruff/isort does this).
- Two blank lines between top-level defs, one between methods.

## 4. Type-hint everything from day one

Even though Python is dynamic, **annotate your code**. It's documentation the type checker verifies.

```python
def train(model: Model, data: list[Tensor], epochs: int = 10) -> float:
    """Returns final loss."""
    ...
```
Benefits: `mypy` catches bugs before runtime, IDEs autocomplete better, and readers understand intent. In AI code where shapes and dtypes matter, types prevent whole classes of bugs. (Deep dive in Module 08.)

## 5. Structure projects predictably

The `src/` layout is the professional standard (prevents accidental imports of uninstalled code):

```
my_ai_project/
├── pyproject.toml           # single source of config (deps, tools)
├── README.md
├── .gitignore
├── .pre-commit-config.yaml
├── src/
│   └── my_project/
│       ├── __init__.py
│       ├── data.py
│       ├── model.py
│       └── train.py
├── tests/
│   ├── test_data.py
│   └── test_model.py
├── notebooks/               # exploratory work (not production code)
└── data/                    # gitignored; large files elsewhere
```

Rules:
- Production code lives in `src/`, is imported, and is tested.
- Notebooks are for exploration only — don't ship logic that only exists in a notebook.
- Configuration in `pyproject.toml`, secrets in environment variables (never in code or git).

## 6. Never use `print` for anything but throwaway debugging

Use the `logging` module. It gives levels, timestamps, module context, and configurable destinations. For an overnight training run, logs are your only window into what happened. (For richer output, `rich` and `structlog` are popular; for ML, integrate with `wandb`/`mlflow` in Module 23.)

## 7. Handle configuration and secrets correctly

- Config: `pyproject.toml`, `.env` files (with `python-dotenv`), or `pydantic-settings`.
- Secrets (API keys!): environment variables or a secrets manager. **Never** commit `OPENAI_API_KEY` to git. Add `.env` to `.gitignore`.

```python
import os
api_key = os.environ["OPENAI_API_KEY"]   # from the environment, not source
```

## 8. Automate quality with pre-commit

`.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.5.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.10.0
    hooks:
      - id: mypy
```
```bash
pip install pre-commit && pre-commit install
```
Now bad code literally cannot be committed. This is how teams keep quality without nagging.

## 9. Pin your Python version per project

Different projects need different Python versions. Declare `requires-python = ">=3.11"` in `pyproject.toml` and use `uv python install`/`pyenv`/the `py` launcher to switch. Don't assume "python" means the same thing everywhere.

## 10. Profile before optimizing

"Premature optimization is the root of all evil." Measure with `timeit`/`cProfile` (04_Internals.md) *before* rewriting anything. In AI code, the bottleneck is almost always data loading or the GPU — not your Python loop. Optimize where the profiler points, not where you guess.

## 11. Read the standard library first

Before `pip install`-ing a dependency, check if the stdlib already does it: `itertools`, `functools`, `collections`, `pathlib`, `dataclasses`, `datetime`, `json`, `logging`, `concurrent.futures`. Fewer dependencies = fewer security holes, faster installs, easier maintenance.

## 12. Write for the reader, not the compiler

Code is read far more than written. Favor clarity over cleverness. A junior teammate (or you, in six months) should understand it. The Zen of Python (`import this`) is the culture:
> *Readability counts. Simple is better than complex. Explicit is better than implicit.*

---

## Anti-patterns to avoid (quick list)

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| Global `pip install` | venv per project |
| `print()` debugging in shipped code | `logging` |
| No type hints | annotate everything |
| Secrets in code | environment variables |
| Committing `.venv/`, `data/`, `.env` | gitignore them |
| Logic living only in notebooks | production code in `src/`, tested |
| Optimizing by guessing | profile first |
| One giant `main.py` | modular `src/` layout |
| `from module import *` | explicit imports |
| Ignoring linter/type errors | fix or explicitly suppress with a reason |

## The senior mindset

You are not paid to write code; you are paid to *solve problems reliably and leave a codebase others can build on*. Every practice above serves that: isolation prevents "works on my machine," types and tests prevent regressions, structure and logging make systems debuggable at 3 a.m. Internalize the *why*, not just the *what*.
