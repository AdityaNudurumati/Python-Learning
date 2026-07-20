# Projects & Capstones — Python Internals

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** These are introspection/diagnostic tools — you build instruments that reveal the interpreter.

---

## 10 Beginner projects

1. **Refcount watcher** — show an object's count changing live.
2. **Object size reporter** — `getsizeof` for a battery of types with commentary.
3. **Cycle demo** — create/collect a reference cycle.
4. **GC dashboard** — print thresholds/counts, force collections.
5. **Interning explorer** — which values share identity.
6. **Bytecode viewer** — `dis` a file's functions.
7. **Constant-fold detector** — flag folded expressions.
8. **Frame printer** — walk the call stack.
9. **`__del__` order tracer** — visualize free timing.
10. **Slots vs dict sizer** — measure the difference.

## 10 Intermediate projects

1. **Leak finder** — `tracemalloc` snapshot diff tool.
2. **Referrer inspector** — "what keeps this alive?"
3. **Object graph printer** — walk referents to depth N.
4. **Symbol-table analyzer** — classify names per scope.
5. **Local-vs-global benchmark** — with disassembly.
6. **GC generation visualizer** — show promotion.
7. **Manual compile/exec REPL** — run source, show bytecode.
8. **Cycle breaker** — weakref refactoring helper.
9. **Adaptive-opcode spotter** — find specialized ops (3.11+).
10. **Memory timeline** — track RSS/allocations over a run.

## 5 Advanced projects

1. **Mini memory profiler** — decorate a function, report top allocation sites + growth.
2. **Reference-graph visualizer** — build a graph (ASCII/graphviz) of an object's references, cycle-aware.
3. **Bytecode disassembler + explainer** — annotate each opcode with its stack effect.
4. **Custom allocator hook demo** — use `PYTHONMALLOC=debug`/allocator APIs to detect corruption.
5. **Refcount simulator** — predict free timing from an operation trace, validated against `__del__`.

## 3 Production-level projects

1. **`memtrace` — a memory-profiling library** (packaged, typed, tested): snapshot diffs, leak detection, top-allocators report, decorators/context managers; ≥85% coverage.
2. **`pyxray` — a code/bytecode inspection tool** (CLI + optional web): tokens → AST → bytecode with explanations; leak/cycle diagnostics.
3. **`gctools` — GC/reference diagnostics**: referrer/referent graphs, cycle detection, generation stats, integrated with logging.

---

## 🏆 ENTERPRISE CAPSTONE — "PyLens: A Memory Profiler & Interpreter Inspector"

Build a professional diagnostic toolkit that makes CPython's internals *visible and actionable*: profile memory (find leaks and top allocators), inspect the object graph (referrers, cycles), and explore execution (tokens → AST → bytecode with explanations, frame/stack views). This is the tool you'll actually reach for when a real service leaks memory — and it demonstrates that you understand the interpreter at the level these companies hire for.

### Requirements

**Functional**
- **Memory profiling**: wrap a function/block (decorator + context manager); report total allocation, peak, and top-N allocation sites via `tracemalloc`; diff two snapshots to find growth (leak detection).
- **Object inspection**: given an object, report `id`, `type`, `getsizeof`, refcount, whether GC-tracked; list `get_referrers`/`get_referents`; build a reference graph to depth N (ASCII, cycle-aware).
- **Cycle detection**: find reference cycles reachable from a root (and identify which the cyclic GC would collect).
- **GC dashboard**: thresholds, per-generation counts, force collection and report freed objects.
- **Bytecode explorer**: source → tokens → AST → bytecode, with a plain-English note per opcode and the value-stack effect; flag constant folding and (3.11+) specialized opcodes.
- **Live memory monitor**: sample RSS/allocations over a run and print a timeline/summary.
- CLI (`pylens profile script.py`, `pylens inspect`, `pylens bytecode file.py`) + a Python API.

**Non-functional**
- Standard library only (`tracemalloc`, `gc`, `sys`, `dis`, `ast`, `tokenize`, `inspect`, `weakref`).
- Fully type-hinted; `mypy --strict`, `ruff`, `black` clean.
- ≥85% test coverage.
- Safe: read-only introspection; documents that it observes, doesn't modify, program state.

### Architecture diagram

```
                          ┌─────────────────────────────┐
   $ pylens <cmd>  ─────▶ │        PyLens CLI / API      │
                          └───────────────┬─────────────┘
        ┌───────────────┬─────────────────┼──────────────────┬────────────────┐
        ▼               ▼                 ▼                  ▼                ▼
   ┌──────────┐   ┌────────────┐   ┌────────────┐   ┌──────────────┐  ┌────────────┐
   │ MEMORY   │   │  OBJECT    │   │  GC         │   │  BYTECODE     │  │  REPORTERS │
   │ PROFILER │   │  INSPECTOR │   │  DASHBOARD  │   │  EXPLORER     │  │ (text/json)│
   │ tracemal-│   │ id/type/   │   │ thresholds/ │   │ tokenize→ast→ │  │            │
   │ loc diff │   │ refcount/  │   │ counts/     │   │ dis + explain │  │            │
   │ top-N    │   │ referrers/ │   │ collect     │   │ + stack effect│  │            │
   │ leaks    │   │ ref graph  │   │             │   │               │  │            │
   └────┬─────┘   └─────┬──────┘   └─────┬───────┘   └──────┬────────┘  └────────────┘
        │               │                │                  │
        └───────────────┴────────────────┴──────────────────┘
                       all read-only introspection of a live process / source
```

### Folder structure

```
pylens/
├── pyproject.toml
├── README.md · LICENSE · CHANGELOG.md · .gitignore · .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/pylens/
│   ├── __init__.py
│   ├── cli.py
│   ├── memory.py        # tracemalloc profiling, snapshot diff, leak detection
│   ├── objects.py       # object info, referrers/referents, reference graph
│   ├── cycles.py        # cycle detection
│   ├── gcdash.py        # gc stats + collection
│   ├── bytecode.py      # tokenize/ast/dis + opcode explanations
│   ├── monitor.py       # RSS/allocation timeline
│   └── reporters.py     # text + JSON output
├── tests/
│   ├── test_memory.py
│   ├── test_objects.py
│   ├── test_cycles.py
│   └── test_bytecode.py
├── examples/
│   ├── leaky.py         # a deliberately leaking script
│   └── cyclic.py        # a script with reference cycles
└── docs/
```

### Implementation plan / milestones

- **M1 (day 1–2):** `objects.py` — object info (id/type/size/refcount/tracked) + `get_referrers`/`get_referents`. Tests.
- **M2 (day 3):** `memory.py` — `tracemalloc` profiling decorator/context manager; top-N allocators; snapshot diff → leak report.
- **M3 (day 4):** `cycles.py` — walk referents by `id`, detect cycles; cross-check with `gc.garbage`/`gc.collect`.
- **M4 (day 5):** `gcdash.py` — thresholds, per-generation counts, forced collection stats.
- **M5 (day 6):** `bytecode.py` — tokens → AST → bytecode; per-opcode explanation + stack effect; flag folding/specialization.
- **M6 (day 7):** `monitor.py` — RSS/allocation timeline over a run.
- **M7 (day 8):** `cli.py` + reporters (`--json`); wire everything.
- **M8 (day 9–10):** tests ≥85% (use `examples/leaky.py` and `cyclic.py` as fixtures), mypy strict, docs, README with real profiling walkthroughs.

### Best practices to enforce
- **Read-only**: the tool observes; it must not alter the profiled program's behavior (beware `getrefcount`'s temp ref — document and account for it).
- Reference-graph walks must be **cycle-safe** (track visited by `id`).
- Explanations should be **accurate** (map opcodes to real semantics; note version differences for the adaptive interpreter).
- Separate collection (raw data) from reporting (text/JSON) — testable.
- Document each command's cost (profiling adds overhead).

### Testing strategy
- Object info: known objects → asserted type/size/tracked; referrers include the expected holder.
- Memory: run `leaky.py` → the report flags the growing allocation site; a non-leaky run shows stable memory.
- Cycles: `cyclic.py` → detector finds the cycle; a DAG shows none.
- Bytecode: known source → expected opcodes; constant folding flagged.
- Determinism: pin inputs (no reliance on absolute `id`/addresses in assertions — compare structure).
- Run across 3.11/3.12 (adaptive-opcode differences handled).

### Deployment
- Package + install; `pylens profile examples/leaky.py` prints a leak report.
- Optional: a web UI (FastAPI + static HTML) rendering the reference graph and bytecode (bridges Module 23).

### Interview questions this project prepares you for
- "How does Python manage memory / what's reference counting + GC?" (Your whole tool.)
- "How would you find a memory leak in production?" (Your `tracemalloc` diff + referrer graph.)
- "What keeps an object alive / how do cycles work?" (Your inspector + cycle detector.)
- "Walk me through source → bytecode." (Your bytecode explorer.)
- "Why does the GIL exist?" (You can answer from refcount first principles.)

### Possible improvements (stretch)
- Flame-graph / graphviz output for the reference graph.
- Live attach to a running process (via `py-spy`-style sampling or `gc` hooks).
- Track allocation by type over time.
- Integrate with the free-threaded build to compare behavior.
- Export reports to HTML dashboards.
- Detect common leak patterns automatically (unbounded caches, lingering listeners).

---

## How to treat these
- Beginner/Intermediate: 30–120 min; each reveals one internal mechanism.
- Advanced/Production: 1–5 days; a working memory profiler is a genuinely useful, resume-worthy tool.
- **Capstone: ~2 weeks.** PyLens is the ultimate proof of internals mastery — it turns invisible interpreter mechanics into a practical diagnostic tool, exactly the depth that makes you unbluffable in senior interviews and effective when a real service leaks memory at 3 a.m.
