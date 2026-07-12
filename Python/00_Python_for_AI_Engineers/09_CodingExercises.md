# Coding Exercises — Python for AI Engineers

Module 00 is about *environment mastery and the execution model*, so most exercises are hands-on setup and introspection rather than algorithms (those arrive in Modules 12–13). Do them in order. Each has a **goal**, a **task**, and a **success check**.

> You barely know syntax yet — that's fine. Copy the given snippets, run them, and *observe*. The point is fluency with the machine and tools, not clever code.

---

## Beginner (environment & introspection)

### B1 — Install & verify
**Task:** Install Python 3.12+. Run `python --version` and `python -c "import sys; print(sys.executable)"`.
**Check:** You can state your exact version and the path to the interpreter.

### B2 — REPL exploration
**Task:** In the REPL, run `import this`, then `import sys; print(sys.version)`, then evaluate `2 ** 10`, `type(3.0)`, `id("hi")`.
**Check:** You know what the REPL is and can inspect any object's type and id.

### B3 — First script + pycache
**Task:** Create `greet.py` with a `main()` and the `if __name__ == "__main__":` guard. Create a second file `use_greet.py` that does `import greet`. Run `python use_greet.py`.
**Check:** A `__pycache__/greet.cpython-3XX.pyc` appears. Explain why *greet* got cached but the script you ran did not.

### B4 — Create and prove isolation
**Task:** Make a folder, create `.venv`, activate it, `pip install cowsay`, run `python -c "import cowsay; cowsay.cow('isolated!')"`. Then `deactivate` and confirm the global Python can't import `cowsay`.
**Check:** Import works inside the env, fails outside. You've *seen* isolation.

### B5 — Freeze & reproduce
**Task:** In your env, `pip install requests rich`, then `pip freeze > requirements.txt`. Create a *second* env in a new folder and `pip install -r requirements.txt`.
**Check:** Both environments have identical package versions. Open `requirements.txt` and read it.

### B6 — See the tokens
**Task:** Run the `tokenize` snippet from 04_Internals.md on `for i in range(3): print(i)`.
**Check:** You can point to the `INDENT`/`NEWLINE` tokens and explain why whitespace is syntactic.

### B7 — See the AST
**Task:** `import ast; print(ast.dump(ast.parse("y = 2 * x + 1"), indent=2))`.
**Check:** You can identify the `BinOp`, `Mult`, `Add`, and `Name` nodes.

### B8 — See the bytecode
**Task:** Write `def sq(n): return n * n` and run `dis.dis(sq)`.
**Check:** You can read each op (`LOAD_FAST`, `BINARY_OP`, `RETURN_VALUE`) and narrate the stack.

### B9 — Constant folding
**Task:** `dis.dis("x = 2 * 3 * 4")` vs `dis.dis("x = a * 3 * 4")`.
**Check:** Explain why the first folds to `24` and the second doesn't.

### B10 — Format, lint, type-check
**Task:** Write a deliberately messy file (`import os,sys` unused, no spaces, no types). Run `black`, `ruff check --fix`, add type hints, run `mypy`.
**Check:** The file ends clean on all three tools. You saw each tool change or complain about something specific.

---

## Intermediate (tooling & measurement)

### I1 — Multi-tool project with uv
**Task:** `uv init proj`, `uv add numpy`, write a script that imports numpy, `uv run python script.py`, then `uv sync` in a fresh clone.
**Check:** You produced a `pyproject.toml` + `uv.lock` and reproduced the env from the lock.

### I2 — Structured logging
**Task:** Convert a script that uses three `print()` calls into one using `logging` with a formatter showing time, level, and module. Set level to WARNING and confirm INFO messages disappear.
**Check:** You can control verbosity without deleting code.

### I3 — Debug with breakpoint()
**Task:** Write a function that sums a list but has an off-by-one bug (e.g. `range(len(x)-1)`). Use `breakpoint()` to inspect the loop and find the bug.
**Check:** You located the bug interactively using `n`, `p`, `c`.

### I4 — Micro-benchmark
**Task:** Use `timeit` to compare `sum(range(1_000_000))` vs a manual Python `for` loop that accumulates. Then compare against `numpy.arange(1_000_000).sum()`.
**Check:** You have three numbers and can explain *why* NumPy wins (loop runs in C).

### I5 — Object sizes
**Task:** `sys.getsizeof` for `0`, `10**100`, `"a"`, `"a"*1000`, `[]`, `[0]*1000`.
**Check:** You can explain why big ints and big lists take more bytes, and that even `0` isn't free.

### I6 — `python -m pip` vs `pip`
**Task:** On a machine with the `py` launcher / multiple Pythons, show that `py -3.12 -m pip install X` targets a specific interpreter.
**Check:** You understand why `python -m pip` avoids "installed but can't import" bugs.

### I7 — .gitignore hygiene
**Task:** Initialize a git repo, create a `.gitignore` that excludes `.venv/`, `__pycache__/`, `.env`, `data/`. Run `git status` and confirm they're ignored.
**Check:** `git status` shows only source files, never the env or secrets.

### I8 — Read a traceback
**Task:** Write code that raises an error 3 calls deep (`a()` calls `b()` calls `c()` which does `1/0`). Run it, read the traceback top to bottom.
**Check:** You can trace the call chain and point to the exact failing line.

---

## Advanced (going under the hood)

### A1 — Inspect a code object
**Task:** For a function with locals and constants, print `func.__code__.co_varnames`, `co_consts`, `co_argcount`, `co_names`.
**Check:** You can explain each field.

### A2 — Compile and exec manually
**Task:** Use the built-ins: `code = compile("print('hi')", "<str>", "exec"); exec(code)`. Then `dis.dis(code)`.
**Check:** You've manually driven the compile→execute pipeline and understand `compile()` returns a code object.

### A3 — Compare CPython vs PyPy (optional, if you install PyPy)
**Task:** Run a pure-Python fibonacci/loop benchmark under CPython and PyPy.
**Check:** PyPy is dramatically faster on the pure-Python loop; explain why (JIT).

### A4 — Write a tiny AST transformer
**Task:** Use `ast` to parse `a + b`, then use `ast.NodeVisitor` to print every node type it contains.
**Check:** You visited each node — the same mechanism `ruff`/`black` use.

### A5 — Profile a script
**Task:** Write a script with one slow function and one fast one; run `python -m cProfile -s cumtime script.py`.
**Check:** You can read the profiler table and identify the bottleneck function.

---

## Real-world exercises

### R1 — Bootstrap a real project skeleton
**Task:** Create the `src/` layout from 06_BestPractices.md, with `pyproject.toml`, `.gitignore`, `.pre-commit-config.yaml`, a `src/pkg/__init__.py`, and a trivial `tests/test_smoke.py`. Install pre-commit.
**Check:** `pre-commit run --all-files` passes; a bad commit is blocked.

### R2 — Reproducible ML-style environment
**Task:** Create an env with `numpy pandas scikit-learn matplotlib`, freeze it, write a `README.md` with exact setup steps, and have a friend (or a second machine/clean folder) reproduce it from scratch.
**Check:** Someone else runs your project with only your README + lockfile.

### R3 — Environment doctor script
**Task:** Write `doctor.py` that prints: Python version, executable path, whether it's inside a venv (`sys.prefix != sys.base_prefix`), installed package count, and platform.
**Check:** Running it gives a one-glance health report of any environment.

---

## LeetCode-style warm-ups (pure Python, no libraries)

These preview Modules 12–13. Solve with plain Python; focus on getting *correct*, then think about complexity.

1. **Reverse a string** without slicing tricks — then with `s[::-1]`. Compare.
2. **FizzBuzz** 1–100. (The classic screening question.)
3. **Sum of digits** of an integer.
4. **Count vowels** in a string.
5. **Is palindrome** (string).
6. **Max of a list** without `max()`.
7. **Factorial** iteratively and recursively.
8. **Fibonacci** first N, iteratively.
9. **Count word frequency** in a sentence (use a `dict`).
10. **Find duplicates** in a list.

> For each: after it works, ask "what's the time complexity?" You won't fully answer that until Module 13 — note the question now.

---

## Solutions & self-grading

Solutions for the setup exercises are the commands in `03_Examples.md`. For the LeetCode warm-ups, write your solution, then verify with a few inputs including edge cases (empty string, single element, negative number). **Do not look up answers before attempting** — struggling is where learning happens.

**Module 00 mastery bar:** you can do R1, R2, and R3 from an empty folder without notes.
