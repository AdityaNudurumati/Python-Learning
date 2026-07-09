# Common Mistakes — Python for AI Engineers

Each mistake below: what it looks like, *why* it happens, and how to fix it. These are the traps that cost beginners days and cost interview candidates offers.

---

## 1. "Python is just an interpreted language"

**The mistake:** Saying Python is *only* interpreted.
**Why it happens:** Beginners contrast it with compiled C and stop there.
**The truth:** Python is **compiled to bytecode, then that bytecode is interpreted on a VM**. Saying "just interpreted" signals a shallow model. Say: *"compiled to bytecode, executed on the CPython virtual machine."*

---

## 2. Installing packages globally

**The mistake:** `pip install numpy` with no virtual environment active.
**Why:** Nobody told them about isolation; it "just works" — until Project B needs a different version and everything breaks ("dependency hell").
**Fix:** Always `python -m venv .venv` (or `uv`/`conda`) and activate *before* installing. One env per project.

```powershell
# ❌
pip install torch
# ✅
python -m venv .venv ; .venv\Scripts\Activate.ps1 ; pip install torch
```

---

## 3. Confusing `is` with `==`

**The mistake:**
```python
a = 257
b = 257
if a is b:        # sometimes True, sometimes False — nightmare bug
    ...
```
**Why:** `is` tests *identity* (same object in memory); `==` tests *value*. CPython caches small integers (−5 to 256) and some strings, so `is` *accidentally* works for them, teaching the wrong lesson.
**Fix:** Use `==` for value comparison. Reserve `is` for `None`, `True`, `False`, and sentinel objects.
```python
if x == 257: ...        # ✅ value
if x is None: ...        # ✅ identity — the correct use of `is`
```

---

## 4. The mutable default argument trap

**The mistake:**
```python
def add_item(item, bucket=[]):   # ❌ the list is created ONCE, shared across calls
    bucket.append(item)
    return bucket

add_item(1)   # [1]
add_item(2)   # [1, 2]  ← surprise! same list
```
**Why:** Default arguments are evaluated **once**, at function-definition time, not per call. The same list object persists.
**Fix:**
```python
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```
This is one of the most famous Python interview questions. (Full treatment in Module 03.)

---

## 5. Assuming threads give CPU parallelism

**The mistake:** Spinning up threads to speed up a CPU-heavy pure-Python loop and expecting N× speedup on N cores.
**Why:** The **GIL** allows only one thread to run Python bytecode at a time. Threads help *I/O-bound* work (waiting on network/disk), not *CPU-bound* pure-Python work.
**Fix:** Use `multiprocessing`/`concurrent.futures.ProcessPoolExecutor` for CPU parallelism, or push the work into NumPy/C (which releases the GIL). (Module 08.)

---

## 6. Editing the wrong Python / version confusion

**The mistake:** `pip install` puts a package somewhere, but `python` can't import it.
**Why:** Multiple Pythons on the machine; `pip` and `python` point to different ones.
**Fix:** Use `python -m pip install ...` (guarantees the pip matching *that* python). Check `python -c "import sys; print(sys.executable)"` to see exactly which interpreter you're running.

---

## 7. Committing the environment / data / secrets to git

**The mistake:** `git add .` sweeps in `.venv/`, gigabytes of `data/`, and a `.env` with an API key.
**Why:** No `.gitignore`.
**Fix:** Create `.gitignore` first:
```
.venv/
__pycache__/
*.pyc
.env
data/
*.ckpt
.ipynb_checkpoints/
```
A leaked API key in git history is a real security incident — treat it as one (rotate the key immediately).

---

## 8. Using `print` for real diagnostics

**The mistake:** `print(x)` scattered everywhere to debug a training run.
**Why:** It's the first tool beginners learn.
**Fix:** `logging` with levels. You can silence DEBUG in production, keep timestamps, and route to files — none of which `print` gives you. Also learn `breakpoint()` for interactive debugging.

---

## 9. Believing the myth that Python can't be fast

**The mistake:** "Python is too slow for real work."
**Why:** True for pure-Python number loops; false for the way AI actually uses Python.
**Fix:** Understand that heavy computation runs in **C/CUDA** via NumPy/PyTorch, that CPython 3.11+ has a specializing adaptive interpreter (and 3.13+ a JIT), and that PyPy JITs pure Python. Nuance beats dogma in interviews.

---

## 10. Not pinning dependencies → "works on my machine"

**The mistake:** `pip install numpy pandas` with no versions recorded; six months later nothing reproduces.
**Why:** No lockfile / no `requirements.txt`.
**Fix:** Pin exact versions (`pip freeze`, or a real lockfile via `uv`/`poetry`). Reproducibility is a *requirement*, not a nicety, in ML — an unpinned dependency can silently change model results.

---

## 11. Mixing tabs and spaces

**The mistake:** `TabError: inconsistent use of tabs and spaces in indentation`.
**Why:** Indentation is *syntax* in Python (real `INDENT`/`DEDENT` tokens). Mixing them is ambiguous.
**Fix:** 4 spaces, always. Configure your editor to insert spaces for Tab. `black` normalizes this automatically.

---

## 12. Ignoring the linter/type-checker output

**The mistake:** Red squiggles everywhere, ignored.
**Why:** "It runs, so it's fine."
**Fix:** Those warnings are free bug reports. Fix them, or suppress with a documented reason (`# noqa: E501 — long URL`). A clean `ruff`/`mypy` run is a baseline, not a bonus.

---

## 13. `from module import *`

**The mistake:** `from numpy import *` pollutes your namespace and hides where names come from.
**Why:** Saves typing.
**Fix:** `import numpy as np` and use `np.array`. Explicit is better than implicit; readers (and linters) can trace every name.

---

## Debugging checklist when something "doesn't work"

1. Which Python am I running? `python -c "import sys; print(sys.executable)"`
2. Is my venv activated? (Prompt shows `(.venv)`?)
3. Is the package installed *in this env*? `pip show PKG`
4. Read the **full** traceback — bottom line is the error, above it is the call chain.
5. Reproduce minimally. Delete code until the bug isolates.
6. `breakpoint()` at the suspect line; inspect variables.
7. Rubber-duck it: explain the code aloud, line by line.

## The meta-mistake

The biggest mistake is **not understanding the machine**. Everything above stems from treating Python as magic. This entire module exists to replace magic with a model. When something breaks, you'll debug from understanding, not superstition.
