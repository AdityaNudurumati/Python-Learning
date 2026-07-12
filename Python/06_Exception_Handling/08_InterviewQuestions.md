# Interview Questions — Exception Handling

🟢 easy · 🟡 medium · 🔴 hard.

---

## Conceptual

**🟢 Q1. What's the difference between `try/except/else/finally` clauses?**
> `try` wraps risky code. `except` handles specific exceptions. `else` runs only if no exception occurred. `finally` runs always (success, exception, or early return) — for cleanup.

**🟢 Q2. Why shouldn't you use a bare `except:`?**
> It catches `BaseException`, including `KeyboardInterrupt` (Ctrl-C) and `SystemExit`, making the program hard to kill and hiding bugs. Catch `Exception` at most, ideally a specific type.

**🟡 Q3. Difference between `Exception` and `BaseException`?**
> `BaseException` is the root; it includes `SystemExit`, `KeyboardInterrupt`, `GeneratorExit` — control-flow exceptions you usually don't want to catch. `Exception` is the base for ordinary errors and is what you should catch.

**🟡 Q4. What is exception chaining?**
> Linking a new exception to the one that caused it. `raise NewError(...) from e` sets `__cause__` ("direct cause"); an exception raised during handling sets `__context__` implicitly. Chaining preserves the full story in the traceback. `from None` suppresses the context.

**🟡 Q5. When does `finally` run, and can it change the outcome?**
> Always — on normal completion, on a caught or uncaught exception, and even when the `try` has a `return`/`break`/`continue`. A `return` or `raise` *inside* `finally` overrides whatever was in flight (which is why you shouldn't return from `finally`).

**🟡 Q6. Explain EAFP vs LBYL and Python's preference.**
> EAFP (easier to ask forgiveness) attempts the operation and catches failure; LBYL (look before you leap) checks first. Python prefers EAFP: it avoids check-then-use race conditions (TOCTOU), is faster when success is common, and reads cleanly. LBYL suits cheap checks where failure is the common, costly case.

**🟢 Q7. What is a context manager?**
> An object implementing `__enter__`/`__exit__`, used with `with`, that guarantees setup and teardown around a block — cleanup runs even if an exception occurs. `open()`, locks, and DB connections are context managers.

**🟡 Q8. Two ways to write a context manager?**
> (1) A class with `__enter__` and `__exit__`. (2) A generator decorated with `@contextlib.contextmanager` where code before `yield` is setup and a `finally` after `yield` is teardown.

**🟡 Q9. What does `__exit__` return value control?**
> Whether to suppress the exception. Truthy → the exception is swallowed; falsy/None → it propagates. `__exit__(exc_type, exc_val, exc_tb)` receives the exception info (all None if the block succeeded).

**🟡 Q10. When should you use `assert`?**
> For internal invariants/sanity checks during development — "this should never happen." Never for validating user input, permissions, or anything correctness/security depends on, because assertions are stripped when Python runs with `-O`.

**🟡 Q11. How do you log an exception with its traceback?**
> Inside an `except` block, call `logging.exception("message")` — it automatically includes the current exception's traceback at ERROR level. Then optionally `raise` to re-raise.

**🔴 Q12. What are exception groups and `except*`?**
> `ExceptionGroup` (3.11+) bundles multiple exceptions that occur together — e.g. several concurrent tasks failing. `except*` handles a group by matching a type and receiving the sub-group of matching exceptions. Used with structured concurrency (asyncio `TaskGroup`).

**🟡 Q13. Why prefer `with open(...)` over `open()` + `close()`?**
> `with` guarantees the file is closed even if an exception occurs in the block. Manual `close()` is skipped if code between `open` and `close` raises, leaking the file handle.

**🟡 Q14. How do custom exceptions help library design?**
> A single base exception (`class LibError(Exception)`) lets users catch everything from your library with one clause, while subclasses allow precise handling. Attributes carry structured error data. It decouples callers from internal error types.

**🔴 Q15. What's the performance cost of exceptions?**
> In CPython 3.11+, a `try` block that doesn't raise is essentially free (zero-cost exception tables). Actually *raising* is relatively expensive (build the object, unwind frames, search handlers). So EAFP is cheap when exceptions are rare; a hot loop where failure is common may be faster with LBYL.

---

## Coding / write-it

**🟡 Q16. Write a function that safely parses an int, returning a default.**
```python
def safe_int(s, default=0):
    try:
        return int(s)
    except (ValueError, TypeError):
        return default
```

**🟡 Q17. Write a retry decorator that catches exceptions.**
```python
import functools, time
def retry(times=3, exceptions=(Exception,), delay=0.1):
    def deco(fn):
        @functools.wraps(fn)
        def wrap(*a, **k):
            for attempt in range(times):
                try:
                    return fn(*a, **k)
                except exceptions:
                    if attempt == times - 1:
                        raise
                    time.sleep(delay)
        return wrap
    return deco
```

**🟡 Q18. Write a context manager (both ways) that times a block.**
```python
# generator style
from contextlib import contextmanager
import time
@contextmanager
def timer(label):
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"{label}: {time.perf_counter()-start:.4f}s")
```

**🟡 Q19. Write a context manager that opens a DB transaction and rolls back on error.**
```python
@contextmanager
def transaction(conn):
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
```

**🔴 Q20. Design a custom exception hierarchy for a payment system.**
```python
class PaymentError(Exception): ...
class CardDeclinedError(PaymentError):
    def __init__(self, code): super().__init__(f"declined: {code}"); self.code = code
class InsufficientFundsError(PaymentError): ...
class GatewayTimeoutError(PaymentError): ...
# callers: except PaymentError:  (all)  or  except CardDeclinedError:  (specific)
```

---

## Rapid-fire

| Q | A |
|---|---|
| `finally` runs when? | always |
| `else` runs when? | no exception occurred |
| catch, don't swallow → | log + re-raise |
| chain exceptions | `raise X from e` |
| re-raise current | bare `raise` |
| root of hierarchy | `BaseException` |
| catch this, not root | `Exception` |
| guarantees cleanup | `with` / context manager |
| `__exit__` truthy return | suppresses exception |
| assert disabled by | `python -O` |
| Pythonic error style | EAFP |
| log with traceback | `logging.exception()` |
| multiple concurrent errors | `ExceptionGroup` / `except*` |

---

## Practice protocol
Drill Q4 (chaining), Q6 (EAFP/LBYL), Q7–Q9 (context managers), and be able to *write* a retry decorator (Q17) and a transaction context manager (Q19) from scratch — these show up constantly in backend/AI-infra interviews.
