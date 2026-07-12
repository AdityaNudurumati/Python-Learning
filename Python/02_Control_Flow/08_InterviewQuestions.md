# Interview Questions — Control Flow

🟢 easy · 🟡 medium · 🔴 hard. Answer aloud, then check.

---

## Conceptual

**🟢 Q1. What does a `for` loop actually do under the hood?**
> It calls `iter(obj)` to get an iterator, then repeatedly calls `next()` to get each item, binding it to the loop variable and running the body, until `next()` raises `StopIteration`, at which point the loop ends.

**🟡 Q2. Iterable vs iterator?**
> An **iterable** can produce an iterator (has `__iter__`) and can be looped many times (list, str, dict, range). An **iterator** produces values one at a time (has `__next__`), and is **exhausted** after one pass (generators, `zip`, `enumerate`, file objects). Every iterator is an iterable (its `__iter__` returns itself).

**🟡 Q3. What is the loop `else` clause?**
> A block attached to `for`/`while` that runs **only if the loop finished without executing `break`**. Read it as "no break." Useful for search loops: the `else` is the "not found" case.

**🟢 Q4. Difference between `break`, `continue`, and `pass`?**
> `break` exits the innermost loop; `continue` skips to the next iteration; `pass` is a no-op placeholder that does nothing (used where a statement is syntactically required).

**🟡 Q5. How do you break out of nested loops?**
> Python has no labeled break. Cleanest: refactor into a function and `return`. Alternatives: a boolean flag checked by the outer loop, or `for...else`.

**🟡 Q6. When would you use `while` instead of `for`?**
> When the number of iterations isn't known in advance — retry loops, reading until EOF/sentinel, event/game loops, and convergence loops (iterate until the change is below a threshold).

**🔴 Q7. How is `match`/`case` different from a C `switch`?**
> A `switch` only compares a value against constants. `match` does **structural pattern matching**: it can destructure sequences and mappings, match by class and attributes, capture parts of the subject into variables, combine patterns with `|`, and add `if` guards. It's closer to functional-language pattern matching than to `switch`.

**🟡 Q8. What's the gotcha with a bare name in a `case`?**
> A bare name (`case x:`) is a **capture pattern** — it matches *anything* and binds it to that name. It does **not** compare against an existing variable of that name. To match a constant, use a literal (`case 200:`) or a dotted name (`case Status.OK:`).

**🟢 Q9. Why is `for i in range(len(x))` discouraged?**
> It's un-Pythonic and error-prone. Use `enumerate(x)` when you need indices, or iterate `x` directly when you only need values. It also breaks if you switch to a non-indexable iterable.

**🟡 Q10. Why are Python loops slow, and what do you do about it?**
> Each iteration runs multiple bytecode ops through the C eval loop and touches full objects. For hot numeric paths, vectorize with NumPy (loop moves into C), use built-ins (`sum`, `any`, `all`) that loop in C, or use comprehensions.

**🟡 Q11. What does short-circuit evaluation mean for control flow?**
> `and`/`or` stop evaluating as soon as the result is determined and return the deciding operand. `a and b` returns `a` if `a` is falsy (skipping `b`); `a or b` returns `a` if `a` is truthy. This lets you write guards like `data and data[0]` that avoid errors.

**🟢 Q12. What's wrong with `if x == 1 or 2 or 3:`?**
> It parses as `(x == 1) or 2 or 3`; since `2` is truthy, the condition is always true. Use `if x in (1, 2, 3):`.

---

## Coding / predict-the-output

**🟡 Q13. Output?**
```python
for i in range(5):
    if i == 3:
        break
else:
    print("done")
print(i)
```
> No `"done"` (break happened, so `else` skipped); prints `3`. (The loop variable retains its last value.)

**🟡 Q14. Print all primes below 20 using `for/else`.**
```python
for n in range(2, 20):
    for d in range(2, int(n**0.5) + 1):
        if n % d == 0:
            break
    else:
        print(n, end=" ")     # 2 3 5 7 11 13 17 19
```
> The `else` runs when no divisor was found → prime.

**🟡 Q15. FizzBuzz 1..15.**
```python
for n in range(1, 16):
    if n % 15 == 0: print("FizzBuzz")
    elif n % 3 == 0: print("Fizz")
    elif n % 5 == 0: print("Buzz")
    else: print(n)
```
> Order matters: check 15 (both) *before* 3 and 5.

**🟡 Q16. Output?**
```python
z = zip([1, 2, 3], ["a", "b"])
print(len(list(z)))
print(len(list(z)))
```
> `2` then `0`. `zip` stops at the shorter input (length 2), and the iterator is exhausted after the first `list()`.

**🔴 Q17. Write a command parser with `match` that handles `"move N"`, `"turn left|right"`, `"quit"`, else unknown.**
```python
def parse(cmd):
    match cmd.split():
        case ["move", n] if n.isdigit():
            return f"move {int(n)}"
        case ["turn", ("left" | "right") as d]:
            return f"turn {d}"
        case ["quit"]:
            return "quit"
        case _:
            return "unknown"
```

**🟢 Q18. Swap loop that mutates safely — remove all evens from a list.**
> `nums = [x for x in nums if x % 2]` (build new list) — don't `remove` during iteration.

**🟡 Q19. What's the time complexity of two nested loops each over n items?**
> O(n²). Three nested → O(n³). Nested loops multiply.

---

## Rapid-fire

| Q | A |
|---|---|
| `for` calls what two functions? | `iter()`, then `next()` |
| Loop ends when `next()` raises? | `StopIteration` |
| `else` on a loop runs when? | no `break` occurred |
| `break` exits? | innermost loop only |
| Exit nested loops cleanly? | `return` from a function |
| `range(n)` yields? | 0..n-1 (half-open) |
| Is `range` lazy? | yes |
| Is `zip` re-iterable? | no (one-shot iterator) |
| `match` default case? | `case _:` |
| Bare name in `case` is? | a capture (matches anything) |
| Index+value idiom? | `enumerate` |
| Parallel-iterate idiom? | `zip` |

---

## Practice protocol
Drill Q1, Q2, Q3, Q7, Q13, Q14, Q16 until instant — the iterator protocol, `for/else`, and `match` semantics are the highest-signal control-flow questions. For every predict-the-output, write your answer *then* run it.
