# Best Practices — File Handling

Safe, portable, scalable I/O. Four habits underpin all of it: **`with` + explicit UTF-8 + stream large data + never trust untrusted formats.**

---

## 1. Always use `with` for files

Guarantees flush + close on every path (success, exception, early return). Never manage a file's lifetime manually in real code. Use `contextlib.ExitStack` for a dynamic number of files (Module 06).

## 2. Always specify `encoding="utf-8"`

Don't rely on the platform default. Be explicit for text I/O; use binary mode for non-text. This eliminates the most common cross-platform I/O bug. Use `errors="replace"` only when you deliberately tolerate malformed input.

## 3. Use `pathlib`, not string paths or `os.path`

`Path(a) / b`, `.suffix`, `.stem`, `.parent`, `.glob`, `.read_text`, `.mkdir(parents=True, exist_ok=True)`. Cross-platform, readable, less error-prone. Anchor relative paths to the script/package (`Path(__file__).parent / ...`) or take them as config/arguments — never depend on the current working directory.

## 4. Stream large files; don't load them

Iterate line-by-line or read in chunks; build pipelines with generators (Module 03) for O(1) memory. Reserve `read()`/`readlines()` for files you *know* are small. This is the difference between scaling and OOMing.

## 5. Use the right library per format

- **CSV** → `csv` (streaming, dependency-free) or pandas (analysis). Always `newline=""`.
- **JSON** → `json`. Convert non-serializable types with `default=`.
- **YAML** → `pyyaml` with `safe_load`/`safe_dump`.
- **XML** → `ElementTree`; `defusedxml` for untrusted input.
- **Parquet** → `pyarrow`/pandas for large analytical data.
- **Excel** → pandas/`openpyxl` for hand-offs (convert to CSV/Parquet for pipelines).
Never hand-roll a parser (splitting on commas, regex-ing JSON) — the libraries handle the edge cases.

## 6. Never load untrusted pickle/yaml/xml

- **Pickle**: only `load` data you created. For interchange use JSON; for ML weights prefer safetensors.
- **YAML**: `safe_load` only.
- **XML**: `defusedxml` for anything external.
These are code-execution / DoS vectors, not just parsing choices.

## 7. Choose formats deliberately

- Human-edited config → **YAML/JSON/TOML**.
- API/interchange → **JSON**.
- Large analytical datasets → **Parquet** (columnar, compressed, typed).
- Small/portable tabular → **CSV**.
- Your own trusted Python objects → **pickle** (or JSON if possible).
Document the choice; converting later is costly at scale.

## 8. Handle I/O errors explicitly

Wrap file operations in try/except (Module 06). Distinguish "missing" (`FileNotFoundError` → maybe default) from "corrupt" (`JSONDecodeError`/parse errors → report + chain with `from e`). Give actionable messages including the path.

## 9. Write atomically for important outputs

To avoid a half-written file on crash, write to a temp file then rename (rename is atomic on the same filesystem):
```python
import os, tempfile
from pathlib import Path
def atomic_write_text(path: Path, text: str):
    tmp = path.with_suffix(path.suffix + ".tmp")
    tmp.write_text(text, encoding="utf-8")
    os.replace(tmp, path)     # atomic swap
```

## 10. Validate and convert data at the boundary

Parsed data (CSV/JSON) is untyped/loosely-typed. Convert and validate at the point of reading — into dataclasses or pydantic models (Module 08) — so the rest of your code works with clean, typed objects. CSV values are strings; JSON numbers may be int or float; don't propagate raw parsed dicts everywhere.

## 11. Be mindful of newlines and BOMs

`newline=""` for csv. For files that may carry a BOM, `encoding="utf-8-sig"` strips it. Normalize line endings if a downstream tool is picky. Write text with `\n` and let the text layer translate if needed.

## 12. Compress and stream large data together

Read/write compressed files as streams (`gzip.open(..., "rt")`) so you never hold the decompressed whole in memory. For datasets, prefer compressed columnar (Parquet) over compressed CSV. Guard against zip/decompression bombs on untrusted archives (check declared sizes).

---

## Anti-patterns table

| ❌ Anti-pattern | ✅ Do instead |
|-----------------|---------------|
| `open()`/`close()` manually | `with open(...)` |
| no `encoding=` | `encoding="utf-8"` |
| `os.path` + string concat | `pathlib.Path` |
| `f.readlines()` on big files | stream / chunk |
| `pickle.load(untrusted)` | JSON / safetensors |
| `yaml.load` | `yaml.safe_load` |
| `line.split(",")` for CSV | `csv` module (+`newline=""`) |
| CSV without `newline=""` | add it |
| relying on cwd for paths | anchor to `__file__` / config |
| CSV as a big-data pipeline format | Parquet |
| overwriting output non-atomically | temp file + `os.replace` |
| propagating raw parsed dicts | validate into typed models |

## The senior mindset

I/O is a **boundary** — where your clean, typed program meets messy, untrusted, possibly huge external data. Senior engineers treat that boundary with discipline: guaranteed cleanup (`with`), explicit encoding, streaming for scale, defensive parsing (never trust the format or the extension), atomic writes for durability, and validation into typed models so the mess stops at the door. They also pick formats by their properties (columnar Parquet for analytics, JSON for APIs, YAML for humans) rather than habit. Get the boundary right and the rest of the system inherits clean data; get it wrong and corruption, crashes, and security holes leak inward.
