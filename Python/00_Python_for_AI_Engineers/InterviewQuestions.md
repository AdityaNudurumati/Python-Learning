# Interview Questions — Python for AI Engineers

Conceptual questions with **model answers**. Read the question, answer aloud *first*, then check yourself. The best-in-class answer is concise, correct, and shows you know the trade-offs. Difficulty tags: 🟢 easy · 🟡 medium · 🔴 hard.

---

## Section A — Language & execution model

**🟢 Q1. Is Python compiled or interpreted?**
> Both. CPython **compiles** your source to **bytecode**, then **interprets** that bytecode on a stack-based **virtual machine** (the PVM). The compilation is implicit and cached in `.pyc` files. So it's neither purely compiled (like C→machine code) nor purely interpreted (line-by-line source).

**🟢 Q2. What is bytecode?**
> A compact, platform-independent, low-level instruction set — *not* machine code. It's "assembly for CPython's virtual machine." You can inspect it with `dis.dis(func)`. The VM executes it one op at a time.

**🟡 Q3. Walk me through what happens when you run `python script.py`.**
> The `python` executable (1) **tokenizes** the source into tokens, (2) **parses** tokens into an Abstract Syntax Tree, (3) **compiles** the AST into bytecode, and (4) **executes** that bytecode on the Python Virtual Machine — a loop in `ceval.c` that fetches and runs each bytecode op on a value stack. Imported modules get their bytecode cached in `__pycache__/*.pyc`.

**🟡 Q4. What is the difference between CPython and PyPy?**
> CPython is the reference implementation, written in C; it compiles to bytecode and interprets it. PyPy is an alternative implementation with a **JIT compiler** that compiles hot code paths to native machine code at runtime, often 4–50× faster for pure-Python code — but with historically weaker C-extension support, which limits it in the NumPy/PyTorch world.

**🟡 Q5. JIT vs AOT compilation?**
> **AOT** (Ahead-Of-Time, e.g. C/Rust) compiles the whole program to machine code before you run it. **JIT** (Just-In-Time, e.g. PyPy, the JVM) compiles hot paths *during* execution, using runtime profiling data. Classic CPython does neither for your loops — it interprets bytecode, which is why pure-Python loops are slow.

**🔴 Q6. Why are pure-Python loops slow, and how does NumPy fix it?**
> Each loop iteration executes multiple bytecode ops through the C eval loop, and every value is a full heap `PyObject` with type dispatch and refcount overhead. NumPy stores data in a contiguous C array of raw numbers and runs the loop in compiled C (often SIMD/BLAS-optimized), eliminating per-element Python overhead — typically 10–100× faster. This is *vectorization*.

---

## Section B — The GIL & concurrency

**🟡 Q7. What is the GIL and why does it exist?**
> The Global Interpreter Lock is a mutex in CPython that lets only **one thread execute Python bytecode at a time**. It exists because CPython's memory management (reference counting) isn't thread-safe without it; the GIL is the simplest way to keep refcount updates correct while keeping single-threaded code fast.

**🟡 Q8. If the GIL blocks parallelism, how do you use multiple cores in Python?**
> Three ways: (1) **multiprocessing** — separate processes, each with its own interpreter and GIL, communicating via IPC; (2) drop into **C extensions** that release the GIL (NumPy, PyTorch do this during heavy compute); (3) for I/O-bound work, **threads or asyncio** are fine because the GIL is released while waiting. Also, CPython 3.13+ has an experimental **free-threaded (no-GIL) build**.

**🟢 Q9. Threads vs processes in Python — when each?**
> Threads for **I/O-bound** tasks (network, disk) — they wait, releasing the GIL. Processes for **CPU-bound** tasks — they sidestep the GIL entirely by having separate interpreters, at the cost of higher memory and IPC overhead.

---

## Section C — Why Python for AI

**🟢 Q10. Why did Python become the language of AI?**
> Readability enables fast research iteration; the heavy math runs in C/CUDA libraries (NumPy, PyTorch) so Python's slowness doesn't matter there; it has the richest ML ecosystem; it's an excellent glue language for orchestrating GPUs, data, and services; and interactive tools like Jupyter fit the experimental nature of ML. These reinforce each other via network effects.

**🔴 Q11. What are Python's weaknesses for AI, and how does industry handle them?**
> Weaknesses: the GIL limits threaded CPU parallelism; interpreter overhead makes it poor for ultra-low-latency; dynamic typing hides bugs until runtime; packaging has historically been messy. Industry handles them with a **polyglot stack**: train in Python, serve inference from C++/Rust (or via optimized runtimes like ONNX Runtime, TensorRT, vLLM), use type hints + mypy to catch bugs early, and use processes/GPU offload for parallelism.

**🟡 Q12. Compare Python and C++ for an AI role.**
> C++ gives native speed and manual memory control and is what the fast libraries (PyTorch's ATen, CUDA kernels) are written in. Python gives dramatically faster development and the ecosystem. The industry uses both: Python as the productive front-end driving C++ engines underneath. Neither replaces the other.

---

## Section D — Environment & tooling

**🟢 Q13. What is a virtual environment and why use one?**
> An isolated directory with its own Python interpreter and packages, so each project's dependencies don't collide. Without it, two projects needing different versions of the same package can't coexist ("dependency hell"). Create with `python -m venv .venv`.

**🟢 Q14. `pip` vs `conda`?**
> `pip` installs Python packages from PyPI; it's universal and lightweight. `conda` manages Python *and* non-Python system dependencies (like CUDA, MKL) and its own environments — valuable in data science / GPU setups. You can use pip inside a conda env.

**🟡 Q15. What is `uv` and why is it gaining adoption?**
> `uv` is a Rust-based tool from Astral that unifies environment creation, dependency resolution, lockfiles, and Python-version management — replacing `pip`, `venv`, and `pip-tools`. It's 10–100× faster than pip and is becoming a default for new projects.

**🟢 Q16. How do you make your environment reproducible?**
> Pin exact versions and commit them: `pip freeze > requirements.txt` (or a proper lockfile via `uv`/`poetry`/`conda env export`). Anyone can then recreate the identical environment with one command. Critical in ML, where an unpinned dependency can change model outputs.

**🟢 Q17. `ruff`, `black`, `mypy` — what does each do?**
> `black` auto-**formats** code to a canonical style. `ruff` **lints** (finds bugs, unused imports, style issues) and autofixes, very fast. `mypy` **statically type-checks** your annotations to catch type errors before runtime.

---

## Section E — Objects & memory (preview)

**🟢 Q18. What does "everything is an object" mean in Python?**
> Every value — integers, strings, functions, classes, modules, even types — is a first-class object with a type and can be assigned to variables, passed to functions, and stored in containers. In CPython each is a `PyObject` in C carrying a refcount and a type pointer.

**🟡 Q19. Difference between `is` and `==`?**
> `==` compares **values** (calls `__eq__`); `is` compares **identity** (same object in memory). Use `is` only for `None`, `True`, `False`, and sentinels. Beware: CPython caches small ints (−5..256), so `is` may accidentally return True for them.

**🟡 Q20. How does CPython manage memory?**
> Primarily **reference counting**: each object tracks how many references point to it; at zero it's freed immediately. A **cyclic garbage collector** handles reference cycles that refcounting alone can't reclaim. (Full detail in Module 09.)

---

## Section F — Rapid-fire (know cold)

| Q | A |
|---|---|
| File with cached bytecode? | `__pycache__/*.pyc` |
| Module to see bytecode? | `dis` |
| Module to see the AST? | `ast` |
| One thread runs bytecode at a time because of? | the GIL |
| CPython written in? | C |
| Reference implementation name? | CPython |
| Fast alternative with JIT? | PyPy |
| `is` compares? | identity |
| `==` compares? | value |
| Style guide? | PEP 8 |
| Format code with? | black / ruff format |
| Type-check with? | mypy / pyright |

---

## How to practice these

1. Cover the answer. Speak yours aloud in 2–3 sentences.
2. Grade: did you get the *trade-off*, not just the fact?
3. For the 🔴 ones, whiteboard the diagram (pipeline, GIL, memory).
4. Re-answer Q3, Q7, and Q10 until they're automatic — they're asked in some form in almost every Python-heavy AI interview.
