# Projects & Capstones — Functions

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Standard library; heavy use of closures, decorators, generators, and HOFs.

---

## 10 Beginner projects

1. **Calculator library** — pure functions for arithmetic with type hints/docstrings.
2. **Temperature converter suite** — C/F/K with default units.
3. **String utilities** — reverse, palindrome, title-case, using functions.
4. **Simple validators** — `is_email`, `is_phone` as pure functions.
5. **Number generator** — generator yielding evens/odds/primes up to n.
6. **Fibonacci trio** — recursive, iterative, generator versions.
7. **Sort-by-key demos** — sort records by different keys with `key=`.
8. **Compose two functions** — a `compose2(f, g)` helper.
9. **Countdown generator** — with configurable step.
10. **Greeting factory** — closure returning personalized greeters.

## 10 Intermediate projects

1. **Decorator toolkit** — `@timed`, `@log_calls`, `@memoize`, `@count_calls`.
2. **Retry decorator** — parametrized with backoff.
3. **Function registry / plugin system** — `@register(name)` + dispatch.
4. **Lazy CSV pipeline** — stream, filter, transform, aggregate with generators.
5. **Running-statistics coroutine** — mean/variance via `send()`.
6. **Curry / partial-application library** — build partials and curried functions.
7. **Pipeline builder** — `pipe(data, *funcs)` applying functions in sequence.
8. **Rate limiter** — decorator using closure-tracked timestamps.
9. **Type-checking decorator** — validate arg types against annotations.
10. **Infinite sequence toolbox** — generators for naturals, primes, fibs + `islice` helpers.

## 5 Advanced projects

1. **Mini `functools`** — reimplement `partial`, `reduce`, `lru_cache`, `wraps` from scratch; test against the stdlib.
2. **Memoization with TTL + max size** — a real caching decorator with eviction.
3. **Generator-based state machine** — model a protocol/parser as a coroutine.
4. **Async-free task scheduler** — cooperative scheduling using generators (`yield` as "await").
5. **Reactive stream library** — composable lazy operators (`map`/`filter`/`take`/`window`) over generators.

## 3 Production-level projects

1. **`deco` — a production decorator library** (packaged, typed, tested): `timed`, `retry`, `rate_limit`, `cached(ttl)`, `validate`, `deprecated` — all with `@wraps`, works on functions and methods, ≥90% coverage.
2. **`streams` — a lazy data-pipeline library**: generator-based `Pipeline` with `.map().filter().batch().take()`, memory-profiled to prove O(1) footprint.
3. **`taskflow` — a generator-based cooperative scheduler service** (FastAPI): submit generator "tasks," round-robin execute them, expose status via API.

---

## 🏆 ENTERPRISE CAPSTONE — "MicroWeb: A Minimal Web Framework (Flask-from-scratch)"

Build a tiny but real web framework whose entire routing/middleware system is powered by **decorators, closures, and higher-order functions** — exactly how Flask/FastAPI work. This forces mastery of every Module 03 concept and produces an impressive, educational portfolio piece.

### Requirements

**Functional**
- **Route decorators**: `@app.get("/path")`, `@app.post("/path")` register handler functions in a routing table (decorators + closures + registration-at-import).
- **Path parameters**: `@app.get("/users/<id>")` capture params and pass to the handler.
- **Middleware via decorators**: `@app.middleware` wraps every request (logging, timing, auth) — stacked decorators / HOFs.
- **Dependency injection**: handlers declare needs; the framework supplies them (partial application / closures).
- **Response helpers**: return dict → JSON, string → HTML.
- **A dev server**: use `http.server`/`wsgiref` from the stdlib to actually serve requests.
- **Generator-based streaming responses** for large payloads.

**Non-functional**
- Standard library only (`wsgiref`/`http.server`, `json`, `functools`, `inspect`, `re`).
- Fully type-hinted; passes `mypy --strict`, `ruff`, `black`.
- ≥85% test coverage (handlers and routing are pure → easy to test).

### Architecture diagram

```
   HTTP request
        │
        ▼
   ┌─────────────────────────────────────────────┐
   │  MIDDLEWARE CHAIN  (stacked decorators/HOFs) │
   │   logging → timing → auth → ...              │
   └───────────────────────┬─────────────────────┘
                           ▼
   ┌─────────────────────────────────────────────┐
   │  ROUTER  (dict: (method, pattern) → handler) │  populated by
   │  match path → extract <params>               │  @app.get/@app.post
   └───────────────────────┬─────────────────────┘  (decorators at import)
                           ▼
   ┌─────────────────────────────────────────────┐
   │  HANDLER  (user function)                    │  args injected via
   │  returns dict/str/generator                  │  closures/partial
   └───────────────────────┬─────────────────────┘
                           ▼
   RESPONSE (JSON / HTML / streamed via generator)
```

### Folder structure

```
microweb/
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/microweb/
│   ├── __init__.py
│   ├── app.py           # App class: route decorators, dispatch
│   ├── router.py        # route table, pattern matching, param extraction
│   ├── middleware.py    # middleware decorators / chain builder
│   ├── request.py       # Request object
│   ├── response.py      # Response helpers (json/html/stream)
│   ├── injection.py     # dependency injection via inspect + partial
│   └── server.py        # dev server (wsgiref)
├── tests/
│   ├── test_router.py
│   ├── test_middleware.py
│   └── test_handlers.py
└── examples/
    └── demo_app.py      # a sample app using the framework
```

### Implementation plan / milestones

- **M1 (day 1–2):** `App` class + `@app.get/@app.post` decorators registering `(method, path) → handler` in a dict. Prove registration happens at import.
- **M2 (day 3):** `router.py` — compile `<param>` patterns to regex, match a path, extract params. Tests.
- **M3 (day 4):** `request.py`/`response.py` — parse method/path/query/body; JSON & HTML responses.
- **M4 (day 5):** `server.py` — wire to `wsgiref`; serve real requests; dispatch to handlers.
- **M5 (day 6):** `middleware.py` — stacked-decorator middleware chain (logging/timing/auth). Show HOF composition.
- **M6 (day 7):** `injection.py` — inspect handler signatures and inject dependencies (partial/closures).
- **M7 (day 8):** generator-based streaming responses.
- **M8 (day 9–10):** tests ≥85%, mypy strict, docs, `examples/demo_app.py`, README with `curl` transcripts.

### Best practices to enforce
- Every decorator uses `functools.wraps`.
- Routing table populated declaratively at import (like real frameworks).
- Handlers are pure-ish (request in → response out) for testability.
- Middleware composes via clean HOFs; order documented.
- No third-party deps — prove you understand the machinery, not a library.

### Testing strategy
- Router: table-driven tests of path patterns → matched handler + extracted params (including no-match, trailing slashes).
- Middleware: assert order and that each wraps correctly (`__name__` preserved).
- Handlers: call the dispatch function with synthetic requests, assert responses.
- Streaming: assert the generator response yields chunks lazily.
- End-to-end: start the dev server in a thread, hit it with `urllib`, assert responses.

### Deployment
- Package + install; `microweb run examples/demo_app.py` serves it.
- Optional: a `Dockerfile`; document how a real framework would swap `wsgiref` for `gunicorn`/`uvicorn` (bridge to Module 23).

### Interview questions this project prepares you for
- "How does a route decorator work?" (Your `@app.get`.)
- "Explain decorators and closures with a real example." (This whole project.)
- "How would you implement middleware?" (Stacked HOFs.)
- "How does dependency injection work?" (inspect + partial.)
- "How do you stream a large response?" (Generator response.)

### Possible improvements (stretch)
- Async handlers (bridge to Module 08 asyncio).
- Blueprints/sub-apps (nested routers).
- Automatic request-body validation from type hints (bridge to pydantic, Module 23).
- WebSocket support.
- Real WSGI/ASGI compliance so it runs under gunicorn/uvicorn.

---

## How to treat these
- Beginner/Intermediate: 30–120 min; build fluency with decorators/generators.
- Advanced/Production: 1–4 days; the decorator library and streams library are strong portfolio pieces.
- **Capstone: ~2 weeks.** MicroWeb teaches you *how the frameworks you'll use every day actually work* — and demonstrates deep command of first-class functions. A standout GitHub project.
