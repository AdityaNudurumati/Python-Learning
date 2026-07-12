# Projects & Capstones — Object-Oriented Programming

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Each forces class-design decisions.

---

## 10 Beginner projects

1. **Bank account system** — accounts, deposit/withdraw, transaction history.
2. **Library catalog** — Book/Member/Library with borrow/return.
3. **Shape area calculator** — Shape ABC + concrete shapes.
4. **Contact manager** — Person/AddressBook with composition.
5. **Dice/card simulator** — Die/Card/Deck with dunders.
6. **Temperature/unit classes** — properties + validation.
7. **Vector/complex math** — operator overloading.
8. **Animal zoo** — inheritance + polymorphism.
9. **Todo app (OOP)** — Task/TaskList with status.
10. **Simple calculator (OOP)** — Expression classes.

## 10 Intermediate projects

1. **Fraction/Money class** — exact arithmetic, comparisons, formatting.
2. **Matrix library** — operations, `__matmul__`, transpose, determinant.
3. **Observer-based event system** — subject/observers, event bus.
4. **Strategy-based sorter/pricer** — pluggable algorithms.
5. **State machine framework** — generic FSM with transitions.
6. **Descriptor validation library** — typed/ranged/regex fields.
7. **Plugin system** — `__init_subclass__` auto-registration.
8. **Context-manager toolkit** — Timer, Transaction, TempFile classes.
9. **Card game (Blackjack/War)** — full game with classes.
10. **Shopping cart + discounts** — OCP via strategies.

## 5 Advanced projects

1. **Mini ORM** — descriptor fields, Model base, query builder (bridges Module 04).
2. **Dependency injection container** — register/resolve services by interface.
3. **Entity-Component-System (ECS)** — composition-first game architecture.
4. **Expression evaluator (interpreter pattern)** — AST of node classes.
5. **Serialization framework** — to/from JSON/dict via introspection + descriptors.

## 3 Production-level projects

1. **`domainkit` — a domain-modeling library** (packaged, typed, tested): value objects, entities, ABCs/Protocols, validation via descriptors; ≥90% coverage.
2. **`eventbus` — a production event system**: typed events, sync/async handlers, weak-ref subscriptions (bridges Module 08); documented patterns.
3. **`fakeorm` — an ORM over SQLite** (real DB, Module 10): models, fields, migrations, a query API; containerized demo.

---

## 🏆 ENTERPRISE CAPSTONE — "PyORM: A Mini Object-Relational Mapper"

Build a small but real ORM — the kind of library (Django ORM, SQLAlchemy, Peewee) that maps Python classes to database tables using **every advanced OOP feature**: descriptors (fields), metaclasses/`__init_subclass__` (model registration & schema), `@property`, dunder methods, ABCs, and design patterns. This is the definitive Module-05 portfolio piece — it demonstrates you understand OOP at the depth libraries are built on.

### Requirements

**Functional**
- **Model base class**: subclass `Model` to define a table; fields declared as class attributes.
- **Field descriptors**: `IntegerField`, `CharField(max_length=)`, `BooleanField`, `ForeignKey` — each validating on assignment via the descriptor protocol.
- **Schema from class**: on class definition, collect fields (via `__init_subclass__` or a metaclass) and generate `CREATE TABLE` SQL.
- **CRUD**: `obj.save()`, `Model.get(id)`, `Model.filter(**kwargs)`, `obj.delete()`.
- **Query builder**: `User.filter(age__gt=18).order_by("name").limit(10)` returning model instances.
- **Relationships**: `ForeignKey` with lazy loading of the related object (descriptor + `@property`).
- **Backend**: SQLite via the stdlib `sqlite3` (Module 10).

**Non-functional**
- Standard library only (`sqlite3`, `abc`, `typing`).
- Fully type-hinted; `mypy --strict`, `ruff`, `black` clean.
- ≥85% test coverage.
- Every design choice (descriptor vs property, `__init_subclass__` vs metaclass) documented with rationale.

### Architecture diagram

```
   class User(Model):                         ┌──────────────────────────┐
       name = CharField(max_length=50)  ─────▶ │  FIELD DESCRIPTORS       │  validate on set,
       age  = IntegerField()                   │  (__get__/__set__/       │  store in instance
                                               │   __set_name__)          │
              │ class creation hook            └────────────┬─────────────┘
              ▼                                             │
   ┌────────────────────────────┐                          ▼
   │ __init_subclass__ / Meta   │  collects fields ──▶ ┌──────────────┐
   │ builds schema + registers  │                      │  SCHEMA/SQL  │──▶ CREATE TABLE
   └────────────┬───────────────┘                      │  generator   │
                │                                       └──────────────┘
                ▼
   ┌────────────────────────────┐    ┌──────────────┐    ┌──────────────────┐
   │  QUERY BUILDER             │───▶│ SQL COMPILER │───▶│ sqlite3 backend  │
   │ .filter().order_by()...    │    │ (params)     │    │ (execute/fetch)  │
   └────────────────────────────┘    └──────────────┘    └────────┬─────────┘
                                                                    ▼
                                                        rows → Model instances
```

### Folder structure

```
pyorm/
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/pyorm/
│   ├── __init__.py
│   ├── fields.py        # descriptor-based fields + validation
│   ├── model.py         # Model base, __init_subclass__/metaclass, save/get/delete
│   ├── schema.py        # class → CREATE TABLE SQL
│   ├── query.py         # QuerySet builder (filter/order_by/limit) + SQL compile
│   ├── relations.py     # ForeignKey descriptor with lazy load
│   └── backend.py       # sqlite3 connection + execution
├── tests/
│   ├── test_fields.py
│   ├── test_model.py
│   ├── test_query.py
│   └── test_relations.py
└── examples/
    └── demo.py          # define models, CRUD, queries
```

### Implementation plan / milestones

- **M1 (day 1–2):** `fields.py` — descriptor fields with `__set_name__`/`__get__`/`__set__` + validation. Tests.
- **M2 (day 3):** `model.py` — `Model` base; `__init_subclass__` collects fields; store field registry. Compare a metaclass approach in a branch.
- **M3 (day 4):** `schema.py` — generate `CREATE TABLE` from fields; `backend.py` — sqlite3 connect/execute.
- **M4 (day 5–6):** CRUD — `save` (INSERT/UPDATE), `get`, `delete`; map rows → instances.
- **M5 (day 7–8):** `query.py` — `filter(**lookups)` with `__gt`/`__lt`/`__in` operators, `order_by`, `limit`; parameterized SQL (no injection).
- **M6 (day 9):** `relations.py` — `ForeignKey` lazy loading via descriptor + `@property`.
- **M7 (day 10–11):** tests ≥85%, mypy strict, docs, `examples/demo.py`, README with design-decisions section.

### Best practices to enforce
- Fields are **descriptors** (validation lives with the field, reused across models) — a textbook DIP/reuse win.
- Prefer **`__init_subclass__`** over a metaclass unless you truly need class-object customization; document the choice.
- **Parameterized SQL only** — never string-format user values (SQL injection).
- Separate concerns: fields / schema / query / backend / relations — each independently testable (SRP).
- Query builder is immutable/chainable (each method returns a new QuerySet).

### Testing strategy
- Field validation: valid/invalid values, boundary (max_length), type errors.
- Model: define a model, `save`, `get` back, assert round-trip equality.
- Query: filter/order/limit against a seeded in-memory SQLite DB; compare to expected rows.
- Relations: FK lazy-load returns the correct related instance; no query until accessed.
- SQL injection: malicious values are safely parameterized.
- Property-based (Module 11): random models/records round-trip correctly.

### Deployment
- Package + install; run `examples/demo.py` against an in-memory or file SQLite DB.
- Optional: expose models via FastAPI CRUD endpoints (bridges Module 23).

### Interview questions this project prepares you for
- "How does Django's ORM map classes to tables?" (Your descriptors + `__init_subclass__`.)
- "What's a descriptor and where is it used?" (Your fields.)
- "Metaclass vs `__init_subclass__` vs decorator?" (Your documented choice.)
- "How do you prevent SQL injection?" (Parameterized queries.)
- "Design a validation system." (Descriptor fields.)

### Possible improvements (stretch)
- Migrations (schema diffing).
- More field types + custom validators.
- `select_related` / eager loading; joins.
- Connection pooling; other backends (Postgres).
- Async backend (bridges Module 08).
- A tiny query-expression DSL (`Q` objects).

---

## How to treat these
- Beginner/Intermediate: 30–120 min; each cements a pillar/pattern.
- Advanced/Production: 1–5 days; the mini-ORM and DI container are standout interview talking points.
- **Capstone: ~2 weeks.** PyORM proves you understand OOP at library-author depth — descriptors, class creation hooks, and clean layered design. Few beginner portfolios have anything like it.
