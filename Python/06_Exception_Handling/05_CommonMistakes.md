# Common Mistakes — Exception Handling

What it looks like, why, and the fix.

---

## 1. Bare `except:` (catches everything, including Ctrl-C)

```python
try:
    risky()
except:                  # ❌ catches BaseException — even KeyboardInterrupt, SystemExit
    pass
```
**Why:** a bare `except` (or `except BaseException`) swallows Ctrl-C and `sys.exit()`, making your program unkillable and hiding bugs.
**Fix:** catch `Exception` at most, and preferably something specific:
```python
except SpecificError as e:
    handle(e)
```

---

## 2. Swallowing exceptions silently

```python
try:
    important()
except Exception:
    pass                 # ❌ error vanishes; you'll never know what broke
```
**Why:** "pass" discards the error and its traceback — the classic source of "it just doesn't work and there's no message."
**Fix:** at minimum log it; re-raise if you can't handle it:
```python
except Exception:
    logging.exception("important() failed")
    raise
```

---

## 3. Catching too broadly / too early

```python
try:
    data = fetch()
    parse(data)
    save(data)
except Exception:        # ❌ which one failed? can't tell; masks bugs in parse/save
    return None
```
**Fix:** catch the specific exception you expect, around the minimal code that can raise it:
```python
try:
    data = fetch()
except NetworkError:
    return None
parse(data); save(data)   # let unexpected bugs here surface
```

---

## 4. Losing the original exception (no chaining)

```python
try:
    json.loads(raw)
except Exception:
    raise ConfigError("bad config")   # ❌ original cause lost
```
**Fix:** chain with `from`:
```python
except json.JSONDecodeError as e:
    raise ConfigError("bad config") from e
```

---

## 5. Resource leak — no `with` / no `finally`

```python
f = open("data.txt")
data = f.read()          # ❌ if this raises, f is never closed
f.close()
```
**Fix:** use `with` (guaranteed cleanup):
```python
with open("data.txt") as f:
    data = f.read()
```

---

## 6. Using assertions for validation

```python
def withdraw(amount):
    assert amount > 0    # ❌ disabled under python -O → validation vanishes
```
**Fix:** raise a real exception for anything correctness/security depends on:
```python
if amount <= 0:
    raise ValueError("amount must be positive")
```

---

## 7. `except` order: general before specific

```python
try:
    ...
except Exception:        # ❌ catches everything first
    ...
except ValueError:       # unreachable — never runs
    ...
```
**Fix:** order specific → general (first match wins):
```python
except ValueError:
    ...
except Exception:
    ...
```

---

## 8. `return`/`break` in `finally` hides exceptions

```python
def f():
    try:
        raise ValueError("x")
    finally:
        return 1         # ❌ swallows the ValueError entirely!
print(f())               # 1 — the exception silently disappeared
```
**Why:** a `return`/`break`/`continue` in `finally` overrides any in-flight exception.
**Fix:** don't return from `finally`; use it only for cleanup.

---

## 9. Catching an exception you can't handle

```python
try:
    config = load()
except Exception:
    config = None        # ❌ now everything downstream fails mysteriously
```
**Fix:** only catch what you can meaningfully recover from. If you can't handle it, let it propagate (or log and re-raise). A loud crash beats silent wrong behavior.

---

## 10. Comparing exception types with `==`

```python
try:
    ...
except Exception as e:
    if type(e) == ValueError:    # ❌ misses subclasses
        ...
```
**Fix:** use `isinstance(e, ValueError)` — or better, a dedicated `except ValueError:` clause.

---

## 11. Raising a class of exception vs an instance (fine, but know it)

```python
raise ValueError            # works — Python instantiates it with no args
raise ValueError("message") # preferred — includes a helpful message
```
Always include a message; a bare `raise ValueError` gives no context.

---

## 12. Catching `Exception` in a `with`'s `__exit__` and returning True by accident

```python
def __exit__(self, *exc):
    cleanup()
    return True          # ❌ suppresses ALL exceptions silently!
```
**Why:** truthy return from `__exit__` swallows the exception.
**Fix:** `return False` (or nothing → `None`, falsy) unless you *intend* to suppress a specific exception.

---

## 13. Using exceptions for normal control flow (overuse)

```python
def find(lst, x):
    try:
        return lst.index(x)
    except ValueError:
        return -1
```
This is fine (EAFP), but don't use raise/except as a *goto* for ordinary branching in hot loops — raising is relatively expensive. For expected, frequent "not found," a plain check can be clearer and faster.

---

## Debugging checklist

1. "It silently does nothing"? → a bare `except: pass` is hiding the error somewhere.
2. Ctrl-C won't stop it? → a bare `except` / `except BaseException` is swallowing it.
3. Cryptic wrapped error with no cause? → missing `raise ... from e`.
4. File/lock not released on error? → use `with`.
5. Validation not firing in production? → you used `assert` (stripped by `-O`).
6. Exception "disappeared"? → a `return` in `finally`, or `__exit__` returned truthy.
7. Wrong handler ran? → check `except` clause order (specific first).

## Root cause

Almost every exception-handling bug is one of: **catching too much** (bare except / swallowing), **catching too little context** (no chaining), or **not guaranteeing cleanup** (no `with`/`finally`). The senior rule — *catch what you can handle, log or chain the rest, and always release resources with `with`* — prevents them all.
