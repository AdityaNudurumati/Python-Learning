# Internals — Python for AI Engineers

This file makes the abstract pipeline *concrete*. You will run commands that expose the tokenizer, AST, bytecode, and VM. Interviews at the companies you're targeting love candidates who have actually *looked* at bytecode, not just read about it.

---

## 1. The full execution pipeline, with tools for each stage

```
 SOURCE ──tokenize──▶ TOKENS ──parse──▶ AST ──compile──▶ BYTECODE ──run──▶ PVM
   .py       │           │       │        │        │         │        │
   file   tokenize    token     ast     compile()  code    dis     ceval.c
          module      stream    module              object  module  (the loop)
```

Each stage has a standard-library tool you can inspect **right now**.

---

## 2. Stage 1 — Tokenizing

The lexer turns raw text into a stream of **tokens** (the smallest meaningful units).

```python
import tokenize, io

code = "x = 1 + 2\n"
for tok in tokenize.generate_tokens(io.StringIO(code).readline):
    print(tokenize.tok_name[tok.type], repr(tok.string))
```
Output (abridged):
```
NAME 'x'
OP '='
NUMBER '1'
OP '+'
NUMBER '2'
NEWLINE '\n'
ENDMARKER ''
```

**Takeaway:** whitespace and indentation are *real tokens* in Python (`INDENT`/`DEDENT`). This is why indentation is syntax, not decoration.

---

## 3. Stage 2 — Parsing to an AST

The parser builds an **Abstract Syntax Tree** — a structured tree of the grammar.

```python
import ast

tree = ast.parse("x = 1 + 2")
print(ast.dump(tree, indent=2))
```
Output:
```
Module(
  body=[
    Assign(
      targets=[Name(id='x', ctx=Store())],
      value=BinOp(
        left=Constant(value=1),
        op=Add(),
        right=Constant(value=2)))])
```

**Why this matters for AI engineers:** the AST is not academic. Tools you'll use — `black` (formatter), `ruff` (linter), coverage tools, and even some auto-differentiation and code-transformation systems — operate on the AST. You can write code that *reads and rewrites Python code* through `ast`. (CPython 3.9+ switched to a **PEG parser**, replacing the old LL(1) grammar, enabling features like structural pattern matching.)

---

## 4. Stage 3 — Compiling to bytecode

```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
```
Output:
```
  2           RESUME                   0
  3           LOAD_FAST                0 (a)
              LOAD_FAST                1 (b)
              BINARY_OP                0 (+)
              RETURN_VALUE
```

Read it as a recipe for a **stack machine**:
- `LOAD_FAST a` — push local variable `a` onto the value stack.
- `LOAD_FAST b` — push `b`.
- `BINARY_OP +` — pop two, add, push result.
- `RETURN_VALUE` — pop the top and return it.

### The code object

Every function carries a compiled **code object** (`__code__`) holding its bytecode and metadata:

```python
c = add.__code__
print(c.co_varnames)   # ('a', 'b')  — local variable names
print(c.co_consts)     # (None,)      — constants used
print(c.co_code)       # b'...'       — raw bytecode bytes
print(c.co_argcount)   # 2
```

You are looking at the artifact CPython actually executes. This is as close to the metal as pure Python gets.

---

## 5. Constant folding (a peephole optimization)

Recall from Examples that `1 + 2` compiled to a single constant `3`. CPython's compiler runs a **peephole/AST optimizer** that pre-computes constant expressions and simplifies obvious patterns.

```python
import dis
dis.dis("x = 1 + 2")     # LOAD_CONST 3  — folded at compile time
dis.dis("x = a + 2")     # NOT folded — 'a' is unknown until runtime
```

**Interview point:** constant folding is why `60 * 60 * 24` in your code costs *nothing* at runtime — it's computed once, at compile time, and stored as `86400`.

---

## 6. Stage 4 — The Python Virtual Machine (the eval loop)

The PVM is implemented in CPython's C source file `Python/ceval.c`. Conceptually it is:

```c
for (;;) {                        // the "evaluation loop"
    opcode = fetch_next_bytecode();
    switch (opcode) {
        case LOAD_FAST:  push(locals[oparg]);            break;
        case BINARY_OP:  b = pop(); a = pop();
                         push(a OP b);                    break;
        case RETURN_VALUE: return pop();
        ...
    }
}
```

It is a **stack-based** VM (contrast: some VMs are register-based). Values live on a per-frame **value stack**; each function call gets a **frame object** (`__code__` + local variables + a pointer back to the caller). We map frames and the call stack in detail in Module 09.

### The specializing adaptive interpreter (CPython 3.11+, PEP 659)

Modern CPython watches bytecode as it runs and **specializes** hot instructions. Example: a generic `BINARY_OP` that sees only integers gets rewritten in-place to a faster `BINARY_OP_ADD_INT` that skips type checks. This — plus the 3.13+ experimental **JIT** and **free-threaded (no-GIL) build** — is why "CPython is slow" is increasingly out of date. Know the trajectory.

---

## 7. Everything is an object (the foundation of everything later)

In CPython, *every* value is a `PyObject` in C, carrying at minimum:
- a **reference count** (how many names point to it),
- a **type pointer** (what kind of object it is).

```python
>>> x = 256
>>> type(x)          # <class 'int'>
>>> id(x)            # its identity ≈ memory address
>>> sys.getrefcount(x)   # how many references (roughly)
```

This uniform object model is *why* Python can be so dynamic — functions, classes, modules, and even types are all objects you can pass around. It's also *why* Python uses more memory than C (every integer is a full heap object with overhead). Modules 01 and 09 build the entire memory model on this fact.

### The small-integer cache (a classic gotcha, previewed)

```python
>>> a = 256; b = 256
>>> a is b       # True  — CPython pre-caches integers -5..256
>>> a = 257; b = 257
>>> a is b       # often False — 257 is not cached; two distinct objects
```
`is` compares *identity* (same object), `==` compares *value*. Confusing them is a top beginner bug (see `05_CommonMistakes.md`).

---

## 8. Reference counting + garbage collection (preview of Module 09)

CPython reclaims memory two ways:
1. **Reference counting** — each object counts references to it; when the count hits 0, it's freed *immediately*. Fast, deterministic, but can't handle *cycles* (A→B→A).
2. **Cyclic garbage collector** — a periodic tracer (`gc` module) that finds and frees unreachable *cycles*.

```python
import sys, gc
x = []
print(sys.getrefcount(x))   # count (includes the temporary arg reference)
y = x                        # +1 reference
del y                        # -1
print(gc.get_count())        # generational GC counters
```

This is *the* reason the GIL exists: refcounts must be updated atomically, and the GIL is the simplest way to guarantee that. Module 09 is the full treatment.

---

## 9. Where the `.pyc` cache lives and why

```
my_package/
├── module.py
└── __pycache__/
    └── module.cpython-312.pyc      # cached bytecode, tagged by version
```
- Only **imported modules** are cached, not the top-level script you run.
- The filename encodes the interpreter version, so multiple Pythons don't clash.
- CPython checks the source's mtime/hash; if unchanged, it loads the `.pyc` and skips recompilation — a startup win, especially for large libraries.

---

## 10. Measuring, not guessing: performance tools

Engineers profile; amateurs guess.

```python
# Micro-benchmark
import timeit
print(timeit.timeit("sum(range(100))", number=100_000))

# Byte-size of an object
import sys
print(sys.getsizeof(0), sys.getsizeof(10**100))   # ints grow in size!

# Profile a whole program
#   python -m cProfile -s cumtime my_script.py
```

The lesson that echoes through every later module: **pure-Python loops are slow because each iteration runs many bytecode ops through the C eval loop, each touching full PyObjects.** Vectorizing into NumPy moves the loop into compiled C over a contiguous memory block — often 10–100×. You'll feel this in Module 14.

---

## 11. Putting it together — trace one line end to end

`total = a + b` where `a=3, b=4`:

```
SOURCE:   total = a + b
   │
TOKENS:   NAME(total) OP(=) NAME(a) OP(+) NAME(b)
   │
AST:      Assign(target=total, value=BinOp(Name a, Add, Name b))
   │
BYTECODE: LOAD_FAST a      → stack: [3]
          LOAD_FAST b      → stack: [3, 4]
          BINARY_OP +      → stack: [7]
          STORE_FAST total → stack: [] ; local total = 7
   │
PVM:      the C eval loop executed each op; refcount of the int 7 is managed;
          when 'total' is later rebound or the frame dies, refcounts adjust,
          and objects with count 0 are freed.
```

If you can narrate this paragraph from memory, you understand Python more deeply than most working developers.

---

## Summary

- **Tools per stage:** `tokenize` → `ast` → `dis`/`__code__` → `ceval.c` loop.
- CPython uses a **PEG parser** (3.9+) and a **stack-based VM**.
- **Constant folding** and the **specializing adaptive interpreter** (3.11+) optimize hot code; a **JIT** and **no-GIL** build are arriving (3.13+).
- **Everything is a PyObject** with a refcount and type pointer.
- Memory = **reference counting + cyclic GC**; refcounting motivates the **GIL**.
- `.pyc` files cache imported-module bytecode for faster startup.
- **Profile, don't guess**; pure-Python loops are slow — push math to C/NumPy.

## Revision notes

1. `tokenize`, `ast`, `dis` — run all three on one line and narrate the flow.
2. Bytecode runs on a **stack machine**; `LOAD_*` pushes, `BINARY_OP` pops two.
3. `is` = identity, `==` = value; small ints (−5..256) are cached.
4. Refcount→0 frees immediately; **cycles** need the `gc`.
5. GIL exists because refcounts must be updated safely.
6. CPython is getting fast (adaptive interpreter, JIT, no-GIL) — don't parrot "Python is slow" without nuance.
