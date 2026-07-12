# Examples — Exception Handling

Type each; predict output first. Outputs as comments.

---

## 1. Basic try/except

```python
try:
    x = int("not a number")
except ValueError as e:
    print(f"caught: {e}")        # caught: invalid literal for int() with base 10: 'not a number'

try:
    d = {"a": 1}
    print(d["b"])
except KeyError as e:
    print(f"missing key: {e}")   # missing key: 'b'
```

## 2. Catching specific vs multiple exceptions

```python
def safe_div(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return float("inf")
    except TypeError:
        return None

print(safe_div(10, 2))    # 5.0
print(safe_div(10, 0))    # inf
print(safe_div(10, "x"))  # None

# Multiple in one clause
try:
    risky()
except (ValueError, KeyError, IndexError) as e:
    print(f"handled {type(e).__name__}")
```

## 3. Hierarchy catching (base catches subclasses)

```python
try:
    [1, 2, 3][99]
except LookupError as e:      # LookupError is the base of IndexError & KeyError
    print(f"lookup failed: {type(e).__name__}")   # lookup failed: IndexError
```

## 4. else and finally

```python
def process(path):
    try:
        f = open(path)
    except FileNotFoundError:
        print("no file")
        return
    else:
        print("opened ok")     # only if open succeeded
        data = f.read()
    finally:
        print("cleanup")       # always runs

# Order on success:  opened ok → cleanup
# Order on missing:  no file → cleanup
```

## 5. finally runs even with return

```python
def f():
    try:
        return "from try"
    finally:
        print("finally still runs")   # prints before the return completes

print(f())     # finally still runs \n from try
```

## 6. Raising exceptions

```python
def set_age(age):
    if not isinstance(age, int):
        raise TypeError(f"age must be int, got {type(age).__name__}")
    if age < 0:
        raise ValueError("age cannot be negative")
    return age

try:
    set_age(-5)
except ValueError as e:
    print(e)                  # age cannot be negative
```

## 7. Re-raising (log then propagate)

```python
import logging
logging.basicConfig(level=logging.ERROR)

def outer():
    try:
        1 / 0
    except ZeroDivisionError:
        logging.exception("math failed")   # logs message + traceback
        raise                               # re-raise, preserving traceback

# outer()   # logs the error, then the exception propagates
```

## 8. Exception chaining (raise from)

```python
import json

class ConfigError(Exception):
    pass

def load_config(raw):
    try:
        return json.loads(raw)
    except json.JSONDecodeError as e:
        raise ConfigError("config is not valid JSON") from e

try:
    load_config("{bad json}")
except ConfigError as e:
    print(e)                  # config is not valid JSON
    print(e.__cause__)        # the original JSONDecodeError (chained)
```

## 9. Custom exception hierarchy

```python
class AppError(Exception):
    """Base for all app errors."""

class ValidationError(AppError):
    def __init__(self, field, message):
        super().__init__(f"{field}: {message}")
        self.field = field

class NotFoundError(AppError):
    pass

def validate(user):
    if "name" not in user:
        raise ValidationError("name", "is required")

try:
    validate({})
except AppError as e:          # catches ALL app errors
    print(type(e).__name__, "-", e)   # ValidationError - name: is required
    print("field:", e.field)          # field: name
```

## 10. EAFP vs LBYL

```python
d = {"a": 1}

# LBYL — look before you leap
if "b" in d:
    v = d["b"]
else:
    v = 0
print(v)   # 0

# EAFP — easier to ask forgiveness (Pythonic)
try:
    v = d["b"]
except KeyError:
    v = 0
print(v)   # 0

# EAFP avoids a race for files:
# ❌ LBYL race: file could vanish between check and open
# if os.path.exists(p): open(p)
# ✅ EAFP:
try:
    with open("maybe.txt") as f:
        data = f.read()
except FileNotFoundError:
    data = ""
```

## 11. Assertions (invariants only)

```python
def average(nums):
    assert len(nums) > 0, "nums must not be empty"   # dev-time invariant
    return sum(nums) / len(nums)

# For real input validation, use exceptions instead:
def average_safe(nums):
    if not nums:
        raise ValueError("nums must not be empty")
    return sum(nums) / len(nums)
```

## 12. Class-based context manager

```python
class Timer:
    def __enter__(self):
        import time
        self.start = time.perf_counter()
        return self
    def __exit__(self, exc_type, exc_val, exc_tb):
        import time
        self.elapsed = time.perf_counter() - self.start
        print(f"elapsed: {self.elapsed:.4f}s")
        return False    # don't suppress exceptions

with Timer() as t:
    total = sum(range(1_000_000))
# elapsed: 0.0XXs
```

## 13. Context manager that manages a resource

```python
class ManagedFile:
    def __init__(self, path, mode):
        self.path, self.mode = path, mode
    def __enter__(self):
        self.file = open(self.path, self.mode)
        return self.file
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.file.close()
        print("file closed")
        return False    # exceptions propagate, but file still closed

# with ManagedFile("out.txt", "w") as f:
#     f.write("hello")   # file closed even if write raises
```

## 14. @contextmanager (generator style)

```python
from contextlib import contextmanager

@contextmanager
def tag(name):
    print(f"<{name}>")       # setup
    try:
        yield                 # hand control to the with-block
    finally:
        print(f"</{name}>")   # teardown — always runs

with tag("div"):
    print("content")
# <div> \n content \n </div>
```

## 15. contextlib helpers

```python
from contextlib import suppress, redirect_stdout
import io, os

# suppress a specific error
with suppress(FileNotFoundError):
    os.remove("nonexistent.txt")   # no error raised

# capture stdout
buf = io.StringIO()
with redirect_stdout(buf):
    print("captured!")
print("got:", buf.getvalue().strip())   # got: captured!
```

## 16. ExitStack (dynamic number of resources)

```python
from contextlib import ExitStack

def open_many(paths):
    with ExitStack() as stack:
        files = [stack.enter_context(open(p)) for p in paths]
        # all files open here; all closed on block exit, even if one fails
        return [f.readline() for f in files]
```

## 17. Exception groups (3.11+)

```python
try:
    raise ExceptionGroup("many", [ValueError("v"), TypeError("t")])
except* ValueError as eg:
    print("values:", [str(e) for e in eg.exceptions])   # values: ['v']
except* TypeError as eg:
    print("types:", [str(e) for e in eg.exceptions])    # types: ['t']
```

---

## Predict-then-run challenge

```python
def f():
    try:
        return 1
    finally:
        return 2          # finally's return WINS
print(f())                # 2

try:
    raise ValueError("x")
except Exception as e:
    print(type(e).__name__)   # ValueError

x = 0
try:
    x = 1 / 0
except ZeroDivisionError:
    x = -1
finally:
    x += 100
print(x)                  # 99

# bare except catches too much (anti-pattern):
try:
    raise KeyboardInterrupt
except Exception:         # does NOT catch KeyboardInterrupt (it's BaseException)!
    print("caught")
# → KeyboardInterrupt propagates; "caught" never prints
```
The last two are classic traps: `finally` can override a return, and `except Exception` does **not** catch `KeyboardInterrupt`/`SystemExit` (which is exactly why you want `Exception`, not `BaseException`).
