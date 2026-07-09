# Cheat Sheet — Python for AI Engineers

Dense, printable, interview-ready. If you forget everything else, keep this.

---

## Mental model in one line
> Python **compiles** your source to **bytecode**, then **interprets** that bytecode on a **stack-based virtual machine** (the PVM), inside the C program called **CPython**.

## The pipeline
```
source .py → tokenize → parse (AST) → compile (bytecode) → PVM (ceval loop) → output
   tokenize      ast        dis / __code__        ceval.c
```

## Why Python for AI (7 reasons, memorize)
1. Readable → fast research iteration
2. Heavy math drops to **C/CUDA** (NumPy, PyTorch)
3. Ecosystem (PyPI, all of AI)
4. Glue language (orchestrates GPUs, DBs, APIs)
5. Interactive (REPL, Jupyter)
6. Community & talent (network effect)
7. "Good enough" — the slow 5% is C, the fast 95% is orchestration

## Language comparison (one word each)
| vs | They win at | Python wins at |
|----|-------------|----------------|
| C++ | raw speed, control | dev speed, ecosystem |
| Java | JVM perf, big teams | brevity, iteration |
| Rust | safety, no-GC speed | ecosystem, learning curve |
| Go | concurrency, infra | modeling, data science |

## Implementations
- **CPython** — reference, C, 99% of use. "Internals" = CPython.
- **PyPy** — JIT, fast pure-Python.
- Jython (JVM), IronPython (.NET), MicroPython (embedded), GraalPy.
- CPython 3.11+ adaptive interpreter; 3.13+ experimental JIT + no-GIL.

## Vocabulary
- **Compiler**: translates ahead of time → artifact.
- **Interpreter**: executes directly at runtime.
- **Bytecode**: platform-independent low-level ops (not machine code).
- **VM**: software CPU that runs bytecode.
- **JIT**: compiles hot paths at runtime (PyPy, JVM).
- **AOT**: compiles everything before running (C, Rust).
- **GIL**: one thread runs bytecode at a time (CPython).

---

## Environment commands (Windows PowerShell)

```powershell
python --version                     # check version
python -m venv .venv                 # create env
.venv\Scripts\Activate.ps1           # activate (Windows)
# source .venv/bin/activate          # activate (mac/Linux)
deactivate                           # leave env

pip install PKG                      # install
pip install "numpy>=1.24,<2"         # constrained
pip freeze > requirements.txt        # snapshot
pip install -r requirements.txt      # restore
pip list ; pip show PKG              # inspect
```

## Tool matrix — which to reach for
| Tool | Use when |
|------|----------|
| `venv` + `pip` | simplest, always available |
| `uv` | new projects, speed (Rust); replaces venv+pip |
| `conda` | fighting CUDA/system libs, data science |
| `poetry` | publishing a library to PyPI |

```powershell
uv init proj ; uv add numpy ; uv run python app.py ; uv sync
conda create -n env python=3.12 ; conda activate env ; conda install numpy
poetry new pkg ; poetry add requests ; poetry install ; poetry build
```

## Quality trio
```powershell
black file.py          # format (opinionated, no debates)
ruff check --fix .     # lint + autofix (fast, Rust)
mypy .                 # static type check
pytest                 # tests (Module 11)
```

## Logging (not print)
```python
import logging
logging.basicConfig(level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(name)s | %(message)s")
log = logging.getLogger(__name__)
log.info("msg"); log.warning("w"); log.error("e")
```
Levels: DEBUG < INFO < WARNING < ERROR < CRITICAL

## Debugging
```python
breakpoint()      # drops into pdb
# pdb cmds: n(ext) s(tep) c(ontinue) l(ist) p VAR q(uit)
```

## Inspect the internals
```python
import dis;  dis.dis(func)          # bytecode
import ast;  ast.dump(ast.parse(s)) # AST
import sys;  sys.getsizeof(obj)     # bytes
import timeit; timeit.timeit(stmt, number=N)   # microbench
# python -m cProfile -s cumtime script.py       # profile
```

## Gotchas to never forget
- `is` = identity, `==` = value. Ints −5..256 are cached (`is` may lie).
- Never `pip install` globally — always a venv.
- Add `.venv/`, `__pycache__/` to `.gitignore`.
- Python is **compiled AND interpreted** — never say "just interpreted."
- Pure-Python loops slow → vectorize to NumPy.

## `pyproject.toml` skeleton
```toml
[project]
name = "proj"; version = "0.1.0"; requires-python = ">=3.11"
dependencies = ["numpy>=1.26"]
[tool.ruff]
line-length = 88
[tool.mypy]
strict = true
```

## The 30-second interview answer
> "Python is high-level, dynamically typed, and garbage-collected. It compiles source to bytecode and runs it on the CPython virtual machine. It dominates AI not by being fast but by being the most productive, readable way to orchestrate fast C/CUDA libraries like NumPy and PyTorch, wrapped in the world's richest ML ecosystem. Its main limits are the GIL and interpreter overhead, which is why production inference often drops to C++/Rust."
