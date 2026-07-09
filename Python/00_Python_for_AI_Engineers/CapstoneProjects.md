# Projects & Capstones — Python for AI Engineers

The project ladder for this module. Since Module 00 is about *environment, tooling, and the execution model*, the projects are tools-and-introspection focused (real coding projects scale up fast from Module 01 onward). Build them in order; each is a portfolio-worthy artifact even at this stage.

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.**

---

## 10 Beginner projects

1. **Version reporter** — a script that prints Python version, executable path, and platform.
2. **Venv creator helper** — a `.ps1`/`.sh` that creates + activates a venv and installs a given `requirements.txt`.
3. **Bytecode viewer** — CLI that takes a `.py` file and prints its `dis` output.
4. **AST printer** — CLI that dumps the AST of a source file.
5. **Token counter** — count how many tokens of each type a file has (using `tokenize`).
6. **Package inspector** — given a package name, print its version, location, and dependencies.
7. **Logging demo** — a script showing all five log levels routed to both console and a file.
8. **Timeit comparator** — compares two code snippets and reports which is faster.
9. **Object-size explorer** — prints `sys.getsizeof` for a set of common objects with commentary.
10. **`.gitignore` generator** — writes a sensible Python `.gitignore` to the current folder.

## 10 Intermediate projects

1. **Environment doctor** (R3 upgraded) — full health report + JSON output.
2. **Dependency graph printer** — parse `requirements.txt` and show a tree of deps (use `importlib.metadata`).
3. **Import profiler** — measure how long `import <lib>` takes for several libraries.
4. **Pipeline visualizer** — for a given expression, print tokens → AST → bytecode side by side.
5. **Mini linter** — flag unused imports in a file using the `ast` module.
6. **Constant-fold detector** — report which expressions in a file get constant-folded.
7. **Reproducibility checker** — verify two environments have identical package versions; diff them.
8. **Log analyzer** — parse a log file and count entries per level, show error timeline.
9. **CLI project scaffolder (basic)** — generate a `src/` layout with one command.
10. **Benchmark suite** — run a battery of micro-benchmarks and output a Markdown report.

## 5 Advanced projects

1. **AST-based code transformer** — rewrite `print(...)` calls into `logging.info(...)` automatically.
2. **Bytecode diff tool** — compare bytecode of two function versions to see what an optimization changed.
3. **Multi-Python runner** — run the same script under several installed Python versions and compare results/timings.
4. **GIL demonstrator** — empirically show threads don't speed up CPU-bound work but processes do, with a plotted result.
5. **Custom `pyproject.toml` validator** — lint a `pyproject.toml` for missing/misconfigured fields.

## 3 Production-level projects

1. **`envctl` — a real CLI tool** (packaged, tested, typed, published-ready) that manages project environments: create, freeze, sync, doctor. Ship with `pyproject.toml`, tests, CI config, and a README.
2. **`pyxray` — a code introspection web service** (FastAPI): POST source code, get back tokens/AST/bytecode as JSON, containerized with Docker.
3. **`repro-guard` — a reproducibility CI gate**: a GitHub Action + script that fails a build if dependencies aren't pinned or the lockfile is stale.

---

## 🏆 ENTERPRISE CAPSTONE — "PyForge: The Project Bootstrapper & Environment Manager"

A single CLI tool that a team uses to scaffold, standardize, and health-check Python/AI projects — the tool you wish existed on day one. This is the capstone that proves you mastered Module 00.

### Requirements

**Functional**
- `pyforge new <name>` — scaffold a professional `src/`-layout project: `pyproject.toml`, `.gitignore`, `.pre-commit-config.yaml`, `src/<name>/`, `tests/`, `README.md`, license.
- `pyforge env create` — create a virtual environment (support `venv` and `uv` backends).
- `pyforge env freeze` / `env sync` — snapshot / reproduce dependencies.
- `pyforge doctor` — report interpreter, venv status, tool availability (ruff/black/mypy/pytest), and pinned-dependency health; exit non-zero if unhealthy.
- `pyforge inspect <file.py>` — output tokens, AST, and bytecode (reuse earlier projects).
- Rich, colorized terminal output; `--json` mode for CI.

**Non-functional**
- 100% type-hinted; passes `mypy --strict`, `ruff`, `black`.
- ≥85% test coverage with `pytest`.
- Cross-platform (Windows/macOS/Linux).
- Packaged and installable (`pip install pyforge` locally); publishable to PyPI.

### Architecture diagram

```
                          ┌───────────────────────────┐
   user @ terminal ─────▶ │        pyforge CLI         │  (argparse / typer)
                          │      (entry point)         │
                          └────────────┬──────────────┘
                                       │ dispatch
        ┌───────────────┬─────────────┼─────────────┬────────────────┐
        ▼               ▼             ▼             ▼                ▼
   ┌─────────┐   ┌────────────┐  ┌─────────┐  ┌──────────┐   ┌──────────────┐
   │ scaffold│   │  env mgr   │  │ doctor  │  │ inspect  │   │  reporters   │
   │ module  │   │(venv / uv) │  │ checks  │  │(tok/ast/ │   │ (rich / json)│
   │         │   │            │  │         │  │  dis)    │   │              │
   └────┬────┘   └─────┬──────┘  └────┬────┘  └────┬─────┘   └──────┬───────┘
        │              │              │            │                │
        ▼              ▼              ▼            ▼                ▼
   writes files   subprocess to   reads sys/    stdlib          formats output
   from templates  venv/uv/pip    importlib     tokenize/ast/dis  to console/JSON
```

### Folder structure

```
pyforge/
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/
│   └── pyforge/
│       ├── __init__.py
│       ├── __main__.py           # enables `python -m pyforge`
│       ├── cli.py                # argument parsing & dispatch
│       ├── scaffold.py           # project generation
│       ├── env.py                # venv/uv management
│       ├── doctor.py             # health checks
│       ├── inspect_code.py       # tokens/AST/bytecode
│       ├── reporters.py          # rich + JSON output
│       └── templates/            # jinja-style file templates
├── tests/
│   ├── test_scaffold.py
│   ├── test_env.py
│   ├── test_doctor.py
│   └── test_inspect.py
└── docs/
    └── usage.md
```

### Implementation plan / milestones

- **Milestone 1 — Skeleton (day 1–2):** repo, `pyproject.toml`, packaging so `pyforge --help` runs. CLI dispatch with `argparse` (or `typer`). Empty subcommands.
- **Milestone 2 — `inspect` (day 3):** implement tokens/AST/bytecode using stdlib. Add `--json`. Test it.
- **Milestone 3 — `doctor` (day 4–5):** detect venv (`sys.prefix != sys.base_prefix`), tool availability, dependency pinning. Non-zero exit on failure.
- **Milestone 4 — `env` (day 6–7):** create/freeze/sync via `subprocess` to `venv`/`uv`/`pip`. Handle both backends behind one interface.
- **Milestone 5 — `new` scaffolder (day 8–10):** template files (pyproject, gitignore, pre-commit, src, tests). Parameterize project name/author.
- **Milestone 6 — Polish (day 11–12):** `rich` output, coverage ≥85%, `mypy --strict` clean, docs, CI workflow.
- **Milestone 7 — Ship (day 13–14):** build wheel, test-install in a clean env, write README with GIFs, (optionally) publish to TestPyPI.

### Best practices to enforce

- Every module fully type-hinted; `mypy --strict` in CI.
- `ruff` + `black` in pre-commit; CI fails on violations.
- No `print` — use `logging` + `rich` reporters.
- `subprocess` calls use lists (not shell strings) and check return codes.
- Templates live in `templates/`, loaded via `importlib.resources` (works when installed).
- Secrets/config via env vars; nothing hardcoded.

### Testing strategy

- Unit-test each module in isolation; mock `subprocess` for `env` tests (Module 11 covers mocking).
- Integration test: `pyforge new demo` in a temp dir, then assert the tree exists and `pytest` runs inside it.
- Test `--json` output shape.
- Test `doctor` exit codes for healthy vs unhealthy envs.
- Run the whole suite across Python 3.11/3.12 in CI.

### Deployment

- Build with `uv build`/`python -m build` → wheel + sdist.
- Local install: `pip install dist/pyforge-*.whl` in a clean venv; verify `pyforge --help`.
- Optional: publish to **TestPyPI** first, then PyPI (Module 07 covers publishing).
- Optional: containerize `inspect` as a service (feeds the production project #2).

### Interview questions this project prepares you for

- "Walk me through what happens when Python runs a file." (Your `inspect` command *is* the answer.)
- "How would you standardize project setup across a team?" (This tool.)
- "How do you ensure reproducible environments?" (`doctor` + `freeze`/`sync`.)
- "How do you package and distribute a Python CLI?" (Your build/publish steps.)
- "How do you test code that shells out to other tools?" (Mocking `subprocess`.)

### Possible improvements (stretch goals)

- Plugin system so teams add custom scaffolds.
- Config profiles (`pyproject`-driven defaults per org).
- `pyforge upgrade` — bump and re-lock dependencies safely.
- TUI (with `textual`) for interactive project creation.
- Integrate with `cookiecutter` templates.
- Add a `pyforge bench` subcommand reusing your benchmark suite.

---

## How to treat these projects

- Beginner/Intermediate: 30–90 min each; build breadth and tool fluency.
- Advanced/Production: 1–3 days each; treat as portfolio pieces with READMEs and tests.
- **Capstone: 1–2 weeks.** Put it on GitHub. It demonstrates you understand Python's execution model *and* professional engineering hygiene — exactly what Module 00 set out to teach. It is a genuine talking point in interviews.
