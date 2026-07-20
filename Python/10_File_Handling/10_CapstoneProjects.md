# Projects & Capstones — File Handling

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Each drills a format or the streaming mindset.

---

## 10 Beginner projects

1. **Word/line/char counter** — a `wc` clone.
2. **Log appender** — timestamped entries.
3. **CSV viewer** — pretty-print a CSV as a table.
4. **JSON pretty-printer** — reformat/validate JSON.
5. **YAML↔JSON converter** — both directions.
6. **File organizer** — sort files into folders by extension (pathlib).
7. **Duplicate finder** — by content hash.
8. **gzip tool** — compress/decompress files.
9. **Binary hex dumper** — print bytes as hex.
10. **Config reader** — load JSON/YAML config into a dict.

## 10 Intermediate projects

1. **Universal format converter** — CSV/JSON/YAML any-to-any.
2. **Streaming log analyzer** — counts/aggregates from big logs.
3. **CSV cleaner** — validate/convert types, report bad rows.
4. **Parquet benchmark** — CSV vs Parquet size/speed.
5. **Atomic config updater** — safe read-modify-write.
6. **Dataset splitter** — split a big CSV into train/test files (streaming).
7. **Zip/tar bundler** — archive + extract with a manifest.
8. **Excel report generator** — build a formatted `.xlsx`.
9. **Binary protocol codec** — struct-based encode/decode.
10. **Layered config system** — defaults → file → env, typed.

## 5 Advanced projects

1. **ETL pipeline** — CSV → clean/validate → Parquet, with error reporting.
2. **Large-file dedup/sort** — external sort for files bigger than RAM.
3. **Multi-format data loader** — extension dispatch + common typed output.
4. **Streaming aggregator** — group-by/aggregate over a huge file in one pass.
5. **Chunked file hasher/uploader** — stream a multi-GB file (hash + simulated chunked upload).

## 3 Production-level projects

1. **`dataload` — a data-loading library** (packaged, typed, tested): load CSV/JSON/YAML/Parquet/Excel into typed models; streaming APIs; ≥90% coverage.
2. **`safeio` — safe I/O utilities**: atomic writes, safe (non-executing) config loaders, encoding-robust readers, decompression-bomb guards.
3. **`streampipe` — a streaming ETL framework** (CLI + API): read→transform→write pipelines over large files with constant memory and per-record error isolation (bridges Module 06).

---

## 🏆 ENTERPRISE CAPSTONE — "DataForge: A Universal Data Converter & Streaming ETL Tool"

Build a professional CLI + library that reads, converts, validates, and streams between **all** the major data formats — the tool a data engineer reaches for daily. It exercises every Module-10 concept: modes/encodings, `pathlib`, CSV/JSON/XML/YAML/Parquet/Excel, compression, binary, streaming for scale, format-choice reasoning, and I/O safety.

### Requirements

**Functional**
- **Convert** between formats: `dataforge convert input.csv output.parquet` — supports CSV, JSON, JSONL, YAML, XML, Parquet, Excel (any sensible pair), inferred from extensions or flags.
- **Stream** large inputs: constant memory regardless of file size (row/record streaming; chunked for binary). Report progress.
- **Validate & clean**: apply a schema (types, required fields); coerce types; route bad records to a rejects file with reasons (bridges Module 06).
- **Inspect**: `dataforge inspect data.parquet` → schema, row count, column types, sample rows, file size (columnar-aware for Parquet).
- **Compress/decompress**: transparent gzip/zip/tar support (read `.csv.gz` directly).
- **Safe by default**: never execute untrusted content — `yaml.safe_load`, `defusedxml`, no arbitrary pickle loading; **atomic writes** for outputs; explicit UTF-8; decompression-bomb guard.
- CLI + a Python API (`dataforge.convert(src, dst, schema=...)`).

**Non-functional**
- stdlib + `pyyaml`, `pyarrow`/pandas, `openpyxl`, `defusedxml`.
- Fully type-hinted; `mypy --strict`, `ruff`, `black` clean.
- ≥85% test coverage.
- Handles files larger than RAM (prove it with a generated big file).

### Architecture diagram

```
   dataforge convert in.csv.gz out.parquet --schema s.yaml
        │
        ▼
   ┌──────────────────────────────────────────────────────────┐
   │                    FORMAT DISPATCHER                       │  (by extension/flag)
   └───────────────┬───────────────────────────┬──────────────┘
                   ▼                             ▼
        ┌─────────────────────┐        ┌─────────────────────┐
        │  READER (streaming) │        │  WRITER (streaming)  │
        │  csv/json/jsonl/    │        │  csv/json/parquet/   │
        │  yaml/xml/parquet/  │        │  excel/...  + atomic │
        │  excel  (+ gzip/zip)│        │  + compression       │
        └──────────┬──────────┘        └──────────▲───────────┘
                   ▼                              │
        ┌─────────────────────────────────────────────────────┐
        │  RECORD PIPELINE: validate → coerce types → clean    │
        │        valid ─────────────────────────────────▶ write │
        │        invalid ──▶ REJECTS file (record + reason)      │
        └─────────────────────────────────────────────────────┘
```

### Folder structure

```
dataforge/
├── pyproject.toml
├── README.md · LICENSE · CHANGELOG.md · .gitignore · .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/dataforge/
│   ├── __init__.py
│   ├── cli.py
│   ├── dispatch.py       # extension → reader/writer
│   ├── readers.py        # streaming readers per format (+ compression)
│   ├── writers.py        # streaming writers per format (+ atomic + compression)
│   ├── schema.py         # schema definition, type coercion, validation
│   ├── pipeline.py       # read → validate → write; rejects handling
│   ├── inspect.py        # schema/stats for a file
│   └── safety.py         # safe loaders, bomb guards, atomic write
├── tests/
│   ├── test_readers.py
│   ├── test_writers.py
│   ├── test_schema.py
│   └── test_pipeline.py
├── examples/
│   ├── sample.csv · sample.json · sample.yaml · schema.yaml
│   └── big_generator.py  # makes a >RAM test file
└── docs/
```

### Implementation plan / milestones

- **M1 (day 1–2):** streaming CSV + JSON/JSONL readers/writers (`with`, UTF-8, `newline=""`); the `convert` CLI for those pairs.
- **M2 (day 3):** add YAML (`safe_load`) + XML (`defusedxml`) readers/writers.
- **M3 (day 4):** Parquet + Excel via pyarrow/pandas; columnar-aware `inspect`.
- **M4 (day 5):** transparent compression (read `.csv.gz`, write compressed) + bomb guard.
- **M5 (day 6):** `schema.py` — types/required/coercion; `pipeline.py` — validate→coerce→write with a rejects file.
- **M6 (day 7):** `safety.py` — atomic writes, safe loaders; ensure streaming end-to-end (test with `big_generator.py`).
- **M7 (day 8–9):** tests ≥85% (incl. a >RAM file staying flat in memory), mypy strict, docs, README with conversion examples.

### Best practices to enforce
- **Stream everywhere** — no reader/writer may load a whole file; prove constant memory on the big test file.
- **Safe by default** — `safe_load`, `defusedxml`, no untrusted pickle; atomic writes; explicit UTF-8.
- **Separate** read / validate / write stages (each testable in isolation).
- **Per-record error isolation** — one bad row doesn't abort the job; it goes to rejects with a reason (bridges Module 06).
- **Format choice documented** — the tool nudges toward Parquet for large data.

### Testing strategy
- Round-trip: convert A→B→A for each format pair; assert data equality.
- Streaming: run on a file larger than a set memory cap; assert peak memory stays bounded (`tracemalloc`).
- Schema: valid/invalid records → correct coercion + rejects with reasons.
- Compression: read `.gz`/`.zip` transparently; bomb guard triggers on a crafted archive.
- Safety: malicious YAML/XML doesn't execute/expand (uses safe loaders).
- CLI: `convert`/`inspect` exit codes and outputs.

### Deployment
- Package + install; `dataforge convert ...` / `dataforge inspect ...` work as console commands.
- Optional: a FastAPI service wrapping `convert` (bridges Module 23); Docker image.

### Interview questions this project prepares you for
- "Convert this CSV to JSON/Parquet." (Your converter.)
- "How do you process a file bigger than RAM?" (Your streaming design.)
- "CSV vs Parquet — when and why?" (Your inspect + format reasoning.)
- "How do you safely load config/data?" (safe_load, defusedxml, no pickle.)
- "How do you avoid a half-written output on crash?" (Atomic writes.)

### Possible improvements (stretch)
- Schema inference from data.
- Parallel conversion (Module 08 process pool).
- Cloud storage backends (S3/GCS).
- Streaming joins/aggregations.
- A plugin system for custom formats (bridges Module 07 entry points).
- Progress bars + rich CLI output.

---

## How to treat these
- Beginner/Intermediate: 30–120 min; each cements a format or streaming.
- Advanced/Production: 1–5 days; a streaming ETL tool is genuinely useful and resume-worthy.
- **Capstone: ~2 weeks.** DataForge is the definitive Module-10 artifact — a real data-engineering tool that proves you can handle every format, stream at scale, and treat I/O as a safe, validated boundary. Directly relevant to data/ML-engineer roles.
