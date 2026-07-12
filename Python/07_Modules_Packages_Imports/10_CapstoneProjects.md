# Projects & Capstones — Modules, Packages, Imports

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Every project is about structuring, packaging, and shipping code.

---

## 10 Beginner projects

1. **Math utilities module** — importable, with a main guard.
2. **String toolkit package** — `mypkg/` with several modules + `__init__` API.
3. **Unit converter package** — sub-packages per category.
4. **Config reader module** — reusable across scripts.
5. **Logger setup module** — one import to configure logging.
6. **Runnable package** — `python -m mypkg` prints a report.
7. **Constants/enums module** — shared values.
8. **Validators package** — email/phone/date validators.
9. **Dynamic plugin loader** — import modules from a folder.
10. **Version reporter** — reads its own `__version__`.

## 10 Intermediate projects

1. **src/ layout starter** — installable package + tests + CLI script.
2. **CLI calculator** — `[project.scripts]` console command.
3. **Multi-module data toolkit** — clean absolute imports throughout.
4. **Plugin framework** — discover/register plugins.
5. **Wheel-building demo** — build + install + verify.
6. **Extras-based feature flags** — optional dependency groups.
7. **Circular-import refactor** — take a tangled project and untangle it.
8. **Namespace package demo** — split a package across dirs.
9. **Compat shim library** — version-aware imports.
10. **TestPyPI publish** — publish a small utility to TestPyPI.

## 5 Advanced projects

1. **Publishable open-source library** — full metadata, CI, docs, PyPI.
2. **Entry-point plugin ecosystem** — third-party packages extend your app.
3. **Custom importer** — import from a DB/URL via `importlib.abc`.
4. **Monorepo with multiple packages** — shared internal lib, no cycles.
5. **Lazy-loading framework** — defer heavy imports transparently.

## 3 Production-level projects

1. **`utilkit` — a published utility library** (PyPI): tested, typed, documented, CI-published, SemVer'd, with a changelog.
2. **`pluginhub` — a plugin platform**: entry-point discovery, versioned plugin API, isolation.
3. **`projgen` — a project scaffolder** (like `cookiecutter`-lite): generates `src/`-layout packages with `pyproject.toml`, tests, CI (bridges Module 00's PyForge).

---

## 🏆 ENTERPRISE CAPSTONE — "DevKit: A Published, Plugin-Extensible CLI Toolkit"

Build and **publish to PyPI** a real, professional command-line toolkit that bundles several developer utilities — and is *extensible via plugins* other packages can register. This capstone forces mastery of the whole module: package structure, the import system, entry points, packaging, versioning, and publishing. The deliverable is a genuinely installable tool: `pip install devkit`.

### Requirements

**Functional**
- A **CLI** (`devkit <command>`) bundling utilities: e.g. `devkit hash <file>`, `devkit serve <dir>`, `devkit json format`, `devkit uuid`, `devkit time`.
- **Sub-command architecture**: each command is its own module under a `commands/` package; the CLI auto-discovers them (import machinery in action).
- **Plugin system via entry points**: third-party packages can register new `devkit` commands by declaring an entry point — your app discovers them at runtime via `importlib.metadata`.
- **`python -m devkit`** works (via `__main__.py`) *and* the `devkit` console script works (via `[project.scripts]`).
- **Version command** (`devkit --version`) reads `importlib.metadata.version`.
- Clean **public API** in `__init__.py` for programmatic use (`from devkit import hash_file`).

**Non-functional**
- **`src/` layout**, `pyproject.toml`, `hatchling`/`setuptools` backend.
- Fully type-hinted; `mypy --strict`, `ruff`, `black` clean.
- ≥85% test coverage.
- **Published** to TestPyPI (and optionally PyPI) with SemVer + a `CHANGELOG.md`.
- CI (GitHub Actions) that tests, builds, and (optionally) publishes on tag.

### Architecture diagram

```
   $ devkit hash file.txt            ┌───────────────────────────────┐
   $ python -m devkit  ───────────▶  │        CLI DISPATCHER          │
                                     │  (argparse/typer, --version)   │
                                     └───────────────┬───────────────┘
        ┌────────────────────┬───────────────────────┼────────────────────┐
        ▼                    ▼                        ▼                    ▼
   ┌──────────┐        ┌──────────┐            ┌──────────────┐    ┌──────────────┐
   │ built-in │        │ built-in │            │  PLUGIN       │    │  PLUGIN       │
   │ commands │  ...   │ commands │            │  DISCOVERY    │◀──▶│ (3rd-party    │
   │ (hash,   │        │ (serve,  │            │ (entry points │    │  package      │
   │  uuid…)  │        │  json…)  │            │  via          │    │  registers a  │
   │          │        │          │            │  importlib.   │    │  devkit cmd)  │
   └────┬─────┘        └────┬─────┘            │  metadata)    │    └──────────────┘
        │ auto-discovered   │                  └──────┬────────┘
        └────────┬──────────┘                         │
                 ▼                                     ▼
       commands/ package (import machinery)   entry_points("devkit.commands")
```

### Folder structure

```
devkit/
├── pyproject.toml
├── README.md · LICENSE · CHANGELOG.md · .gitignore · .pre-commit-config.yaml
├── .github/workflows/ci.yml         # test/build/publish
├── src/devkit/
│   ├── __init__.py                  # public API + __version__ via metadata
│   ├── __main__.py                  # python -m devkit
│   ├── cli.py                       # dispatcher, --version, help
│   ├── discovery.py                 # find built-in + entry-point commands
│   └── commands/
│       ├── __init__.py
│       ├── hash_cmd.py
│       ├── uuid_cmd.py
│       ├── json_cmd.py
│       ├── serve_cmd.py
│       └── time_cmd.py
├── tests/
│   ├── test_cli.py
│   ├── test_commands.py
│   └── test_discovery.py
├── examples/
│   └── devkit-plugin-demo/          # a sample third-party plugin package
└── docs/
```

### Implementation plan / milestones

- **M1 (day 1–2):** `src/` layout + `pyproject.toml` (scripts + entry-point group). `devkit --version` works via metadata.
- **M2 (day 3):** `cli.py` dispatcher (argparse or typer); one command (`hash`). `python -m devkit` + console script both run.
- **M3 (day 4):** more built-in commands (`uuid`, `json`, `time`, `serve`); each its own module.
- **M4 (day 5):** `discovery.py` — auto-discover commands in `commands/` (import machinery) and merge with entry-point plugins (`importlib.metadata.entry_points`).
- **M5 (day 6):** build the sample plugin package in `examples/` that registers a `devkit` command via entry points; prove discovery works when it's installed.
- **M6 (day 7):** tests ≥85% (dispatch, each command, discovery with/without plugins); mypy strict.
- **M7 (day 8):** `python -m build`, `twine check`, publish to **TestPyPI**, install in a clean venv, verify. CI workflow.
- **M8 (day 9–10):** docs, README with usage + plugin-authoring guide, `CHANGELOG.md`, SemVer tag, (optional) publish to PyPI.

### Best practices to enforce
- **Absolute imports** throughout `src/devkit`.
- Commands are **auto-discovered** (don't hardcode a giant if/elif) — showcase the import system.
- **Entry points** for third-party extensibility — the professional plugin pattern.
- `__init__.py` exposes a clean programmatic API; `__version__` from metadata (single source of truth).
- **TestPyPI first**; SemVer; changelog; CI builds and validates.
- No `sys.path` hacks — everything installs and imports properly.

### Testing strategy
- CLI dispatch: each command invoked with args → expected output/exit code.
- Command units: pure logic tested directly (hash a known input, format known JSON).
- Discovery: built-in commands found; with the sample plugin installed, its command appears; without it, it doesn't (use a temp venv or monkeypatch entry points).
- Packaging: `twine check` passes; installing the built wheel exposes the `devkit` command.
- CI runs across Python 3.11/3.12.

### Deployment
- `pip install devkit` (from TestPyPI/PyPI) → `devkit` command available system-wide (in the venv).
- Plugin authors: `pip install devkit-someplugin` → new command auto-appears.
- CI publishes on a version tag (trusted publishing / API token).

### Interview questions this project prepares you for
- "How does a package expose a CLI command?" (`[project.scripts]`.)
- "How do plugins/extensions work in Python?" (entry points + `importlib.metadata`.)
- "How does `import` discover modules?" (Your auto-discovery.)
- "Walk me through publishing to PyPI." (Your build/twine/TestPyPI flow.)
- "How do you version and communicate breaking changes?" (SemVer + changelog.)

### Possible improvements (stretch)
- Shell completion generation.
- Config file support (`~/.devkitrc`).
- Async commands (Module 08).
- A `devkit new-plugin` scaffolder (bridges Module 00 PyForge).
- Rich TUI output; progress bars.
- Trusted publishing via OIDC in CI.

---

## How to treat these
- Beginner/Intermediate: 30–120 min; each drills packaging/import mechanics.
- Advanced/Production: 1–5 days; a *published* library is a resume line and a real contribution.
- **Capstone: ~2 weeks.** DevKit is the standout artifact: an actually-installable, plugin-extensible tool on PyPI proves you can structure, package, and ship real Python — exactly what "can you build and distribute software?" interviews look for.
