# Coding Exercises — Exception Handling

**goal → task → success check.**

---

## Beginner

### B1 — Safe division
`safe_div(a, b)` returning `None` (or inf) on divide-by-zero; catch only `ZeroDivisionError`.
✅ No crash; other errors still propagate.

### B2 — Safe int parse
`safe_int(s, default)` catching `ValueError`/`TypeError`.
✅ Returns default on bad input.

### B3 — Robust list access
`get(lst, i, default)` catching `IndexError`.
✅ Works for out-of-range indices.

### B4 — Input validator
Loop asking for a positive integer; re-prompt on `ValueError` until valid.
✅ Never crashes on bad input.

### B5 — File reader with fallback
Read a file's text; return `""` if it doesn't exist (`FileNotFoundError`).
✅ No crash on missing file.

### B6 — else/finally demo
Write a function using all four clauses; print which paths run for success vs failure.
✅ Correct ordering demonstrated.

### B7 — Raise with validation
`set_age(age)` raising `TypeError`/`ValueError` with clear messages.
✅ Correct exception per bad case.

### B8 — Custom exception
Define `InsufficientFundsError(Exception)`; raise it from a `withdraw`.
✅ Caught by name at call site.

### B9 — with open()
Rewrite a manual open/read/close into a `with` block.
✅ File closed on all paths.

### B10 — suppress
Use `contextlib.suppress` to delete a possibly-missing file without error.
✅ No exception when absent.

---

## Intermediate

### I1 — Retry decorator
`@retry(times, exceptions, delay)` that retries and re-raises after exhaustion.
✅ Succeeds if any attempt works; raises otherwise.

### I2 — Chained exceptions
Wrap a low-level parse error in a `ConfigError` using `raise ... from e`; inspect `__cause__`.
✅ Cause preserved.

### I3 — Custom hierarchy
Design `AppError` base + 3 subclasses; a handler that catches the base and dispatches on type.
✅ One `except AppError` catches all.

### I4 — Timer context manager (both styles)
Implement a timing context manager as a class and via `@contextmanager`.
✅ Both print elapsed correctly.

### I5 — Transaction context manager
`transaction(conn)` that commits on success, rolls back + re-raises on error (use a fake conn).
✅ Rollback on exception.

### I6 — EAFP vs LBYL benchmark
Implement dict access both ways; benchmark when the key usually exists vs usually missing.
✅ You can explain which wins when.

### I7 — Resource pool with ExitStack
Open N files with `ExitStack`; ensure all close even if one open fails.
✅ No leaks on partial failure.

### I8 — Validation library
`validate(data, schema)` collecting ALL errors (not just the first) into a custom `ValidationError` with a list.
✅ Reports every problem at once.

### I9 — Logging handler
A function that logs exceptions with `logging.exception` and re-raises; verify traceback appears.
✅ Traceback logged.

### I10 — Safe JSON loader
Load JSON from a file; distinguish "file missing" vs "invalid JSON" with different custom errors.
✅ Correct error per cause; chained.

---

## Advanced

### A1 — Circuit breaker
Implement a circuit-breaker context manager/decorator: after N failures, "open" and fast-fail for a cooldown.
✅ Opens/closes correctly under failure/recovery.

### A2 — Nested context managers / rollback stack
Build a system that applies a series of reversible operations; on any failure, undo all applied ones (Saga pattern).
✅ Full rollback on partial failure.

### A3 — Custom `@contextmanager` with exception handling
A context manager that catches a specific exception inside the block, logs it, and optionally suppresses.
✅ Suppresses only the intended type.

### A4 — Retry with exponential backoff + jitter
Extend the retry decorator with backoff, jitter, and a max total time budget.
✅ Respects budget; backs off.

### A5 — Exception group handler (3.11+)
Run several tasks that may fail; collect failures into an `ExceptionGroup`; handle with `except*`.
✅ Groups handled by type.

---

## Real-world

### R1 — Resilient API client
Wrap HTTP-like calls (use a fake): retry on transient errors, chain to a `ServiceError`, timeout, log. Never leak connections.
✅ Recovers from transient, fails clean on permanent.

### R2 — Batch file processor
Process a directory of files; collect per-file successes/failures; one bad file doesn't stop the batch; produce a report.
✅ Partial success + error report.

### R3 — Config loader with layered fallback
Load config from file → env → defaults; distinguish absent (fallback) from malformed (error); custom exceptions + chaining.
✅ Correct precedence + clear errors.

---

## LeetCode-adjacent / practical

1. **Validate a bracket string** — raise a custom `SyntaxError` with the position of the first mismatch.
2. **Safe calculator** — evaluate `a op b`, handling divide-by-zero and unknown operators with distinct errors.
3. **Retry-until-success** — poll a flaky function with a cap; raise after exhaustion.
4. **Resource guard** — a context manager that acquires/releases a (fake) lock, guaranteeing release on error.
5. **Parse-or-default** — parse many fields; collect all failures; return partial result + error list.

---

## Self-grading

- **Specificity:** are you catching the narrowest exception that fits? Any bare `except`?
- **Cleanup:** does every resource use `with`/`finally`? Test the exception path, not just success.
- **Chaining:** do wrapped errors preserve `__cause__`?
- **No swallowing:** is every caught-but-unhandled error logged or re-raised?
- **Context managers:** test that `__exit__` runs when the block raises.

**Mastery bar for Module 06:** write a retry decorator, a transaction context manager (both class and `@contextmanager` forms), and a custom exception hierarchy — all from scratch — and refactor a leaky open/close into `with`.
