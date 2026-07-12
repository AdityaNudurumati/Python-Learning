# Common Mistakes — Control Flow

What it looks like, why it happens, the fix.

---

## 1. Infinite `while` loop

```python
i = 0
while i < 5:
    print(i)         # ❌ forgot i += 1 → runs forever
```
**Why:** nothing makes the condition false.
**Fix:** update the loop variable (`i += 1`) or `break` on a condition. For safety, cap with `for _ in range(MAX):`.

---

## 2. Off-by-one errors

```python
for i in range(1, len(arr)):   # skips index 0!
    ...
for i in range(len(arr) + 1):  # IndexError at the last i
    arr[i]
```
**Why:** confusing inclusive vs exclusive bounds. `range(n)` is `0..n-1` (half-open), matching slicing.
**Fix:** default to `range(len(arr))` for all indices; think "half-open." Use chained bounds checks: `if 0 <= i < len(arr)`.

---

## 3. Mutating a list while iterating it

```python
nums = [1, 2, 3, 4]
for x in nums:
    if x % 2 == 0:
        nums.remove(x)     # ❌ shifts indices, skips elements
```
**Why:** the iterator tracks a position by index; removing shifts everything, so the loop skips items.
**Fix:** build a new list (`[x for x in nums if x % 2]`) or iterate a copy (`for x in list(nums):`).

---

## 4. `for i in range(len(x))` instead of `enumerate`

```python
for i in range(len(names)):    # ❌ un-Pythonic, error-prone
    print(i, names[i])
```
**Fix:** `for i, name in enumerate(names):`. Interviewers notice.

---

## 5. Expecting `break` to exit all nested loops

```python
for row in grid:
    for cell in row:
        if cell == target:
            break          # ❌ only exits the inner loop
    # outer loop keeps going
```
**Fix:** refactor into a function and `return`, or use a flag / `for-else`.

---

## 6. Reusing an exhausted iterator

```python
z = zip([1, 2], ["a", "b"])
print(list(z))    # [(1, 'a'), (2, 'b')]
print(list(z))    # []  ← empty! iterator already consumed
```
**Why:** `zip`/`enumerate`/generators are one-shot iterators.
**Fix:** re-create the iterator, or materialize once into a list if you need it twice.

---

## 7. Misusing truthiness where 0 is valid

```python
def scale(x, factor):
    factor = factor or 1     # ❌ if factor is 0, becomes 1
```
**Fix:** `factor = 1 if factor is None else factor`.

---

## 8. `match` capture vs constant confusion

```python
STATUS_OK = 200
match code:
    case STATUS_OK:    # ❌ this is a CAPTURE — matches ANYTHING, binds to STATUS_OK
        ...
```
**Why:** a bare name in a `case` is a capture pattern, not a comparison. This shadows/rebinds `STATUS_OK` and always matches.
**Fix:** use a literal (`case 200:`) or a dotted name (`case http.OK:` / an enum `case Status.OK:`).

---

## 9. Forgetting the default `case _`

```python
match command:
    case "start": ...
    case "stop": ...
    # no case _  → unhandled input silently does nothing
```
**Fix:** always add `case _:` to handle the unexpected (log, raise, or default).

---

## 10. Assignment (`=`) vs comparison (`==`) — caught by Python, unlike C

```python
if x = 5:    # ❌ SyntaxError (Python protects you here)
```
Python doesn't allow assignment in a plain condition (the walrus `:=` is explicit and separate). Good — but beginners from C still try it.

---

## 11. Modifying loop variable expecting it to change iteration

```python
for i in range(5):
    i = 10        # ❌ does NOT skip ahead; next iteration reassigns i from range
    print(i)      # prints 10 five times
```
**Why:** `for` rebinds `i` from the iterator each pass; your assignment is overwritten.
**Fix:** use a `while` loop if you need to control the counter manually.

---

## 12. Deeply nested conditionals (the "arrow" anti-pattern)

```python
if a:
    if b:
        if c:
            do()        # ❌ hard to read, easy to get wrong
```
**Fix:** guard clauses (`if not a: return`), combine conditions (`if a and b and c:`), or extract functions.

---

## 13. Comparing with chained `or` incorrectly

```python
if x == 1 or 2 or 3:      # ❌ always True! (2 and 3 are truthy)
    ...
```
**Why:** this parses as `(x == 1) or 2 or 3`; `2` is truthy so the whole thing is truthy.
**Fix:** `if x in (1, 2, 3):` or `if x == 1 or x == 2 or x == 3:`.

---

## 14. `continue` skipping the increment in a `while`

```python
i = 0
while i < 5:
    if skip(i):
        continue      # ❌ i never increments → infinite loop
    i += 1
```
**Fix:** increment before `continue`, or use a `for` loop where advancement is automatic.

---

## Debugging checklist

1. Infinite loop? Print the loop variable each pass — is it moving toward the exit?
2. Wrong count/skipped items? Are you mutating while iterating? Reusing an exhausted iterator?
3. Off-by-one? Write out the first and last index by hand.
4. `match` not matching expected? Is a bare-name `case` capturing everything?
5. Nested-loop break not working? You need `return`, not `break`.
6. `x in (1,2,3)` — did you accidentally write `x == 1 or 2 or 3`?

## Root cause

Most loop bugs come from **boundary and termination reasoning** (off-by-one, infinite loops) and from **iterator semantics** (mutation-during-iteration, one-shot iterators). Anchor on the Internals model — `for` = `iter()`/`next()` until `StopIteration` — and these become predictable rather than mysterious.
