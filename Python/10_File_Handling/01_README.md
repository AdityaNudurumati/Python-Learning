# Module 10 — File Handling

> **Goal:** Read and write every data format you'll meet in real work — plain text, CSV, JSON, XML, YAML, Pickle, Parquet, Excel, and binary — correctly (right encoding, safe cleanup, streaming for large files) and idiomatically (`pathlib`, context managers). Data engineering *is* file handling: datasets arrive as CSV/Parquet/JSON, configs as YAML/TOML, models as pickles/checkpoints. Getting I/O right — encodings, resource safety, memory — is a daily, foundational skill.

---

## Why this module exists

Programs are useless without input and output. In AI/data work, you constantly load datasets, save models, parse configs, and export results. Beginners hit real bugs here: `UnicodeDecodeError` from wrong encodings, leaked file handles, loading a 10GB CSV into RAM and crashing, or deserializing an untrusted pickle (a remote-code-execution hole). This module makes you fluent and safe across formats and teaches the streaming mindset that scales to large data.

---

## Learning objectives

By the end you will be able to:

1. Open files with the right **mode** and **encoding**, always cleaning up with `with`.
2. Distinguish **text vs binary** I/O and handle **encodings** (UTF-8) correctly.
3. Use **`pathlib`** for modern, cross-platform path handling.
4. Read/write **CSV** (`csv` module), **JSON** (`json`), **XML** (`ElementTree`), **YAML** (`pyyaml`).
5. Use **Pickle** — and understand its **security risk**.
6. Read/write **Parquet** (`pyarrow`) and **Excel** (`openpyxl`/pandas) at a high level.
7. Handle **binary files** and fixed layouts with `struct`.
8. Use **compression** (`gzip`, `zipfile`, `tarfile`).
9. **Stream** large files line-by-line / in chunks for O(1) memory.
10. Choose the **right format** for a task (row vs columnar, human vs machine, portable vs fast).

---

## Prerequisites

- [Module 06](../06_Exception_Handling/) (context managers, `with`), [Module 03](../03_Functions/) (generators — streaming), [Module 04](../04_Python_Collections/) (dicts/lists — the shape of parsed data).

---

## Concept map

```
                              FILE HANDLING
                                   │
      ┌───────────────┬────────────┼────────────┬──────────────────┐
      ▼               ▼            ▼            ▼                  ▼
   THE BASICS     TEXT FORMATS  DATA FORMATS  BINARY &          SCALE
                                              COMPRESSION
  ┌──────────┐  ┌───────────┐ ┌───────────┐ ┌───────────┐   ┌────────────┐
  │ open()   │  │ plain text│ │ CSV       │ │ raw bytes │   │ streaming  │
  │ modes    │  │ encodings │ │ JSON      │ │ struct    │   │ (line/chunk│
  │ with     │  │ pathlib   │ │ XML       │ │ gzip      │   │  generators│
  │ text vs  │  │           │ │ YAML      │ │ zipfile   │   │ chunked    │
  │ binary   │  │           │ │ Pickle(!) │ │ tarfile   │   │ read)      │
  │ buffering│  │           │ │ Parquet   │ │           │   │ format     │
  │          │  │           │ │ Excel     │ │           │   │ choice     │
  └──────────┘  └───────────┘ └───────────┘ └───────────┘   └────────────┘
```

---

## How to work through this module (numbered = study order)

| Order | File | Focus |
|-------|------|-------|
| 1 | `01_README.md` | This overview. |
| 2 | `02_Theory.md` | Modes, encodings, every format, streaming. |
| 3 | `03_Examples.md` | Read/write each format hands-on. |
| 4 | `04_Internals.md` | Buffering, file descriptors, encoding, mmap. |
| 5 | `05_CommonMistakes.md` | Encoding errors, leaks, pickle danger, OOM. |
| 6 | `06_BestPractices.md` | pathlib, with, streaming, format choice, safety. |
| 7 | `07_CheatSheet.md` | Format + API reference. |
| 8 | `08_InterviewQuestions.md` | Encodings, streaming, format trade-offs. |
| 9 | `09_CodingExercises.md` | Parsers, converters, streaming pipelines. |
| 10 | `10_CapstoneProjects.md` | Build the "Universal Data Converter" capstone. |
| 11 | `11_Resources.md` | Deepen. |

---

## Module deliverable

You've finished Module 10 when you can, without notes:

1. Open a file with an explicit encoding and `with`, and explain what each guarantees.
2. Read/write CSV and JSON idiomatically, handling headers and nested data.
3. Stream a multi-gigabyte file line-by-line and explain why memory stays flat.
4. Explain why unpickling untrusted data is dangerous and what to use instead.
5. Choose between CSV, JSON, and Parquet for a given dataset and justify it.

Tick Module 10 in the [root tracker](../README.md#progress-tracker) when all five are automatic.
