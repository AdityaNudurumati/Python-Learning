# Python → AI Engineer: The Complete Curriculum

> A university-grade, industry-hardened path from *complete beginner* to *expert Python & AI Engineer* capable of building **AI, ML, Data Science, Generative AI, and Agentic AI** systems — and clearing interviews at Google, Microsoft, Amazon, Meta, OpenAI, Anthropic, NVIDIA, Apple, Uber, Airbnb, Stripe, and Netflix.

This is not a tutorial. It is a **curriculum**. Every module is written like a professional textbook chapter: definition → why it exists → the problem it solves → real-world analogy → ASCII visualization → memory model → execution flow → CPython internals → complexity → mistakes → best practices → industry usage → interview questions → capstones.

---

## How to use this repository

1. **Go in order.** Modules build on each other. Module 09 (Internals) will not make sense without Module 01 (Fundamentals).
2. **Read → Type → Break → Explain.** For every concept: read the theory, *type* the examples (never copy-paste), deliberately *break* the code to see the error, then *explain* it aloud as if teaching. Teaching is the highest-retention activity in the [learning pyramid](#the-learning-loop).
3. **Do the exercises before the projects.** Exercises build reflexes; projects build judgment.
4. **Every module ends with a capstone.** If you cannot build the capstone from scratch, you have not learned the module — reread it.
5. **Track your progress** in the checklist below.

### The learning loop

```
        ┌──────────────────────────────────────────────┐
        │                                                │
        ▼                                                │
   READ theory ──▶ TYPE examples ──▶ BREAK it ──▶ EXPLAIN it
   (understand)    (muscle memory)   (build a      (lock it into
                                      mental model)  long-term memory)
        │                                                ▲
        └────────────▶ BUILD the capstone ───────────────┘
```

---

## Repository layout

Each module folder contains these 11 files. **They are numbered in the exact order you should study them** — just open them top to bottom:

| Order | File | Purpose |
|-------|------|---------|
| 1 | `01_README.md` | Module overview, learning objectives, prerequisites, roadmap |
| 2 | `02_Theory.md` | Deep conceptual explanations with diagrams and internals |
| 3 | `03_Examples.md` | Runnable, annotated code for every concept |
| 4 | `04_Internals.md` | CPython behavior, memory, bytecode, GC, performance |
| 5 | `05_CommonMistakes.md` | The traps, why they happen, how to avoid them |
| 6 | `06_BestPractices.md` | How senior engineers actually write this code |
| 7 | `07_CheatSheet.md` | Dense quick-reference for revision & interviews |
| 8 | `08_InterviewQuestions.md` | Conceptual + coding questions with model answers |
| 9 | `09_CodingExercises.md` | Beginner → Advanced → Real-world → LeetCode-style |
| 10 | `10_CapstoneProjects.md` | Project ladder: 10 beginner → 1 enterprise capstone |
| 11 | `11_Resources.md` | Curated books, docs, papers, talks, courses |

> **How to study a module:** open `01_README.md` first, then work straight down the numbered files to `11_Resources.md`. The numbers *are* the learning path.

---

## Curriculum map

### Part I — Core Python (Modules 00–11)
| # | Module | You will master |
|---|--------|-----------------|
| 00 | [Python for AI Engineers](00_Python_for_AI_Engineers/) | Ecosystem, interpreter, CPython, tooling, environments |
| 01 | [Python Fundamentals](01_Python_Fundamentals/) | Objects, memory model, mutability, scope, namespaces |
| 02 | [Control Flow](02_Control_Flow/) | Branching, loops, `match`, pattern matching |
| 03 | [Functions](03_Functions/) | Closures, decorators, generators, functional programming |
| 04 | [Python Collections](04_Python_Collections/) | list/dict/set internals, `collections`, `heapq`, `bisect` |
| 05 | [Object-Oriented Programming](05_Object_Oriented_Programming/) | Inheritance, magic methods, descriptors, metaclasses, SOLID |
| 06 | [Exception Handling](06_Exception_Handling/) | Custom exceptions, context managers, resource safety |
| 07 | [Modules, Packages, Imports](07_Modules_Packages_Imports/) | Import system, packaging, publishing to PyPI |
| 08 | [Advanced Python](08_Advanced_Python/) | asyncio, threads, processes, GIL, dataclasses, typing |
| 09 | [Python Internals](09_Python_Internals/) | Refcounting, GC, bytecode, frames, CPython source |
| 10 | [File Handling](10_File_Handling/) | Text, CSV, JSON, YAML, Pickle, Parquet, compression |
| 11 | [Testing](11_Testing/) | pytest, mocking, coverage, TDD |

### Part II — CS Foundations (Modules 12–13)
| # | Module | You will master |
|---|--------|-----------------|
| 12 | [Data Structures](12_Data_Structures/) | Lists, trees, tries, heaps, graphs, union-find, segment trees |
| 13 | [Algorithms](13_Algorithms/) | Sorting, DP, backtracking, graphs, sliding window, bit tricks |

### Part III — Math & Data (Modules 14–17)
| # | Module | You will master |
|---|--------|-----------------|
| 14 | [Python for Data Science](14_Python_for_Data_Science/) | NumPy, Pandas, Polars, viz, EDA, feature engineering |
| 15 | [Statistics](15_Statistics/) | Probability, distributions, hypothesis testing, A/B tests |
| 16 | [Linear Algebra](16_Linear_Algebra/) | Vectors, matrices, eigen-decomposition, SVD, tensors |
| 17 | [Calculus for AI](17_Calculus_for_AI/) | Derivatives, gradients, optimization, backprop intuition |

### Part IV — AI/ML (Modules 18–22)
| # | Module | You will master |
|---|--------|-----------------|
| 18 | [Machine Learning](18_Machine_Learning/) | scikit-learn, model eval, pipelines, tuning |
| 19 | [Deep Learning](19_Deep_Learning/) | PyTorch, TensorFlow, CNNs, RNNs, Transformers, attention |
| 20 | [Natural Language Processing](20_Natural_Language_Processing/) | Tokenization, embeddings, spaCy, sentence transformers |
| 21 | [Generative AI](21_Generative_AI/) | LLMs, RAG, vector DBs, fine-tuning, LoRA/QLoRA, guardrails |
| 22 | [Agentic AI](22_Agentic_AI/) | Agents, tool calling, MCP, LangGraph, multi-agent systems |

### Part V — Engineering & Interviews (Modules 23–25)
| # | Module | You will master |
|---|--------|-----------------|
| 23 | [AI Engineering](23_AI_Engineering/) | FastAPI, Docker, Kafka, MLflow, Kubernetes, model serving |
| 24 | [System Design for AI](24_System_Design_for_AI/) | RAG architecture, recommendation/search systems, scaling |
| 25 | [Interview Preparation](25_Interview_Preparation/) | Company-wise prep, mock interviews, behavioral |

---

## Progress tracker

- [ ] Module 00 — Python for AI Engineers
- [ ] Module 01 — Python Fundamentals
- [ ] Module 02 — Control Flow
- [ ] Module 03 — Functions
- [ ] Module 04 — Python Collections
- [ ] Module 05 — Object-Oriented Programming
- [ ] Module 06 — Exception Handling
- [ ] Module 07 — Modules, Packages, Imports
- [ ] Module 08 — Advanced Python
- [ ] Module 09 — Python Internals
- [ ] Module 10 — File Handling
- [ ] Module 11 — Testing
- [ ] Module 12 — Data Structures
- [ ] Module 13 — Algorithms
- [ ] Module 14 — Python for Data Science
- [ ] Module 15 — Statistics
- [ ] Module 16 — Linear Algebra
- [ ] Module 17 — Calculus for AI
- [ ] Module 18 — Machine Learning
- [ ] Module 19 — Deep Learning
- [ ] Module 20 — Natural Language Processing
- [ ] Module 21 — Generative AI
- [ ] Module 22 — Agentic AI
- [ ] Module 23 — AI Engineering
- [ ] Module 24 — System Design for AI
- [ ] Module 25 — Interview Preparation

---

## Prerequisites

- A computer (Windows/macOS/Linux) with admin rights to install software.
- Curiosity and consistency. **1–2 hours/day for ~9–12 months** takes a disciplined beginner to job-ready AI engineer.
- No prior programming knowledge required. We start from zero in Module 00.

## A note on honesty

This curriculum will make you *capable*. It will not make you *hired* by itself — that requires building a portfolio, contributing to open source, and doing real mock interviews. Every module points you toward those. Treat the capstones as portfolio pieces.

---

*Built as a living document. Study it. Improve it. Teach from it.*
