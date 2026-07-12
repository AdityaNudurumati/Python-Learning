# Theory — Exception Handling

Exceptions are how Python signals "something went wrong here, and this code can't sensibly continue." Handling them well means catching *what you can meaningfully respond to*, cleaning up *always*, and letting the rest propagate with clear context.

---

## 1. What is an exception?

**Definition.** An **exception** is an object representing an error or exceptional event. When raised, it interrupts normal flow and propagates *up the call stack* until something catches it — or the program terminates with a traceback.

```python
result = 10 / 0        # raises ZeroDivisionError
# Traceback (most recent call last):
#   File "...", line 1, in <module>
# ZeroDivisionError: division by zero
```

### Why exceptions exist / problem they solve
The alternative — every function returning error codes that every caller must check — is noisy and easily ignored (a forgotten check → silent corruption). Exceptions **separate the happy path from error handling**: normal logic stays clean, and errors propagate automatically until handled at the right level. They can't be silently ignored; an unhandled exception crashes loudly.

### Real-world analogy
A fire alarm. Normal work continues quietly; when something's wrong, the alarm (exception) propagates through the building (call stack) until someone responsible (an `except`) responds — or everyone evacuates (the program exits). You don't check "is there a fire?" after every action; the alarm interrupts you.

---

## 2. The exception hierarchy

All exceptions are **objects** (Module 05) in a class hierarchy rooted at `BaseException`:

```
   BaseException
    ├── SystemExit              (sys.exit — don't catch casually)
    ├── KeyboardInterrupt       (Ctrl-C — don't catch casually)
    ├── GeneratorExit
    └── Exception               ◀── catch THIS family, not BaseException
         ├── ArithmeticError
         │    └── ZeroDivisionError
         ├── LookupError
         │    ├── IndexError
         │    └── KeyError
         ├── ValueError
         ├── TypeError
         ├── OSError            (FileNotFoundError, PermissionError, ...)
         ├── RuntimeError
         │    └── RecursionError
         ├── StopIteration
         ├── AttributeError
         ├── NameError
         └── ... (and your custom exceptions)
```

**Key rule:** catch `Exception` (or something more specific), **not** `BaseException` — because `BaseException` includes `KeyboardInterrupt` and `SystemExit`, which you almost never want to swallow (catching them makes Ctrl-C stop working).

Because it's a hierarchy, catching a base catches its descendants:
```python
try:
    ...
except LookupError:      # catches BOTH IndexError and KeyError
    ...
```

---

## 3. `try` / `except` / `else` / `finally`

The full construct:
```python
try:
    risky()                 # code that might raise
except ValueError as e:     # handle a SPECIFIC exception
    handle_value(e)
except (KeyError, IndexError) as e:   # handle several
    handle_lookup(e)
else:
    on_success()            # runs ONLY if no exception was raised
finally:
    cleanup()               # ALWAYS runs (success, exception, or return)
```

### What each clause is for
- **`try`** — wrap the minimum code that might fail. Keep it tight.
- **`except`** — catch specific types you can meaningfully handle. Multiple clauses tried top to bottom; first match wins (so order specific → general).
- **`else`** — runs only if `try` succeeded. Put the "and then, on success" code here, *outside* the `try`, so its own exceptions aren't accidentally caught.
- **`finally`** — runs no matter what — normal exit, caught exception, uncaught exception, even a `return`/`break`. Use for cleanup (close files, release locks). (`with` is usually better — §8.)

### Execution flow
```
        ┌── try block ──┐
        │   exception?  │
   no ──┤               ├── yes ──▶ matching except? ──yes──▶ run except
        │               │                    │
        ▼               │                    no ──▶ propagate up
   run else             │
        │               │
        └──────┬────────┘
               ▼
          run finally  (ALWAYS)
```

```python
def read_int(path):
    try:
        f = open(path)
    except FileNotFoundError:
        return None
    else:                          # only if open succeeded
        try:
            return int(f.read())
        finally:
            f.close()              # always close
```

---

## 4. Raising and re-raising

```python
raise ValueError("age must be non-negative")     # raise an exception
raise                                              # re-raise the current one (inside except)
```

### Re-raising (log then propagate)
```python
try:
    process()
except Exception:
    logging.exception("process failed")   # logs with traceback
    raise                                  # re-raise unchanged — let a higher level decide
```
A bare `raise` inside `except` re-raises the *current* exception preserving its original traceback — the right way to "log and let it bubble."

### Exception chaining — `raise ... from ...`
When you catch one error and raise a different, more meaningful one, **chain** them so the original cause isn't lost:
```python
try:
    config = json.loads(raw)
except json.JSONDecodeError as e:
    raise ConfigError("invalid config file") from e   # preserves the cause
```
The traceback then shows: *"The above exception was the direct cause of the following exception,"* keeping both the low-level and high-level context. Use `from None` to deliberately *suppress* the original when it's noise.

---

## 5. Custom exceptions

Define your own for a library/app so callers can catch *your* errors specifically.
```python
class AppError(Exception):
    """Base for all errors this app raises."""

class ValidationError(AppError):
    def __init__(self, field, message):
        super().__init__(f"{field}: {message}")
        self.field = field

class NotFoundError(AppError):
    pass
```

### Why / best practice
- Give your library **one base exception** (`AppError`) so users can `except AppError:` to catch everything from your library.
- Subclass built-ins when it fits semantically (`class ConfigError(ValueError)`), but usually inherit from a project base that inherits from `Exception`.
- Carry useful data as attributes (`e.field`), not just a string.

```
   AppError                       ← users catch this to get everything
    ├── ValidationError
    ├── NotFoundError
    └── ExternalServiceError
```

---

## 6. EAFP vs LBYL

Two philosophies for handling things that might fail:

- **LBYL** — *Look Before You Leap*: check preconditions first.
  ```python
  if key in d:              # check
      value = d[key]        # then act
  ```
- **EAFP** — *Easier to Ask Forgiveness than Permission*: just try, handle the failure.
  ```python
  try:
      value = d[key]        # act
  except KeyError:          # handle failure
      value = default
  ```

**Python idiomatically prefers EAFP** because:
- It avoids a **race condition** between check and use (the "TOCTOU" bug — the file could vanish between `os.path.exists` and `open`).
- It's often faster in the common case (no redundant check when the key usually exists).
- It's cleaner when many things could fail.

Use LBYL when a check is cheap and the failure is expensive or the "exception" isn't really exceptional. Both are valid; know when each fits.

---

## 7. Assertions (and why they're not error handling)

```python
assert n >= 0, "n must be non-negative"    # raises AssertionError if false
```
- `assert` documents an *invariant you believe is always true* — a debugging/sanity aid.
- **Assertions can be disabled** (`python -O` strips them). So **never** use `assert` for validating user input, checking permissions, or any logic your program's correctness/security depends on — those must raise real exceptions.
- Right use: catching programmer errors during development ("this should never happen").

```python
# ❌ security/logic depends on it — will vanish under -O
assert user.is_admin, "not authorized"
# ✅
if not user.is_admin:
    raise PermissionError("not authorized")
```

---

## 8. Context managers and `with`

**Definition.** A **context manager** guarantees setup and teardown around a block via the `with` statement — cleanup runs **even if an exception occurs**. It's the reliable way to manage resources (files, locks, connections, DB transactions).

```python
with open("data.txt") as f:      # __enter__ runs, binds f
    data = f.read()
# __exit__ runs here — file closed even if read() raised
```

### Why / problem it solves
Manual cleanup is easy to get wrong:
```python
f = open("x")
data = f.read()      # if this raises, f is never closed → resource leak
f.close()
```
`with` guarantees `f.close()` runs no matter what — no leaks, no forgotten `finally`.

### The protocol (class-based)
A context manager implements `__enter__` and `__exit__`:
```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.perf_counter()
        return self                       # value bound to `as`
    def __exit__(self, exc_type, exc_val, exc_tb):
        import time
        self.elapsed = time.perf_counter() - self.start
        print(f"took {self.elapsed:.4f}s")
        return False                      # False → don't suppress exceptions

with Timer():
    sum(range(10_000_000))
```
- `__enter__` runs on entry; its return value is bound to the `as` target.
- `__exit__(exc_type, exc_val, exc_tb)` runs on exit. It receives exception info (all `None` if no error). Return **truthy to suppress** the exception, **falsy (usually)** to let it propagate. Do cleanup here.

### `@contextlib.contextmanager` (the easy way, using a generator)
```python
from contextlib import contextmanager

@contextmanager
def managed_resource(name):
    resource = acquire(name)              # setup (before yield)
    try:
        yield resource                    # hand it to the with-block
    finally:
        release(resource)                 # teardown (always runs)

with managed_resource("db") as r:
    use(r)
```
Everything before `yield` is `__enter__`; the `finally` after `yield` is `__exit__`. This is the concise, common way to write context managers (Module 03's generators in action).

### Useful stdlib context managers / `contextlib`
`open()`, `threading.Lock`, `contextlib.suppress(Exception)` (swallow a specific error), `contextlib.redirect_stdout`, `contextlib.ExitStack` (manage a dynamic number of context managers), `decimal.localcontext`, DB connections/transactions.

```python
from contextlib import suppress
with suppress(FileNotFoundError):
    os.remove("maybe.txt")     # no error if it's missing
```

---

## 9. Exception groups and `except*` (PEP 654, Python 3.11+)

When multiple errors happen at once (e.g. several concurrent tasks fail), a single exception can't represent them. **`ExceptionGroup`** bundles several, and **`except*`** handles them by type:
```python
try:
    raise ExceptionGroup("multiple failures",
                         [ValueError("bad"), TypeError("wrong")])
except* ValueError as eg:
    print("got value errors:", eg.exceptions)
except* TypeError as eg:
    print("got type errors:", eg.exceptions)
```
This matters for **concurrent code** (asyncio `TaskGroup`, Module 08) where many tasks may fail simultaneously. Know it exists; you'll use it with structured concurrency.

---

## 10. Logging exceptions

Never silently swallow. If you catch and can't fully handle, **log with the traceback**:
```python
import logging
try:
    risky()
except Exception:
    logging.exception("risky() failed")   # logs message + full traceback at ERROR level
    raise                                  # (optionally) re-raise
```
`logging.exception` (called inside an `except`) automatically includes the traceback. This is how you debug failures in a job that ran hours ago. (Module 00 introduced logging; here it meets exceptions.)

---

## Summary

- An **exception** is an object that propagates up the call stack until caught or the program exits — separating happy path from error handling.
- Catch **`Exception`** or something specific, **never `BaseException`** (spares `KeyboardInterrupt`/`SystemExit`). The hierarchy means a base catches its descendants.
- `try/except/else/finally`: tight `try`, specific `except` (specific→general), `else` for success-only, `finally` always runs (cleanup).
- **Raise** with `raise`; **re-raise** with bare `raise`; **chain** with `raise ... from ...` to preserve cause.
- Define a **custom exception hierarchy** with one library base; carry data as attributes.
- Prefer **EAFP** (try/except) over **LBYL** (check-first) in Python — avoids races, often faster.
- **Assertions** document invariants and can be disabled — never use them for validation/security.
- **Context managers** (`with`, `__enter__`/`__exit__`, `@contextmanager`) guarantee cleanup even on error — the right way to manage resources.
- **`ExceptionGroup`/`except*`** handle multiple concurrent errors (3.11+).
- **Log exceptions** with `logging.exception`; never swallow silently.

## Revision notes

1. Catch specific exceptions; never bare `except:` / `except BaseException`.
2. `finally` always runs; `else` runs only on success.
3. Bare `raise` re-raises preserving the traceback; `raise X from e` chains.
4. One base exception per library; carry data as attributes.
5. EAFP (ask forgiveness) is the Pythonic default; avoids TOCTOU races.
6. `assert` is for invariants, can be stripped by `-O` — not for validation/security.
7. `with` + `__enter__/__exit__` (or `@contextmanager`) = guaranteed cleanup.
8. `logging.exception` inside `except` logs the traceback.
