# Cheat Sheet — Exception Handling

---

## Full syntax
```python
try:
    risky()                         # keep this block SMALL
except ValueError as e:             # specific first
    handle(e)
except (KeyError, IndexError) as e: # multiple types
    handle(e)
except Exception as e:              # broad — only at boundaries; log it
    logging.exception("failed"); raise
else:
    on_success()                    # runs only if no exception
finally:
    cleanup()                       # ALWAYS runs
```

## Hierarchy (catch Exception, NOT BaseException)
```
BaseException
 ├─ SystemExit, KeyboardInterrupt, GeneratorExit   ← don't catch casually
 └─ Exception            ← catch this family
     ├─ ArithmeticError → ZeroDivisionError
     ├─ LookupError → IndexError, KeyError
     ├─ ValueError, TypeError, AttributeError, NameError
     ├─ OSError → FileNotFoundError, PermissionError
     ├─ RuntimeError → RecursionError
     └─ StopIteration, ...
```
Catching a base catches its subclasses (`except LookupError` → Index+Key).

## Raise / re-raise / chain
```python
raise ValueError("msg")             # raise with a message
raise                               # re-raise current (preserves traceback)
raise DomainError("...") from e     # chain (sets __cause__)
raise DomainError("...") from None  # suppress the original context
```

## Custom exceptions
```python
class AppError(Exception): ...       # one base per library
class ValidationError(AppError):
    def __init__(self, field, msg):
        super().__init__(f"{field}: {msg}")
        self.field = field           # carry data as attributes
# users: except AppError:  → catches all your errors
```

## EAFP vs LBYL
```python
# EAFP (Pythonic default) — try, then handle
try: v = d[k]
except KeyError: v = default
# LBYL — check first (use when cheap & clearer)
v = d[k] if k in d else default
```
EAFP avoids TOCTOU races (file could vanish between check and use).

## Assertions (invariants ONLY)
```python
assert invariant, "message"          # disabled by python -O → NOT for validation/security
# validation → raise a real exception:
if bad: raise ValueError("...")
```

## Context managers (guaranteed cleanup)
```python
with open("f") as f:                 # __enter__ / __exit__ around the block
    data = f.read()                  # file closed even if this raises

# class-based
class CM:
    def __enter__(self): return resource
    def __exit__(self, exc_type, exc_val, exc_tb):
        cleanup()
        return False                 # truthy → SUPPRESS exception; falsy → propagate

# generator-based
from contextlib import contextmanager
@contextmanager
def cm():
    setup()
    try: yield resource
    finally: teardown()
```

## contextlib helpers
```python
from contextlib import suppress, redirect_stdout, ExitStack, closing
with suppress(FileNotFoundError): os.remove(p)      # swallow specific error
with ExitStack() as stack:                          # N dynamic resources
    files = [stack.enter_context(open(p)) for p in paths]
```

## Logging exceptions
```python
import logging
try: risky()
except Exception:
    logging.exception("context")     # logs message + full traceback (call inside except)
    raise
```

## Exception groups (3.11+)
```python
try: raise ExceptionGroup("m", [ValueError("v"), TypeError("t")])
except* ValueError as eg: ...        # handles the ValueError subgroup
except* TypeError  as eg: ...
```

## Introspection
```python
import sys, traceback
sys.exc_info()                       # (type, value, traceback) of current exception
e.__traceback__  e.__cause__  e.__context__  e.args
traceback.format_exc()               # traceback as a string
```

## Gotchas
- bare `except:` catches Ctrl-C → use `except Exception` or specific.
- `except Exception: pass` = silent failure → log/re-raise.
- `return` in `finally` swallows exceptions.
- `assert` stripped by `-O` → not for validation.
- `__exit__` returning truthy suppresses exceptions.
- order excepts specific → general.
- `raise X` without `from e` loses the cause.

## 30-second interview answer — "EAFP vs LBYL"
> "EAFP — 'easier to ask forgiveness than permission' — means you just attempt the operation and catch the exception if it fails. LBYL — 'look before you leap' — checks preconditions first. Python idiomatically prefers EAFP because it avoids time-of-check-to-time-of-use race conditions (a file can disappear between `os.path.exists` and `open`), it's often faster when success is the common case, and it reads cleanly when many things can fail. I use LBYL when a check is cheap and failure would be the common, expensive case."
