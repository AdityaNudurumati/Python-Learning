# Module 00 — Python for AI Engineers

> **Goal:** Before you write a single line of Python, understand *what Python is*, *why it runs the AI world*, *how it actually executes on your machine*, and *how professionals set up their environment and tools*. This module gives you the mental model and the workshop. Everything after it is practice.

---

## Why this module exists

Most people learn Python by memorizing syntax and never understanding the machine underneath. They can write `print("hello")` but cannot explain what happened between pressing Enter and seeing text on screen. That gap is exactly what separates a *coder* from an *engineer* — and it is exactly what senior interviewers probe for.

This module closes that gap **first**, so every later module lands on solid ground.

---

## Learning objectives

By the end of this module you will be able to:

1. Explain **why Python dominates AI/ML** and where it is (and isn't) the right tool.
2. Compare Python to **C++, Java, Rust, and Go** with concrete trade-offs.
3. Describe Python's **execution pipeline**: source → tokens → AST → bytecode → interpreter loop.
4. Distinguish **CPython, PyPy, and other runtimes** and know when each matters.
5. Explain what **the interpreter, the compiler, bytecode, and the virtual machine** each do.
6. Install Python correctly and manage **virtual environments** (`venv`, `conda`, `uv`, `poetry`).
7. Structure a **professional Python project** with linting, formatting, typing, testing, and logging.
8. Configure `pip`, `conda`, `uv`, and `poetry` and know which to reach for.
9. Write **PEP 8-compliant, type-hinted, linted, formatted** code from day one.
10. Debug and log like a professional.

---

## Prerequisites

- **None.** This is the true starting point. You need only a computer and the willingness to read carefully.

---

## Concept map

```
                         PYTHON FOR AI ENGINEERS
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
   WHY PYTHON               HOW IT RUNS                 THE WORKSHOP
        │                          │                          │
  ┌─────┴─────┐         ┌──────────┼──────────┐      ┌────────┼────────┐
  │ ecosystem │         │  source → bytecode  │      │ install python  │
  │ vs C++    │         │  interpreter loop   │      │ venv/conda/uv   │
  │ vs Java   │         │  CPython / PyPy     │      │ pip / poetry    │
  │ vs Rust   │         │  the VM             │      │ PEP8 / linting  │
  │ vs Go     │         │  compilation model  │      │ typing / tests  │
  │ careers   │         │  GIL (preview)      │      │ logging / debug │
  └───────────┘         └─────────────────────┘      └─────────────────┘
```

---

## How to work through this module

| Order | File | What to do |
|-------|------|-----------|
| 1 | `02_Theory.md` | Read slowly. This is the conceptual core. |
| 2 | `04_Internals.md` | Read after Theory to see the machine underneath. |
| 3 | `03_Examples.md` | Type every command. Set up your real environment now. |
| 4 | `06_BestPractices.md` | Configure your tools to match this. |
| 5 | `05_CommonMistakes.md` | Pre-empt the traps before you hit them. |
| 6 | `07_CheatSheet.md` | Bookmark. Return to it constantly. |
| 7 | `09_CodingExercises.md` | Do the setup + tooling exercises. |
| 8 | `08_InterviewQuestions.md` | Answer aloud. Write the answers. |
| 9 | `10_CapstoneProjects.md` | Build the "Project Bootstrapper" capstone. |
| 10 | `11_Resources.md` | Bookmark the canonical references. |

---

## Deliverable for this module

You have *finished* Module 00 when you can, from a blank folder and an empty terminal:

1. Create a virtual environment, activate it, and explain what it isolated and why.
2. Install a package, freeze dependencies, and reproduce the environment elsewhere.
3. Draw the source→bytecode→VM pipeline from memory.
4. Set up a project with `ruff`, `black`, `mypy`, `pytest`, and structured logging.
5. Explain to a friend, without notes, why AI is written in Python.

If you can do all five, tick Module 00 in the [root progress tracker](../README.md#progress-tracker) and move to Module 01.
