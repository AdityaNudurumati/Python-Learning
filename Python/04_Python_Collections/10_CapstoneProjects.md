# Projects & Capstones — Python Collections

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Standard library; every project is chosen to force a container decision.

---

## 10 Beginner projects

1. **Word frequency counter** — Counter over a text file; top-N report.
2. **Contact book** — dict of name→info with add/search/delete.
3. **To-do list** — list + tuple items, mark done, filter.
4. **Set-based tag system** — items with tag sets; query by tag intersection.
5. **Inventory tracker** — dict of item→qty; restock/sell.
6. **Grade histogram** — bucket scores with bisect/thresholds.
7. **Unique visitors** — count distinct IPs from a log with a set.
8. **Playlist queue** — deque of songs; next/previous.
9. **Anagram checker** — Counter equality.
10. **Roman numeral converter** — dict-driven.

## 10 Intermediate projects

1. **LRU cache** — OrderedDict-based, with capacity + eviction.
2. **Inverted index / mini search** — word→doc set; boolean queries.
3. **Priority task queue** — heapq with priorities and tie-breaking.
4. **Sliding-window analytics** — deque(maxlen) computing moving average/max.
5. **Graph library** — adjacency list (defaultdict(set)); BFS/DFS.
6. **Spell-suggest** — group words by sorted letters; suggest anagrams/near-matches.
7. **CSV group-by aggregator** — defaultdict grouping + Counter aggregation.
8. **Config resolver** — ChainMap layering CLI/env/defaults.
9. **Leaderboard** — heap top-K under a stream.
10. **Event de-dup pipeline** — bounded LRU set for streaming dedup.

## 5 Advanced projects

1. **HashMap from scratch** — buckets, collision handling, resizing; benchmark vs dict.
2. **Median-of-stream** — dual-heap running median.
3. **Trie (prefix tree)** — dict-of-dicts; autocomplete (bridges to Module 12).
4. **Time-series ring buffer** — deque-based fixed-window store with stats.
5. **Sorted multiset** — bisect-based, supporting rank/select queries.

## 3 Production-level projects

1. **`fastcount` — a streaming analytics library** (packaged, typed, tested): Counter/heap/deque-powered top-K, moving stats, and cardinality over streams; ≥90% coverage; benchmarked.
2. **`minisearch` — an in-memory search engine** (FastAPI): inverted index with TF-IDF ranking, boolean + phrase queries; containerized.
3. **`cachelib` — a caching library**: LRU, LFU, and TTL caches as decorators (bridges Module 03), each with the right container underneath; documented complexity.

---

## 🏆 ENTERPRISE CAPSTONE — "PyDB: An In-Memory Database Engine"

A small but real in-memory database that stores records, indexes them for fast queries, and supports a query language — built entirely on Python collections, with **every design decision justified by complexity**. It's the ultimate demonstration that you understand which container to use and why.

### Requirements

**Functional**
- **Tables** of records (list of dicts / namedtuples).
- **Primary-key index** (dict: pk → record) for O(1) point lookups.
- **Secondary indexes** (defaultdict: value → set of pks) for O(1) equality filters and set-algebra combinations (`AND`/`OR`/`NOT` = intersection/union/difference).
- **Range queries** on a sorted index (bisect) — O(log n) range scans.
- **Aggregations**: count/group-by (Counter/defaultdict), top-K (heapq).
- **CRUD**: insert/update/delete keeping all indexes consistent.
- A simple **query API**: `db.table("users").where(age=30).where_in("city", {...}).order_by("age").limit(10)`.
- **Persistence**: save/load to JSON (bridges Module 10).

**Non-functional**
- Standard library only.
- Fully type-hinted; `mypy --strict`, `ruff`, `black` clean.
- ≥85% test coverage.
- Every operation documents its complexity in the docstring.

### Architecture diagram

```
                      ┌──────────────────────────────┐
   query API  ──────▶ │        QUERY PLANNER          │  picks index by predicate
                      └───────────────┬──────────────┘
        ┌──────────────┬──────────────┼───────────────┬──────────────┐
        ▼              ▼              ▼               ▼              ▼
   ┌─────────┐  ┌────────────┐  ┌───────────┐  ┌──────────┐  ┌────────────┐
   │ storage │  │ PK index   │  │ secondary │  │ sorted   │  │ aggregates │
   │(records:│  │(dict:      │  │ indexes   │  │ index    │  │(Counter,   │
   │ list of │  │ pk→record) │  │(defaultdict│ │(bisect on│  │ heapq for  │
   │ dicts)  │  │  O(1)      │  │ val→{pks}) │  │ sorted   │  │ top-K)     │
   │         │  │            │  │  O(1) eq   │  │ keys)    │  │            │
   └─────────┘  └────────────┘  └───────────┘  └──────────┘  └────────────┘
        │                                                            │
        ▼                                                            ▼
   JSON persist                                              set algebra for
                                                             AND/OR/NOT filters
```

### Folder structure

```
pydb/
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/pydb/
│   ├── __init__.py
│   ├── table.py         # storage + CRUD, keeps indexes consistent
│   ├── index.py         # hash index (dict), set index (defaultdict), sorted index (bisect)
│   ├── query.py         # query builder + planner (chooses index)
│   ├── aggregate.py     # count/group-by/top-K
│   ├── persist.py       # JSON save/load
│   └── engine.py        # Database: tables registry, API
├── tests/
│   ├── test_index.py
│   ├── test_query.py
│   ├── test_crud.py
│   └── test_aggregate.py
└── benchmarks/
    └── bench.py         # prove O(1)/O(log n) vs naive O(n) scans
```

### Implementation plan / milestones

- **M1 (day 1–2):** `Table` storage (dict pk→record) + insert/get/delete; PK index O(1). Tests.
- **M2 (day 3):** secondary equality indexes (defaultdict val→set of pks); keep consistent on CRUD.
- **M3 (day 4):** query builder `.where(...)` combining predicates via set algebra (intersection/union/difference).
- **M4 (day 5):** sorted index with bisect for range queries (`.where_between`).
- **M5 (day 6):** aggregations — group-by (defaultdict), count (Counter), top-K (heapq), order_by/limit.
- **M6 (day 7):** JSON persistence (save/load with index rebuild).
- **M7 (day 8–9):** benchmarks proving indexed vs full-scan complexity; tests ≥85%; mypy strict; docs.
- **M8 (day 10):** README with query examples, a data-loading demo, and a complexity table for every operation.

### Best practices to enforce
- Every public method's docstring states its complexity.
- Indexes are kept consistent on every mutation (insert/update/delete) — test this invariant hard.
- Choose the container per index type (dict for equality-unique, defaultdict(set) for equality-multi, bisect list for range).
- Separate storage / indexing / query-planning / aggregation into modules.
- Benchmarks *prove* the complexity claims, not just assert them.

### Testing strategy
- Index consistency: after random CRUD sequences, every index matches a brute-force recomputation.
- Query correctness: compare indexed query results to a naive full-scan filter (property-based, Module 11 hypothesis).
- Range queries: boundary conditions (inclusive/exclusive).
- Aggregations: group-by/top-K against hand-computed expectations.
- Persistence round-trip: save → load → identical query results.

### Deployment
- Package + install; a REPL demo (`pydb.demo`) loads sample data.
- Optional: expose via FastAPI (bridges to production project #2 and Module 23).

### Interview questions this project prepares you for
- "Design an in-memory index for fast lookups." (Your dict/defaultdict indexes.)
- "How do you make a filter query O(1) instead of O(n)?" (Secondary index + set algebra.)
- "How would you support range queries?" (Sorted index + bisect.)
- "How do you compute top-K efficiently?" (heapq.)
- "What's the complexity of each operation?" (You documented them all.)

### Possible improvements (stretch)
- Composite/multi-column indexes.
- A tiny SQL-like parser (bridges Module 03 parsing).
- Transactions with rollback (snapshot copies).
- LRU query cache (bridges cache projects).
- Swap dict indexes for B-trees; discuss on-disk vs in-memory.
- Concurrency (bridges Module 08).

---

## How to treat these
- Beginner/Intermediate: 30–120 min; each cements one container choice.
- Advanced/Production: 1–4 days; the from-scratch HashMap and median-stream are strong interview talking points.
- **Capstone: ~2 weeks.** PyDB is the definitive Module-04 portfolio piece: it forces you to justify *every* container by complexity, exactly the reasoning top interviewers test.
