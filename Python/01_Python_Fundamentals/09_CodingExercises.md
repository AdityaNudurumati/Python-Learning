# Coding Exercises — Python Fundamentals

Do them in order. Each: **goal → task → success check**. Predict outputs before running. No external libraries needed.

---

## Beginner

### B1 — Temperature converter
Read a Celsius value, print Fahrenheit (`F = C*9/5 + 32`). Remember `input()` returns a string.
✅ `input("C: ")` of `100` prints `212.0`.

### B2 — Swap without temp
Given `a, b`, swap them using tuple unpacking. Print before and after.
✅ You use `a, b = b, a` and explain why the RHS is a tuple.

### B3 — Type zoo
Create one value of each type: int, float, complex, bool, str, bytes, None, list, tuple, dict, set. Print each with its `type()`.
✅ 11 lines, each showing value + type.

### B4 — Truthiness table
Print `bool(x)` for: `0, 1, -1, 0.0, "", "x", [], [0], {}, None, " "`.
✅ You can state the rule: only "empty"/zero/None are falsy.

### B5 — f-string formatting
Given `pi = 3.14159`, `n = 42`, `r = 0.8734`, print: pi to 3 decimals, n zero-padded to 5 digits, r as a percentage, and `1234567` with thousands separators.
✅ Outputs `3.142`, `00042`, `87.34%`, `1,234,567`.

### B6 — Alias vs copy
Create `a = [1,2,3]`. Make `b = a` and `c = a[:]`. Append different values to each. Print all three and explain.
✅ You correctly predict `a`/`b` share, `c` is independent.

### B7 — `is` vs `==` explorer
For pairs `(256,256)`, `(257,257)`, `("hi","hi")`, `([1],[1])`, print both `is` and `==`. Explain each.
✅ You can explain interning and identity vs value.

### B8 — Integer division & modulo
Print and explain `17 // 5`, `17 % 5`, `-17 // 5`, `-17 % 5`, `17 // -5`.
✅ You understand floor division rounds toward −∞ and `%` sign follows the divisor.

### B9 — Count characters
Read a string; print its length, its uppercase, and how many vowels it has (loop + membership `in`).
✅ Works for `"Hello"` → length 5, `HELLO`, 2 vowels.

### B10 — Simple calculator
Read two numbers and an operator (`+ - * /`); print the result. Handle division by zero gracefully.
✅ `8 / 0` prints a friendly message, not a crash.

---

## Intermediate

### I1 — Mutable default bug + fix
Write the buggy `def collect(x, bucket=[])`, demonstrate the shared-state bug across 3 calls, then write the correct version.
✅ You show `[1]`, `[1,2]`, `[1,2,3]` (bug) vs `[1]`, `[2]`, `[3]` (fixed).

### I2 — Deep vs shallow copy
Build `data = [[1,2],[3,4]]`. Make a shallow copy and a `copy.deepcopy`. Mutate an inner list in the original. Show which copies changed.
✅ Shallow copy's inner list changes; deep copy's doesn't.

### I3 — LEGB tracer
Write nested functions demonstrating a name found at each LEGB level. Then use `global` and `nonlocal` to rebind. Print at each level.
✅ You can predict every printed value.

### I4 — UnboundLocalError reproduction
Reproduce `UnboundLocalError` by assigning to a module variable inside a function without `global`. Then fix it two ways (with `global`, and by passing/returning).
✅ You can explain *why* the read fails before the assignment.

### I5 — Number base converter
Read a decimal integer; print its binary, octal, and hex representations (`bin`, `oct`, `hex`, and f-string `:b :o :x`). Then parse `"ff"` back with `int("ff", 16)`.
✅ `255` → `0b11111111`, `0o377`, `0xff`; round-trips.

### I6 — Float precision investigation
Show `0.1 + 0.2 != 0.3`. Fix the comparison with `math.isclose`. Then compute `Decimal("0.1")+Decimal("0.2")` and show it's exactly `0.3`.
✅ You can explain binary floating point.

### I7 — Identity map
Given a list with duplicate values including small and large ints and strings, print `id()` of each and identify which share identity (interned) and which don't.
✅ You correctly predict which share ids.

### I8 — Namespace inspection
Define some module-level names and a function with locals. Print `globals()` keys, and inside the function print `locals()`. Explain the difference.
✅ You see names as dict keys and distinguish the two namespaces.

---

## Advanced

### A1 — Reference-count observer
Use `sys.getrefcount` to watch an object's count rise/fall as you bind and `del` names. Explain the always-extra count.
✅ You narrate each change correctly.

### A2 — Prove `+=` vs `+` at the bytecode level
Use `dis.dis` on `"x += [1]"` and `"x = x + [1]"`. Explain the differing opcodes and the aliasing consequence.
✅ You identify the in-place vs new-object ops.

### A3 — String concat benchmark
Benchmark loop `+=` concatenation vs `"".join` for 50,000 pieces using `timeit`. Report the ratio; explain O(n²) vs O(n).
✅ `join` is dramatically faster; you explain immutability's role.

### A4 — Interning experiment
Use `sys.intern` to force-intern two equal long strings and show `is` becomes True. Explain when interning helps performance.
✅ You demonstrate and explain identity-based lookup speedups.

### A5 — Custom truthiness
Write a class with `__bool__` (or `__len__`) so instances are falsy when "empty." Show it works in an `if`.
✅ `if my_obj:` respects your definition.

---

## Real-world

### R1 — Config parser (no libraries)
Read lines like `key=value` from a multiline string; build a dict; convert numeric values to int/float where possible, `"true"/"false"` to bool. Handle blank lines and comments (`#`).
✅ Produces a correctly-typed dict; robust to messy input.

### R2 — Input validation gauntlet
Write a function `read_positive_int(prompt)` that loops until the user enters a valid positive integer, handling non-numeric input and negatives with clear messages.
✅ Never crashes; only returns a valid positive int.

### R3 — Object inspector utility
Write `inspect(obj)` that prints an object's `type`, `id`, whether it's mutable (by attempting a safe check or a known-type table), its `sys.getsizeof`, and its truthiness. (This is the seed of the capstone.)
✅ Works for int, str, list, dict, custom object.

---

## LeetCode / FAANG-style warm-ups (pure Python)

Solve, then state time/space complexity (formalized in Module 13).

1. **Reverse integer** — reverse the digits of an int, return 0 on 32-bit overflow. *(Amazon/Google screen.)*
2. **Fizz Buzz** — 1..n. *(Universal.)*
3. **Palindrome number** — without converting to string.
4. **Single number** — every element appears twice except one; find it (hint: XOR `^`). *(Bit trick — Google/Meta.)*
5. **Count set bits** — number of 1s in an integer's binary. *(Bit manipulation.)*
6. **Power of two** — is n a power of 2? (`n & (n-1) == 0`). *(Amazon.)*
7. **Swap without temp** — as a function.
8. **Sum of digits until single digit** (digital root).
9. **Celsius↔Fahrenheit** both directions, formatted.
10. **Validate variable name** — given a string, decide if it's a legal Python identifier (`str.isidentifier()` and not a keyword).

---

## Self-grading & solution guidance

- **Alias/copy exercises:** verify with `id()` — matching ids = shared object.
- **Scope exercises:** if a value surprises you, add prints of `locals()`/`globals()`.
- **Float/bit exercises:** check against Python's own operators as ground truth.
- **LeetCode warm-ups:** test edge cases — 0, negatives, empty input, single element, max/min int.
- Don't look up answers before a genuine attempt. Struggle first; it's where the model forms.

**Mastery bar for Module 01:** you can do R3 (object inspector) from scratch and correctly predict every output in the "predict-then-run" section of `03_Examples.md`.
