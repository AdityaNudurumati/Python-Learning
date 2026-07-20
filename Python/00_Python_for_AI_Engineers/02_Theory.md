# Theory — Python for AI Engineers

This is the conceptual heart of Module 00. Read it slowly, more than once. Every idea here is revisited with depth in later modules; this is the map before the territory.

---

## 1. What is Python?

**Definition.** Python is a *high-level, dynamically-typed, garbage-collected, interpreted, general-purpose* programming language created by Guido van Rossum and first released in 1991. Its design philosophy prizes **readability** and **developer productivity** over raw machine performance.

Let's unpack every adjective, because each is an exam question and an engineering trade-off. Since you're building software-engineering notes, the goal is to understand what each term actually means **internally**, not just memorize a definition.

### 1.1 Why Python is popular — the five characteristics, explained

Python has several characteristics that make it easy to write programs while still being powerful. Here is each one, with a real-world analogy, an internal picture, and a summary.

---

#### 1. High-Level

**Definition.** A high-level language lets you write code using human-readable instructions instead of worrying about how the CPU actually works. You tell the computer *what* you want to do, not *how* to do every tiny step.

**Real-life example — a restaurant.** You sit down and say *"I want a burger."* You don't explain how to bake the bread, cook the patty, how much salt to add, or how to wrap it — the chef handles all those details. Python works the same way. You write:

```python
numbers.sort()
```

You're saying *"Sort this list."* Python figures out how to compare the numbers, which sorting algorithm to use, how memory is managed, and how the CPU performs the comparisons. You only express your **intent**.

**What a low-level (machine) instruction looks like.** A CPU only understands tiny steps like:

```
Move value into a register
Compare register A with register B
Jump to another instruction
Store the result in memory
```

These are *machine instructions*. Python hides all of them.

**What "Python hides the CPU" means.** Your code `print("Hello")` looks simple, but internally many layers are involved:

```
   Your Code
       │
       ▼
   Python Interpreter
       │
       ▼
   Operating System
       │
       ▼
   CPU executes machine instructions
```

You never deal with registers, memory addresses, CPU instructions, or stack pointers — Python does it for you.

> **Summary.** A high-level language lets you focus on *solving the problem*, not on the internal workings of the computer.

---

#### 2. Dynamically Typed

**Definition.** In Python, *variables* do not have fixed types. Instead, **objects (values) have types**, and a variable is simply a **name that refers to an object** (this is the name→object model formalized in [Module 01](../01_Python_Fundamentals/)).

```python
x = 5
```
```
   Variable          Integer Object
      x   ─────────▶      5
```
Reassign it:
```python
x = "Hello"
```
```
   Variable          String Object
      x   ─────────▶    "Hello"
```

The variable `x` didn't "change its type" — it simply started **pointing to a different object**.

**Why "dynamic"?** Because Python checks the type while the program is *running* (at runtime). All of this is perfectly valid:

```python
x = 10
x = "Python"
x = [1, 2, 3]
x = True
```

**Compare with C or Java (statically typed):**
```java
int x = 10;
x = "Hello";   // ❌ Error — x was declared int, must always hold an int
```
Once a variable is declared `int`, it must always store integers.

**Key idea.**
```
   Python (dynamic):                 C / Java (static):
   Variable                          Variable (has a fixed type)
      │                                  │
      ▼                                  ▼
   Object (carries the type)         Only a matching object allowed
```

> **Summary.** Python variables are just references to objects. The **object carries its type**, not the variable — so a name can refer to different types over time.

---

#### 3. Garbage-Collected

**Definition.** Whenever Python creates an object, it stores it in memory. When that object is no longer used (nothing refers to it), Python **automatically frees** that memory. This automatic cleanup is called **garbage collection**.

```python
x = [1, 2, 3]
```
```
   Variable        Memory
      x   ─────▶  +-----------+
                  | [1, 2, 3] |
                  +-----------+
```
Now reassign:
```python
x = None
```
```
   Variable
      x   ─────▶  None

   The list [1, 2, 3] now has NO references.
   Python notices "nobody is using this object" and eventually removes it.
```

**Without garbage collection (e.g. C).** You allocate memory with `malloc(...)`, and later you must manually `free(...)` it. If you forget, that memory stays occupied — a **memory leak**. Python handles this automatically. (Exactly *how* — reference counting + the cyclic collector — is [Module 09](../09_Python_Internals/).)

> **Summary.** Garbage collection means Python automatically removes unused objects from memory, so you never manually free memory.

---

#### 4. Interpreted (CPython)

**Simplified definition.** Python code is executed by the Python runtime, rather than being compiled directly into a standalone machine-code executable before running.

```python
print("Hello")
```
When you run `python app.py`, Python reads your source, translates it into an internal form (**bytecode**), and executes that bytecode using the Python interpreter (the **Python Virtual Machine** in CPython).

```
   Simplified flow:              More accurate flow (CPython):

   Python Source (.py)           Python Source (.py)
        │                             │
        ▼                             ▼
   Python Runtime                Compiler
        │                             │
        ▼                             ▼
   Program Runs                  Bytecode (.pyc)
                                      │
                                      ▼
                                Python Virtual Machine (PVM)
                                      │
                                      ▼
                                Machine Instructions
                                      │
                                      ▼
                                     CPU
```

So saying *"Python is interpreted"* is a **useful simplification**. In reality (for CPython), source is first **compiled to bytecode**, which is then executed by the Python Virtual Machine. (This is §5 of this file, and the whole of [Module 09](../09_Python_Internals/).)

> **Summary.** Python programs need a Python runtime to run. In CPython, source is compiled to bytecode and then interpreted by the Python Virtual Machine. **Never say "just interpreted" in an interview** — say "compiled to bytecode, executed on the VM."

---

#### 5. General-Purpose

**Definition.** A general-purpose language can build many *different kinds* of software — it isn't limited to one domain. Python is used across:

| Domain | Popular tools | Example uses |
|--------|---------------|--------------|
| Web development | Django, Flask, FastAPI | e-commerce sites, social platforms, APIs |
| Artificial Intelligence | TensorFlow, PyTorch, scikit-learn | chatbots, image recognition, recommendations |
| Automation / scripting | stdlib, `os`, `pathlib` | rename files, send emails, generate reports, read Excel |
| Data Science | Pandas, NumPy, Matplotlib | data analysis, charts, dashboards |
| Desktop applications | Tkinter, PyQt, Kivy | GUI apps |
| Game development | Pygame | 2D games |
| Cybersecurity | scapy, requests, custom scripts | pen-testing, network scanning, automation |

> **Summary.** A general-purpose language is designed to solve a wide variety of problems — and Python spans web, AI, data science, automation, desktop apps, games, cybersecurity, and more.

---

### Quick revision table

| Characteristic | Meaning | Key point |
|----------------|---------|-----------|
| **High-Level** | Write human-readable code instead of CPU instructions. | Focus on *what* to do, not *how* the CPU does it. |
| **Dynamically Typed** | Types belong to objects and are checked at runtime. | A variable can refer to objects of different types over time. |
| **Garbage-Collected** | Python automatically frees memory of unreachable objects. | No manual memory management required. |
| **Interpreted (CPython)** | Source is compiled to bytecode, executed by the PVM. | A Python runtime is needed to run programs. |
| **General-Purpose** | Suitable for many kinds of applications. | One language builds web apps, AI, automation, games, and more. |

### Why it exists / the problem it solves

Before Python, the practical choices were C/C++ (fast but unforgiving, manual memory, slow to write) or shell scripts (quick but unstructured). Python filled the gap: **near-pseudocode readability with real programming power**, letting a scientist or engineer express an idea in minutes instead of hours.

### Real-world analogy

Python is an **automatic car**. C++ is a **manual race car**. The race car is faster in expert hands and gives total control, but you must operate the clutch, watch the tachometer, and never stall. The automatic lets you focus on *where you're going* rather than *how the gearbox works*. For 95% of journeys — including "drive a neural network to convergence" — the automatic gets you there faster because you spend your attention on the destination.

---

## 2. Why Python dominates AI

This is the single most-asked "why" in the field. There is no one reason; there are **seven reinforcing ones**, and the interview answer is that they compound.

```
   READABILITY ──▶ fast iteration ──▶ researchers adopt it
        │                                     │
        ▼                                     ▼
   C-EXTENSIONS ◀── performance-critical ── HUGE ECOSYSTEM
   (NumPy etc.)     code drops to C          (pip, PyPI)
        │                                     │
        ▼                                     ▼
   "GLUE LANGUAGE" ──▶ orchestrates GPUs, ──▶ NETWORK EFFECT
                       C++, CUDA kernels       (everyone's here)
```

1. **Readability → research velocity.** ML research is *experimental*. You try 50 ideas a week. Python lets you express a model architecture in a few lines that read like the paper's math. Fast iteration wins research.

2. **The C-extension escape hatch.** Python itself is slow at number-crunching, but the heavy loops don't run *in* Python. NumPy, PyTorch, and TensorFlow are thin Python skins over highly optimized **C/C++/CUDA/Fortran**. You write `a @ b` (matrix multiply); underneath, a hand-tuned BLAS kernel runs on your CPU/GPU at near-native speed. **Python is the steering wheel; C is the engine.**

3. **The ecosystem.** PyPI hosts 500,000+ packages. NumPy, Pandas, scikit-learn, PyTorch, TensorFlow, Hugging Face `transformers`, LangChain — the entire modern AI stack has a canonical Python API. Switching languages means abandoning all of it.

4. **The glue-language role.** AI systems are heterogeneous: a GPU kernel here, a database there, a REST API on top. Python excels at *orchestrating* other systems. It's the conductor, not every instrument.

5. **Interactivity.** Jupyter notebooks let you run code cell-by-cell, inspect a tensor, plot it, tweak, rerun — the tight feedback loop data science demands.

6. **Community & talent.** Because everyone learns it, hiring, tutorials, Stack Overflow answers, and pretrained-model release code all default to Python. Network effects.

7. **"Good enough" performance where it counts.** The 5% of code that's slow drops to C. The 95% that's orchestration doesn't need to be fast — it's waiting on the GPU anyway.

> **Interview soundbite:** *"Python won AI not by being fast, but by being the most productive way to drive fast C/CUDA libraries, wrapped in the richest ecosystem and the most readable syntax — so researchers could iterate quickly and share code that just runs."*

### The catch (be honest in interviews)

Python's weaknesses are real: the **GIL** limits CPU-bound multithreading (Module 08), startup and interpreter overhead make it poor for microsecond-latency systems, and dynamic typing lets bugs hide until run time. Production inference at extreme scale is often *served* from C++/Rust after being *trained* in Python. Knowing the limits is what makes you sound senior.

---

## 3. Python versus other languages

Interviewers ask this to test whether you understand *trade-offs*, not to hear you bash a language. Frame every answer as "X optimizes for A at the cost of B."

### Python vs C++

| Dimension | Python | C++ |
|-----------|--------|-----|
| Speed | 10–100× slower (pure Python) | Native machine speed |
| Memory control | Automatic (GC) | Manual / RAII |
| Dev speed | Very fast | Slow, verbose |
| Type checking | Runtime (dynamic) | Compile-time (static) |
| Use in AI | Research, orchestration, training scripts | Inference engines, CUDA kernels, game engines |

**Verdict:** C++ is what your fast libraries are *written in*. Python is what you *drive them with*. PyTorch's core is C++; you use it from Python.

### Python vs Java

| Dimension | Python | Java |
|-----------|--------|------|
| Typing | Dynamic | Static |
| Verbosity | Minimal | Ceremonial (`public static void main`) |
| Runtime | CPython interpreter | JVM (JIT-compiled) |
| Speed | Slower | Faster (mature JIT) |
| Ecosystem | AI/ML/data science | Enterprise backends, Android |

**Verdict:** Java trades brevity for large-team safety and JVM performance. Python trades that for iteration speed. AI research chose iteration.

### Python vs Rust

| Dimension | Python | Rust |
|-----------|--------|------|
| Memory safety | GC at runtime | Compile-time ownership, no GC |
| Speed | Slow | C-level fast |
| Learning curve | Gentle | Steep (borrow checker) |
| Concurrency | GIL-limited | Fearless, no data races |
| AI role | The whole stack's front-end | Rising: fast tokenizers (HF `tokenizers`), inference, tooling (`ruff`, `uv`) |

**Verdict:** Rust is increasingly the language *underneath* Python's fast tools — `ruff`, `uv`, and Hugging Face's `tokenizers` are Rust. Watch this space; the pattern "Python API, Rust core" is the new "Python API, C core."

### Python vs Go

| Dimension | Python | Go |
|-----------|--------|-----|
| Concurrency | GIL, asyncio | Goroutines (true parallelism) |
| Speed | Slower | Fast, compiled |
| Simplicity | Simple | Simple (by design) |
| AI role | Modeling & data | Infra: serving, networking, DevOps around AI |

**Verdict:** Go dominates *cloud infrastructure* (Docker, Kubernetes are Go). Python dominates the *models*. They coexist: models in Python, the platform serving them often in Go.

> **The senior framing:** *"Every one of these languages is faster than Python. None has Python's ecosystem or iteration speed for AI. The industry's answer isn't 'pick one' — it's a polyglot stack: Python to build and train, C++/CUDA underneath for math, Rust/Go around it for infrastructure."*

---

## 4. Interpreter, compiler, bytecode, virtual machine — the vocabulary

Beginners blur these words. Engineers use them precisely.

- **Compiler** — a program that *translates* source code from one language to another (usually to machine code), *ahead of time*, producing an artifact you run later. (C compiler → `.exe`.)
- **Interpreter** — a program that *executes* source code (or an intermediate form) *directly*, statement by statement, at run time. No separate binary is shipped.
- **Bytecode** — a compact, low-level, platform-*independent* instruction set — *not* machine code. Think of it as "assembly for a pretend CPU." Python source is compiled to bytecode.
- **Virtual Machine (VM)** — a software program that *pretends to be a CPU*, executing bytecode instruction by instruction. Python's VM is a giant loop (the "evaluation loop") that reads one bytecode op at a time and does what it says.

**The crucial insight:** Python is *both* compiled *and* interpreted. It **compiles** your source to bytecode, then **interprets** that bytecode on a virtual machine. Calling Python "just interpreted" is the most common beginner error and a fast way to lose credibility in an interview.

---

## 5. How Python actually runs your code

Here is the full pipeline. Memorize this diagram — it is the answer to "what happens when you run a Python file?"

```
  your_script.py  (source text — what you wrote)
        │
        ▼  ┌───────────────────────────────────────────┐
   [1] LEXER / TOKENIZER                                 │
        │   breaks text into tokens: NAME, OP, NUMBER…   │
        ▼                                                │  All of this happens
   [2] PARSER                                            │  INSIDE the `python`
        │   builds an Abstract Syntax Tree (AST)         │  executable, in memory,
        ▼   — a tree of the program's grammar            │  every time you run.
   [3] COMPILER                                          │
        │   walks the AST, emits BYTECODE (.pyc)         │
        ▼                                                │
   [4] PYTHON VIRTUAL MACHINE (PVM)                      │
        │   a loop: fetch bytecode op → execute → repeat │
        ▼                                                ┘
   Program output + effects (print, files, network…)
```

### Step by step, with a real example

Take one line: `x = 1 + 2`

1. **Tokenize:** `[NAME 'x'] [OP '='] [NUMBER 1] [OP '+'] [NUMBER 2]`
2. **Parse:** an AST node: `Assign(target=x, value=BinOp(1, Add, 2))`
3. **Compile:** bytecode roughly:
   ```
   LOAD_CONST   1
   LOAD_CONST   2
   BINARY_OP    + 
   STORE_NAME   x
   ```
   (Modern CPython may *constant-fold* `1 + 2` into `3` at compile time — an optimization; see Internals.)
4. **Execute on the PVM:** a **stack machine**. `LOAD_CONST 1` pushes 1; `LOAD_CONST 2` pushes 2; `BINARY_OP +` pops both, pushes 3; `STORE_NAME x` pops 3 and binds it to name `x`.

You will *see* real bytecode with the `dis` module in `04_Internals.md`. This is not abstract — you can inspect every step yourself.

### The `.pyc` file and `__pycache__`

The first time a *module* is imported, CPython caches its compiled bytecode in `__pycache__/module.cpython-312.pyc`. On later runs, if the source hasn't changed, CPython skips recompilation and loads the `.pyc` directly — a startup optimization. This is why you see `__pycache__` folders appear. (Your *top-level* script is not cached this way; only imported modules are.)

---

## 5.1 The whole thing from the ground up (plain-English walkthrough)

This topic confuses beginners because people throw around *interpreter, compiler, bytecode, CPython, VM* without saying what each one **is**. Let's build it from zero, one question at a time.

### Step 1 — What does the CPU understand?
You write `print("Hello")`. Can the CPU understand that? **No.** A CPU only understands binary **machine code**:
```
10110000
11001010
00101001
...
```
So *every* programming language must somehow become machine code before the CPU can run it.

### Step 2 — Then who understands Python?
The CPU doesn't. Something else must read your Python code — the **Python Interpreter**. The most common one is **CPython** (what you get from python.org).
```
   You ──write──▶ Python Code ──▶ CPython ──▶ CPU
```

### Step 3 — What is CPython?
**CPython is the official implementation of the Python language, written in the C programming language.** The name is literally **C + Python → CPython**, because the interpreter itself is written in C. It's just a normal program — like Chrome is a program, like VS Code is a program, CPython is a program.

### Step 4 — What happens when you run `python app.py`?
Say `app.py` contains `print("Hello")`. You run `python app.py` → **CPython starts working.**
```
   python app.py ──▶ CPython starts
```

### Step 5 — Does CPython directly execute your source code?
**No** — and this is where most people get confused. CPython first converts your source into **bytecode**.
```
   print("Hello") ──▶ CPython Compiler ──▶ Bytecode
```

### Step 6 — What is bytecode?
Bytecode is a **simpler set of instructions** — *not* machine code, *not* Python source, something **in between**:
```
   Python  ↓  Bytecode  ↓  Machine Code
```
`print("Hello")` might become something like:
```
   LOAD_NAME     print
   LOAD_CONST    "Hello"
   CALL_FUNCTION
   RETURN_VALUE
```
The CPU still can't understand this.

### Step 7 — Then who understands bytecode?
Not the CPU. CPython contains another component — the **Python Virtual Machine (PVM)** — which reads the bytecode **instruction by instruction**.
```
   Python Source ──▶ Compiler ──▶ Bytecode ──▶ PVM ──▶ Machine Instructions ──▶ CPU
```

### Step 8 — What is the Python Virtual Machine?
Don't picture another operating system or another computer. **The PVM is simply a part of the CPython program.** Think of CPython like a company with two departments:
```
   CPython
   ├── Compiler                  ← creates bytecode
   └── Python Virtual Machine    ← executes bytecode
```

### Step 9 — Why not compile straight to machine code?
Because Python is designed to be **portable**. The *same* bytecode runs everywhere, because each platform ships its own CPython (with its own PVM):
```
   Windows: Python → Bytecode → PVM → Windows CPU
   Linux:   Python → Bytecode → PVM → Linux CPU
   macOS:   Python → Bytecode → PVM → Mac CPU
```
One program, many operating systems.

### Step 10 — So why is Python called "interpreted"?
Years ago the simple story was: *Python Source → Interpreter → Runs.* Easy to teach, so beginners hear it first. But internally CPython actually does:
```
   Python Source → Compiler → Bytecode → PVM → Machine Code → CPU
```
So "Python is interpreted" is **partly true, but not the whole picture.**

### Step 11 — Then what is a compiler?
A **compiler converts one language into another.** In CPython: `Python Source → Compiler → Bytecode`. The crucial point: this compiler does **not** produce machine code — it produces **bytecode**.

### Step 12 — Then what is an interpreter?
An **interpreter executes instructions one at a time.** The PVM interprets the bytecode:
```
   Bytecode ──▶ PVM ──▶ execute one instruction ──▶ next ──▶ next ──▶ ...
```

### The complete picture
```
   You write  print("Hello")
        │
        ▼   python app.py
   CPython starts
        │
        ▼   Compiler (inside CPython)
   Bytecode
        │
        ▼   Python Virtual Machine (inside CPython)
   Machine Instructions
        │
        ▼
   CPU  ──▶  Screen:  Hello
```

### A one-line analogy
You write a letter in English, but the worker only understands binary signals:
- **You** write the letter → **Python source code.**
- A **translator** turns it into a standard instruction sheet → the **compiler** (produces **bytecode**).
- A **reader** reads each instruction off the sheet and tells the worker what to do → the **PVM** (the interpreter).
- The **worker** does the actual work → the **CPU.**

### The interview answer
> **"Is Python compiled or interpreted?"** — *Python (specifically CPython) is **both**. When you run a `.py` file, CPython first **compiles** the source into Python **bytecode**. Then the **Python Virtual Machine (PVM)** interprets that bytecode and executes it, which ultimately results in machine instructions carried out by the CPU. That's why saying Python is "just interpreted" is an oversimplification.*

---

## 6. Python implementations: CPython, PyPy, and friends

"Python" is a *language specification*. Multiple programs *implement* it.

- **CPython** — the reference implementation, written in **C**. When you download Python from python.org, this is what you get. It compiles to bytecode and runs the PVM in C. **99% of the world runs CPython.** When we say "Python internals," we mean CPython internals.

- **PyPy** — an alternative implementation with a **JIT (Just-In-Time) compiler**. It watches your running code, identifies hot loops, and compiles them to *native machine code on the fly*, often making pure-Python code 4–50× faster. The catch: weaker C-extension compatibility historically, so it's less used in the NumPy/PyTorch world (though improving).

- **Others worth naming:** *Jython* (runs on the JVM), *IronPython* (.NET), *MicroPython* (microcontrollers), *GraalPy* (GraalVM). And the huge recent story: **CPython itself is getting faster** — the "Faster CPython" project (3.11+), a **specializing adaptive interpreter** (3.11+, PEP 659), and the experimental **free-threaded / no-GIL build** and **JIT** (3.13+).

```
                LANGUAGE SPEC: "Python"
                        │
     ┌──────────────────┼───────────────────┬──────────────┐
     ▼                  ▼                   ▼              ▼
  CPython (C)        PyPy (JIT)          Jython (JVM)   MicroPython
  the default        speed for            legacy         embedded
  99% of use         pure-Python                         devices
```

> **JIT vs AOT:** *Ahead-Of-Time* (AOT) compilation (C, Rust) translates everything before you run. *Just-In-Time* (JIT) compilation (PyPy, Java's JVM) translates hot paths *while running*, using live data about what's actually slow. CPython (classic) does neither for your loops — it interprets bytecode. This is *the* reason pure-Python loops are slow, and *the* reason we push math into NumPy.

---

## 7. Why the GIL exists (a preview)

The **Global Interpreter Lock** is a mutex inside CPython that allows only **one thread to execute Python bytecode at a time**. It exists because CPython's memory management (reference counting — Module 09) is not thread-safe without it, and the GIL was the simplest way to keep the interpreter correct and single-threaded-fast.

Consequence: pure-Python, CPU-bound code **cannot** use multiple cores via threads. You use *processes* (multiprocessing) or drop to C (NumPy releases the GIL) for parallelism. This is Module 08's deep dive; know now only that it exists and *why* — a favorite interview probe. (The free-threaded 3.13+ build is beginning to remove it.)

---

## 8. The AI/ML Python ecosystem — the map

You will spend years in this ecosystem. Here is the terrain, so later modules have a home.

```
  ┌─────────────────────────────────────────────────────────────┐
  │ AGENTIC / LLM APPS  LangChain · LangGraph · CrewAI · MCP     │  Mod 21-22
  ├─────────────────────────────────────────────────────────────┤
  │ GENERATIVE AI       transformers · vLLM · RAG · vector DBs   │  Mod 21
  ├─────────────────────────────────────────────────────────────┤
  │ DEEP LEARNING       PyTorch · TensorFlow · Keras · JAX       │  Mod 19
  ├─────────────────────────────────────────────────────────────┤
  │ CLASSIC ML          scikit-learn · XGBoost · LightGBM        │  Mod 18
  ├─────────────────────────────────────────────────────────────┤
  │ DATA                NumPy · Pandas · Polars · SciPy          │  Mod 14
  ├─────────────────────────────────────────────────────────────┤
  │ VISUALIZATION       Matplotlib · Seaborn · Plotly            │  Mod 14
  ├─────────────────────────────────────────────────────────────┤
  │ SERVING / INFRA     FastAPI · Docker · Ray · MLflow · K8s    │  Mod 23
  ├─────────────────────────────────────────────────────────────┤
  │ THE LANGUAGE        CPython + the standard library           │  Mod 00-11
  └─────────────────────────────────────────────────────────────┘
```

Everything above the bottom layer is a *library*. The bottom layer — the language itself — is what Modules 00–11 make you master. **You cannot skip the base to reach the top.** Engineers who only know `import torch` but not how Python objects, references, and generators work hit a ceiling fast.

---

## 9. Career roadmap

```
  BEGINNER            →  INTERMEDIATE        →  AI ENGINEER          →  SENIOR / STAFF
  (Mod 00-05)            (Mod 06-13)            (Mod 14-23)             (Mod 24-25 + real work)
  ─────────              ────────────           ─────────────           ───────────────
  syntax, objects        OOP, DS&A,             NumPy→ML→DL→GenAI       system design,
  control flow           testing, internals     agents, serving         architecture,
  functions              packaging              MLOps, APIs             mentoring, tradeoffs
       │                     │                       │                       │
       ▼                     ▼                       ▼                       ▼
  build scripts         pass coding rounds     ship models to prod     design AI platforms
```

**Roles this curriculum targets:** Python Engineer → Data Scientist → ML Engineer → AI Engineer → Applied Scientist / Staff Engineer. The distinction: *Data Scientists* answer questions with data; *ML Engineers* put models in production; *AI Engineers* build systems (often on top of foundation models) that use ML as a component. This curriculum makes you all three, in order.

---

## 10. Advantages and disadvantages of Python (summary table)

| Advantages | Disadvantages |
|------------|---------------|
| Extremely readable, fast to write | Slow for CPU-bound pure-Python code |
| Massive ecosystem (PyPI, all of AI) | GIL limits threaded parallelism |
| Great glue language | High memory per object |
| Interactive (REPL, Jupyter) | Dynamic typing hides bugs until runtime |
| Cross-platform | Not ideal for mobile/embedded/ultra-low-latency |
| Gentle learning curve | Packaging/dependency history is messy |
| Batteries-included stdlib | Deployment heavier than a single binary |

---

## Summary

- Python is high-level, dynamically typed, garbage-collected, and **both compiled (to bytecode) and interpreted (on a VM)**.
- It dominates AI because it is the **most productive way to orchestrate fast C/CUDA libraries**, with the richest ecosystem and most readable syntax.
- Every other language is faster; the industry answer is a **polyglot stack**.
- The execution pipeline is **source → tokens → AST → bytecode → PVM**.
- **CPython** is the default C implementation; **PyPy** JITs for speed; CPython itself is getting a JIT and an optional no-GIL build.
- The **GIL** exists to keep reference counting thread-safe and blocks threaded CPU parallelism.

## Revision notes (read these before any interview)

1. Python = compiled to bytecode + interpreted on the PVM. **Not "just interpreted."**
2. Pipeline: **tokenize → parse (AST) → compile (bytecode) → execute (VM).**
3. Python is fast for AI because the math runs in **C/CUDA**, not Python.
4. **CPython** (default), **PyPy** (JIT). JIT compiles hot paths at runtime; classic CPython doesn't.
5. **GIL**: one thread runs bytecode at a time; use processes or C for CPU parallelism.
6. Every language comparison is a **trade-off**, never "X is better."
7. `.pyc` in `__pycache__` = cached bytecode of imported modules for faster startup.
