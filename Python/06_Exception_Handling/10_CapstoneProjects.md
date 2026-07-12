# Projects & Capstones — Exception Handling

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Each forces robust failure handling and resource management.

---

## 10 Beginner projects

1. **Safe calculator** — handles divide-by-zero, bad operators, non-numeric input.
2. **Robust file reader** — graceful handling of missing/permission-denied files.
3. **Input validation loop** — re-prompt until valid.
4. **JSON config reader** — distinguish missing vs malformed.
5. **Number guessing game** — handle non-integer guesses.
6. **CSV row parser** — skip and report bad rows.
7. **Unit converter** — validate ranges/types with custom exceptions.
8. **Temperature guard** — raise on below absolute zero.
9. **Simple retry** — retry a flaky function N times.
10. **Timer context manager** — time a code block.

## 10 Intermediate projects

1. **Retry decorator library** — with backoff and exception filtering.
2. **Transaction context manager** — commit/rollback wrapper.
3. **Custom exception framework** — base + subclasses + handler registry.
4. **Validation engine** — collect all errors, structured report.
5. **Resource pool** — ExitStack-based multi-resource manager.
6. **Circuit breaker** — fast-fail after repeated failures.
7. **Safe API client (mock)** — retry/chain/timeout/log.
8. **Batch processor** — per-item failure isolation + report.
9. **Layered config loader** — file/env/default with fallback + errors.
10. **Logging + exception integration** — structured error logging.

## 5 Advanced projects

1. **Saga/rollback engine** — apply reversible steps; undo all on failure.
2. **Resilient task runner** — retries, circuit breaker, dead-letter for permanent failures.
3. **Context-manager toolkit** — timing, transactions, temp resources, suppression, redirection.
4. **Structured error reporter** — capture tracebacks, group, and format (Sentry-lite).
5. **Concurrent error aggregator (3.11+)** — run tasks, collect into ExceptionGroup, handle with `except*`.

## 3 Production-level projects

1. **`resilient` — a resilience library** (packaged, typed, tested): `@retry`, `@circuit_breaker`, `@timeout`, `@fallback` decorators + context managers; ≥90% coverage.
2. **`errkit` — an error-handling toolkit**: custom-exception base classes, chaining helpers, traceback capture/formatting, structured logging integration.
3. **`safepipe` — a fault-tolerant pipeline service** (FastAPI): stages that isolate failures, retry transient errors, and report per-item status; containerized.

---

## 🏆 ENTERPRISE CAPSTONE — "ResilientETL: A Fault-Tolerant Data Pipeline"

Build a data pipeline (Extract → Transform → Load) that processes many records and **never dies on a single bad record** — it isolates failures, retries transient errors, rolls back cleanly, logs actionable tracebacks, and produces a full success/failure report. This is exactly the reliability engineering that real ML/data pipelines demand, and it exercises every Module-06 concept.

### Requirements

**Functional**
- **Extract** from a source (files/CSV/JSON/API-mock), streaming records.
- **Transform** each record through a chain of steps; a failure in one record doesn't stop the batch.
- **Load** to a sink (DB-mock/file) inside a **transaction** — commit on success, roll back on failure.
- **Retry** transient errors (network/timeouts) with exponential backoff; give up on permanent errors.
- **Circuit breaker**: if the sink fails repeatedly, stop hammering it and fast-fail with a clear error.
- **Dead-letter queue**: records that permanently fail are set aside with their error + traceback, not lost.
- **Resource safety**: all files/connections managed with context managers (`with`/`ExitStack`) — no leaks even on crash.
- **Custom exception hierarchy**: `PipelineError` base with `ExtractError`, `TransformError`, `LoadError`, `TransientError`, `PermanentError`; all chained (`from e`).
- **Structured report**: counts of succeeded/failed/retried, plus a per-record error log.

**Non-functional**
- Standard library only (`logging`, `contextlib`, `json`, `csv`, `sqlite3`).
- Fully type-hinted; `mypy --strict`, `ruff`, `black` clean.
- ≥85% test coverage (inject failures to test the error paths — the hard part).

### Architecture diagram

```
   source ──▶ ┌──────────┐   ┌──────────────────────────┐   ┌──────────┐──▶ sink (txn)
              │ EXTRACT  │──▶│        TRANSFORM          │──▶│  LOAD    │
              │ (stream, │   │  step1 → step2 → step3    │   │(retry +  │
              │  with)   │   │  per-record isolation     │   │ breaker +│
              └────┬─────┘   └────────────┬─────────────┘   │  txn)    │
                   │                       │                 └────┬─────┘
                   ▼                       ▼                      ▼
              ExtractError          TransformError          LoadError
                   │                       │                      │
                   └───────────────────────┴──────────────────────┘
                                    │ chain (from e), log traceback
                                    ▼
                   ┌───────────────────────────────────────┐
                   │  DEAD-LETTER QUEUE + REPORT            │
                   │  {record, error, traceback}  + counts │
                   └───────────────────────────────────────┘
```

### Folder structure

```
resilient_etl/
├── pyproject.toml
├── README.md · LICENSE · .gitignore · .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/resilient_etl/
│   ├── __init__.py
│   ├── exceptions.py     # PipelineError hierarchy
│   ├── extract.py        # source readers (context-managed, streaming)
│   ├── transform.py      # step chain, per-record isolation
│   ├── load.py           # sink writer, transaction context manager
│   ├── resilience.py     # retry, backoff, circuit breaker
│   ├── deadletter.py     # failed-record store + traceback capture
│   ├── report.py         # success/failure/retry report
│   └── pipeline.py       # orchestrates E→T→L
├── tests/
│   ├── test_resilience.py   # retry/breaker under injected failures
│   ├── test_transform.py    # per-record isolation
│   ├── test_load.py         # transaction rollback
│   └── test_pipeline.py     # end-to-end with faults
└── examples/
    └── run_demo.py
```

### Implementation plan / milestones

- **M1 (day 1):** `exceptions.py` — the hierarchy with chaining helpers.
- **M2 (day 2):** `resilience.py` — retry w/ backoff + circuit breaker (decorators + context managers). Test with injected transient/permanent failures.
- **M3 (day 3):** `extract.py` — streaming, context-managed readers (CSV/JSON); `ExtractError` on bad source.
- **M4 (day 4):** `transform.py` — step chain; wrap each record so one failure → dead-letter, not batch death.
- **M5 (day 5):** `load.py` — transaction context manager (commit/rollback) over sqlite3; retry + breaker on the sink.
- **M6 (day 6):** `deadletter.py` + `report.py` — capture record+traceback; aggregate counts.
- **M7 (day 7):** `pipeline.py` — wire E→T→L with `ExitStack` for resource safety.
- **M8 (day 8–9):** tests ≥85% (focus on failure paths), mypy strict, docs, `run_demo.py` with deliberately broken records.

### Best practices to enforce
- **Every resource** via `with`/`ExitStack` — prove no leaks under injected crashes.
- **Chain every wrapped exception** (`raise LoadError(...) from e`) — preserve root cause.
- **Log with `logging.exception`** at the boundary; capture tracebacks for the dead-letter queue.
- **Isolate per-record failures** — batch continues; failures don't propagate up and kill everything.
- **Transactions** roll back on any load failure — no partial writes.
- Distinguish **transient** (retry) from **permanent** (dead-letter) failures.

### Testing strategy
- Inject failures: a transform step that raises on certain records; a sink that fails N times then succeeds (test retry); a sink that always fails (test breaker + dead-letter).
- Assert transaction rollback leaves the sink unchanged after a load failure.
- Assert resource cleanup: patch `close`/`__exit__` and verify it's called on every path.
- End-to-end: a batch with a mix of good/transient/permanent records → correct report + dead-letter contents.
- Property-based (Module 11): random fault injection never loses a record (succeeded + failed == total).

### Deployment
- Package + install; `resilient-etl run --source data.csv --sink out.db` runs a pipeline.
- Optional: schedule via a runner (bridges Module 23 Airflow/Celery); expose status via FastAPI.

### Interview questions this project prepares you for
- "How do you make a pipeline fault-tolerant?" (Isolation + retry + breaker + dead-letter.)
- "How do you guarantee no resource leaks?" (`with`/`ExitStack`.)
- "How do you preserve error context?" (Chaining + traceback capture.)
- "Transient vs permanent failures — how do you handle each?" (Retry vs dead-letter.)
- "How do you ensure atomic writes?" (Transaction context manager with rollback.)

### Possible improvements (stretch)
- Async pipeline with `TaskGroup` + `ExceptionGroup`/`except*` (Module 08).
- Idempotency keys for safe retries.
- Metrics/observability (bridges Module 23).
- Backpressure and rate limiting.
- Pluggable sources/sinks via a Protocol (Module 08).
- Persistent dead-letter store with replay.

---

## How to treat these
- Beginner/Intermediate: 30–120 min; each drills a failure mode.
- Advanced/Production: 1–5 days; the resilience library and saga engine are strong interview talking points.
- **Capstone: ~1.5–2 weeks.** ResilientETL demonstrates *production reliability engineering* — the exact skill that makes AI/data pipelines trustworthy, and a standout portfolio piece for infra/ML-engineer roles.
