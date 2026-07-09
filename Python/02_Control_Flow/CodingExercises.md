# Coding Exercises — Control Flow

**goal → task → success check.** Predict output first. Pure Python.

---

## Beginner

### B1 — FizzBuzz
Print 1..100; "Fizz" for /3, "Buzz" for /5, "FizzBuzz" for both.
✅ Order: check both first.

### B2 — Sum of even numbers
Sum all even numbers from 1 to n using a loop.
✅ n=10 → 30.

### B3 — Factorial
Compute n! with a `for` loop.
✅ 5 → 120; handle 0 → 1.

### B4 — Multiplication table
Print the times table for a given number (1..10).
✅ Clean aligned output.

### B5 — Count vowels
Loop a string; count vowels using membership `in`.
✅ "education" → 5.

### B6 — Grade classifier
Given a score, return A/B/C/D/F with if/elif/else.
✅ Boundaries correct (90=A, 89=B...).

### B7 — Reverse a number
Reverse the digits of an integer using a `while` loop and `%`/`//`.
✅ 1234 → 4321.

### B8 — GCD (Euclid)
Compute gcd(a, b) with a `while` loop: `while b: a, b = b, a % b`.
✅ gcd(48, 36) → 12.

### B9 — Collatz sequence
Print the Collatz sequence from n until it reaches 1 (`n//2` if even, `3n+1` if odd).
✅ n=6 → 6 3 10 5 16 8 4 2 1.

### B10 — Number guessing (while + break)
Loop asking for guesses vs a fixed target; give higher/lower hints; break on correct.
✅ Terminates on correct guess.

---

## Intermediate

### I1 — Prime check + primes below n
Write `is_prime(n)`; use `for/else` to print all primes below 50.
✅ Efficient: only test up to √n.

### I2 — Pattern printing
Print a right triangle, pyramid, and diamond of `*` for height h (nested loops).
✅ Symmetric, correct spacing.

### I3 — Matrix transpose (nested loops)
Given a 2D list, produce its transpose. Then do it with `zip(*matrix)`.
✅ Both agree.

### I4 — enumerate/zip refactor
Take a `range(len())` loop and rewrite with `enumerate`; take two parallel loops and merge with `zip`.
✅ Behavior identical, code cleaner.

### I5 — Word frequency
Count word frequency in a sentence into a dict (loop + `dict.get` or `defaultdict`).
✅ Case-insensitive, punctuation-stripped.

### I6 — Command interpreter (match)
Build a `match`-based interpreter for `["add", x, y]`, `["neg", x]`, `["list", *items]`, `["quit"]`, default.
✅ Handles all shapes + default.

### I7 — Safe division loop
Loop over a list of (a, b) pairs; skip division by zero with `continue`; collect results.
✅ No crash; zeros skipped.

### I8 — Convergence loop
Approximate √n with Newton's method in a `while` loop until change < 1e-10 (with a max-iters cap + `for/else`).
✅ Matches `n ** 0.5`; can't hang.

---

## Advanced

### A1 — Sieve of Eratosthenes
Generate all primes up to n with the sieve (nested loops over a boolean list).
✅ O(n log log n); correct for n=100.

### A2 — Spiral matrix traversal
Given an m×n matrix, return elements in spiral order (careful boundary control).
✅ Classic FAANG problem; handles non-square.

### A3 — State machine
Implement a simple traffic-light / vending-machine state machine using `match` on (state, event).
✅ Correct transitions; invalid events handled.

### A4 — Pascal's triangle
Print n rows of Pascal's triangle using nested loops.
✅ Rows correct and centered.

### A5 — Game of Life step
Given a grid, compute the next generation (nested loops + neighbor counting).
✅ Correct rules; edge cells handled.

---

## Real-world

### R1 — Log-level filter
Read multiline log text; keep only lines at/above a chosen level; print with `continue` for skips.
✅ Correct filtering; handles malformed lines.

### R2 — Retry with backoff
Implement `retry(fn, attempts, base_delay)` that retries a flaky function with exponential backoff, using a `while`/`for` + `break`, and raises after exhausting attempts (`for/else`).
✅ Succeeds early if possible; raises with context otherwise.

### R3 — CSV row validator
Loop rows (list of dicts); validate each with guard clauses; collect valid rows and a list of (row_index, error) for invalid ones.
✅ No crash on bad data; clear error report.

---

## LeetCode / FAANG-style

State time/space complexity for each (formalized in Module 13).

1. **Two Sum** (brute-force nested loop first, then think about a hash map). *Amazon/Google.*
2. **Valid Parentheses** — using a stack (list) + loop. *Meta.*
3. **Maximum Subarray** (Kadane's — single loop). *Amazon.*
4. **Move Zeroes** — in-place, two-pointer loop. *Meta.*
5. **Best Time to Buy/Sell Stock** — single pass. *Amazon.*
6. **Contains Duplicate** — loop + set. *Google.*
7. **FizzBuzz** — the warm-up. *Universal.*
8. **Plus One** — array-of-digits increment with carry loop. *Google.*
9. **Spiral Matrix** — (see A2). *Microsoft.*
10. **Find the Pivot Index** — prefix sums with a loop. *Amazon.*

---

## Self-grading

- **Loop correctness:** test empty input, single element, and the largest case.
- **Convergence/while loops:** always add a max-iteration cap and verify it never hangs.
- **match exercises:** test the default/unknown branch explicitly.
- **Nested-loop exercises:** verify complexity is what you expect; can you reduce it (e.g., Two Sum from O(n²) to O(n))?

**Mastery bar for Module 02:** solve A1 (sieve), A2 (spiral), and R2 (retry) without help, and rewrite any `range(len())` loop into idiomatic form instantly.
