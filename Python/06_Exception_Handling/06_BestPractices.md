# Best Practices — Exception Handling

How to write robust, debuggable error handling. Theme: **catch what you can handle, fail loudly for the rest, always clean up.**

---

## 1. Catch specific exceptions, not `Exception` (and never bare `except:`)

Catch the narrowest exception that represents the failure you can handle. Broad catches hide bugs.
```python
# ❌
try: parse(x)
except Exception: return None
# ✅
try: parse(x)
except (ValueError, KeyError) as e: return handle(e)
```
Reserve a broad `except Exception` for top-level boundaries (a request handler, a job runner) where you log and convert to a clean error response — and even there, log the traceback.

## 2. Keep the `try` block small

Wrap only the line(s) that can raise the exception you're catching. A large `try` catches failures from code you didn't mean to guard, masking real bugs.

## 3. Use `else` for the success path

Code that should run only if `try` succeeded goes in `else`, not appended to `try` — so its own exceptions aren't caught by your handler.
```python
try:
    conn = connect()
except ConnectionError:
    return fallback()
else:
    return conn.query(...)     # not guarded by the except above
```

## 4. Always release resources with `with`

Files, locks, DB connections, sockets → use a context manager. Never rely on remembering to `close()`. Use `ExitStack` for a dynamic number of resources.

## 5. Never swallow silently — log or re-raise

If you catch and can't fully recover, `logging.exception(...)` (captures the traceback) and re-raise, or convert to a domain exception with `raise ... from e`. A caught-and-ignored exception is a future 2 a.m. debugging session.

## 6. Chain exceptions to preserve context

When translating a low-level error to a domain error, use `raise DomainError(...) from e`. Readers (and error trackers) get both the *what* and the *why*. Use `from None` only to deliberately hide noise.

## 7. Define a custom exception hierarchy for your library/app

Give it one base (`class MyLibError(Exception)`), so users can catch everything from your library with one clause. Carry structured data as attributes, not just a message string.

## 8. Fail fast and loud on programmer errors

If a condition indicates a bug (not a recoverable runtime condition), raise immediately with a clear message. Don't paper over it. "Errors should never pass silently" (Zen of Python).

## 9. Use `assert` only for invariants, never for validation

Assertions document "this can't happen" beliefs and are disabled under `-O`. Validate untrusted input, permissions, and business rules with real exceptions.

## 10. Prefer EAFP, but use LBYL when it's clearer/cheaper

Try-and-handle is idiomatic and race-free. But if a cheap check avoids a common, expensive raise (or reads more clearly), LBYL is fine. Judge by frequency and clarity.

## 11. Raise the most specific built-in that fits — or a custom one

`ValueError` for bad values, `TypeError` for wrong types, `KeyError`/`IndexError` for lookups, `FileNotFoundError`/`OSError` for I/O. Matching semantics lets callers catch precisely. Include an actionable message.

## 12. Don't return `None` to signal errors when an exception is clearer

Silent `None` returns force every caller to check and often get ignored. Raise an exception for genuine errors; use `None`/`Optional` only for legitimately-absent values (and document it).

## 13. Handle exceptions at the right level

Low-level functions raise; a higher level that has enough context to *decide what to do* handles. Don't catch-and-guess deep in a helper. Push handling to where recovery is meaningful (retry, fallback, user message).

## 14. Clean up context managers for your own resources

If your class owns a resource, make it a context manager (`__enter__`/`__exit__` or `@contextmanager`) so users get guaranteed cleanup via `with`.

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| `except:` / `except BaseException` | `except SpecificError` |
| `except Exception: pass` | log + re-raise, or handle specifically |
| huge `try` block | wrap minimal risky code |
| `raise NewError("...")` (no from) | `raise NewError(...) from e` |
| manual `open`/`close` | `with open(...)` |
| `assert` for validation | `raise ValueError(...)` |
| general `except` before specific | order specific → general |
| `return` in `finally` | cleanup only in `finally` |
| returning `None` on error | raise a meaningful exception |
| `type(e) == X` | `except X` / `isinstance` |
| swallowing to "keep going" | let it propagate or log+re-raise |

## The senior mindset

Robust error handling is about **honesty and recoverability**. Honest code doesn't hide failures — it surfaces them with context (chaining, logging, tracebacks) so they can be fixed. Recoverable code handles the specific failures it *can* meaningfully respond to (retry the flaky API, fall back to a default), and lets everything else propagate to a level that can decide. And it *never* leaks resources — `with` guarantees cleanup on every path. In production AI systems, where a training run touches gigabytes and calls flaky services for hours, this discipline is the difference between graceful recovery and silent, expensive corruption.
