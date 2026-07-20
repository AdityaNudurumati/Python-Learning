# Module 09 — Python Internals

> **Goal:** Open the hood completely. Understand *how CPython actually works*: how objects are laid out in memory, how **reference counting** and the **cyclic garbage collector** reclaim memory, how **pymalloc** allocates, how **frames** and the **call stack** drive execution, how source becomes **bytecode**, and how to read the **CPython source**. Every intuition from Modules 00–08 (the GIL, `is`/`==`, mutability, GC, `__slots__`) gets its rigorous foundation here. This is the knowledge that makes you *unbluffable* in a senior interview.

---

## Why this module exists

You've been told "Python manages memory for you," "everything is an object," "the GIL exists because of reference counting." This module proves all of it — with `sys`, `gc`, `dis`, and CPython source. Understanding internals lets you: debug memory leaks and cycles, reason about performance, explain the GIL precisely, optimize with `__slots__`/interning knowledgeably, and read the interpreter you rely on. It's the difference between *using* Python and *understanding* it.

---

## Learning objectives

By the end you will be able to:

1. Explain the **CPython object model**: `PyObject`, refcount, type pointer.
2. Explain **reference counting** — how it works, its cost, and its limitation (cycles).
3. Explain the **cyclic garbage collector**: generations, when it runs, how it finds cycles.
4. Explain **memory allocation**: pymalloc, arenas/pools/blocks, the small-object allocator.
5. Distinguish **stack vs heap** in CPython and describe **frame objects** and the call stack.
6. Explain **namespaces and symbol tables** at the implementation level.
7. Read and reason about **bytecode** with `dis`; understand the **code object**.
8. Explain the **import system internals** (from Module 07) at the C level.
9. Navigate the **CPython source tree** (`ceval.c`, `Objects/`, `Include/`).
10. Explain **why the GIL exists** from first principles (refcount thread-safety).

---

## Prerequisites

- All of Modules 00–08, especially [00](../00_Python_for_AI_Engineers/) (pipeline/bytecode), [01](../01_Python_Fundamentals/) (object model, GC intuition), [08](../08_Advanced_Python/) (GIL).

---

## Concept map

```
                          PYTHON INTERNALS (CPython)
                                    │
      ┌──────────────┬──────────────┼──────────────┬────────────────┐
      ▼              ▼              ▼              ▼                ▼
  OBJECT MODEL   MEMORY MGMT   EXECUTION       BYTECODE         SOURCE
                                MODEL                            TOUR
  ┌──────────┐  ┌───────────┐ ┌───────────┐ ┌───────────┐   ┌────────────┐
  │ PyObject │  │refcounting│ │frames     │ │dis module │   │ceval.c     │
  │ refcount │  │cyclic GC  │ │call stack │ │code object│   │Objects/    │
  │ type ptr │  │generations│ │value stack│ │opcodes    │   │Include/    │
  │everything│  │pymalloc   │ │namespaces │ │peephole/  │   │Python/     │
  │is object │  │arena/pool │ │symbol tbl │ │specializ. │   │Grammar/    │
  │interning │  │ /block    │ │stack vs   │ │           │   │devguide    │
  │          │  │GIL (why)  │ │ heap      │ │           │   │            │
  └──────────┘  └───────────┘ └───────────┘ └───────────┘   └────────────┘
```

---

## How to work through this module (numbered = study order)

| Order | File | Focus |
|-------|------|-------|
| 1 | `01_README.md` | This overview. |
| 2 | `02_Theory.md` | Object model, refcounting, GC, memory, frames, bytecode. |
| 3 | `03_Examples.md` | Watch refcounts, cycles, bytecode with your own eyes. |
| 4 | `04_Internals.md` | Deeper: C structs, pymalloc layers, the eval loop. |
| 5 | `05_CommonMistakes.md` | Refcount myths, cycle leaks, `gc` misuse. |
| 6 | `06_BestPractices.md` | Memory-aware coding; when internals matter. |
| 7 | `07_CheatSheet.md` | `sys`/`gc`/`dis` + internals reference. |
| 8 | `08_InterviewQuestions.md` | GC, refcounting, GIL, bytecode — senior staples. |
| 9 | `09_CodingExercises.md` | Leak hunting, cycle detection, bytecode reading. |
| 10 | `10_CapstoneProjects.md` | Build the "Memory Profiler & Bytecode Explorer" capstone. |
| 11 | `11_Resources.md` | CPython source, books, talks. |

---

## Module deliverable

You've finished Module 09 when you can, without notes:

1. Draw a `PyObject` and explain refcount + type pointer.
2. Explain reference counting, its immediate-free behavior, and why it can't handle cycles.
3. Explain the generational cyclic GC: what triggers it, how it reclaims cycles.
4. Explain why the GIL exists from refcounting first principles.
5. Read a `dis` disassembly and explain the stack operations and the code object.

Tick Module 09 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
