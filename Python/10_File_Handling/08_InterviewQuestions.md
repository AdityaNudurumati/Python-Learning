# Interview Questions — File Handling

🟢 easy · 🟡 medium · 🔴 hard.

---

## Conceptual

**🟢 Q1. Why use `with open(...)` instead of `open()`/`close()`?**
> `with` guarantees the file is flushed and closed on every exit path — normal completion, exceptions, early returns — via the context manager protocol. Manual `close()` is skipped if code between open and close raises, leaking the OS file descriptor and possibly losing buffered writes.

**🟢 Q2. Why should you always pass `encoding="utf-8"`?**
> Text is bytes plus an encoding. Without an explicit encoding, Python uses a platform-dependent default (e.g., cp1252 on Windows), so the same code produces different results or `UnicodeDecodeError` on different machines. UTF-8 is the portable, web/Linux-standard choice.

**🟡 Q3. Difference between text mode and binary mode?**
> Text mode (`"r"`/`"w"`) returns/accepts `str` and applies an encoding (decode on read, encode on write) plus newline translation. Binary mode (`"rb"`/`"wb"`) returns/accepts raw `bytes` with no encoding — used for images, pickles, Parquet, and anything non-text.

**🟡 Q4. How do you process a file that's larger than RAM?**
> Stream it: iterate the file object (`for line in f:`) which reads one line at a time (O(1) memory), or read fixed-size chunks in binary. Build a generator pipeline for transforms. Never call `read()`/`readlines()` on it (O(file size) memory). For big structured data, use a columnar format (Parquet) and read only needed columns/batches.

**🟡 Q5. Why is `newline=""` required with the csv module?**
> The csv module handles newlines itself (quoted fields may contain `\r\n`). If the text layer also translates newlines, you get extra blank lines on some platforms. `newline=""` disables the text layer's translation so csv controls it.

**🟡 Q6. Why is unpickling untrusted data dangerous?**
> The pickle format is a stack language the unpickler *executes*; opcodes can import modules and call functions (`__reduce__`), so a malicious pickle can run arbitrary code on load. Never unpickle data you didn't create. Use JSON for interchange, safetensors for ML weights.

**🟡 Q7. CSV vs JSON vs Parquet — when each?**
> CSV: simple, human-readable, row-oriented tabular data; universal but untyped and large. JSON: nested/structured data, APIs, configs; human-readable, typed-ish. Parquet: large analytical datasets — columnar, compressed, typed, enabling column pruning and fast queries. Use CSV for small/portable tabular, JSON for APIs/nested, Parquet for big data you analyze repeatedly.

**🟡 Q8. What's the difference between CSV and Parquet's storage layout?**
> CSV is row-oriented text: to read one column you scan every row. Parquet is columnar and compressed: each column is stored contiguously, so reading 2 of 100 columns touches ~2% of the data, and same-typed columns compress far better. That's why Parquet is fast for analytics.

**🟢 Q9. What types does JSON support, and what doesn't round-trip?**
> JSON supports objects (dict), arrays (list), strings, numbers, booleans, and null. It does *not* natively support tuples (become lists), sets, dates/datetimes, or bytes — you must convert them (e.g., dates to ISO strings) or supply a custom encoder.

**🟡 Q10. What is `pathlib` and why prefer it?**
> An object-oriented, cross-platform path API. `Path(a) / b` joins correctly on any OS; `.suffix`, `.stem`, `.parent`, `.glob`, `.read_text` replace fiddly string/`os.path` code. It's more readable and avoids separator bugs.

**🔴 Q11. What is buffering, and when might writes be lost?**
> File writes accumulate in an in-memory buffer and flush in bulk (fewer expensive OS calls). If the program crashes before flush/close, buffered data is lost. `with`/`close()` flush automatically; `f.flush()` pushes to the OS; `os.fsync()` forces the OS to write to physical disk for durability.

**🟡 Q12. How do you handle a file that might be missing or malformed?**
> try/except: catch `FileNotFoundError` (fall back to a default/create it) separately from parse errors like `json.JSONDecodeError` (report the corrupt file, chain with `from e`). Give an actionable message including the path.

**🟡 Q13. What's the security concern with `yaml.load` and XML?**
> `yaml.load` can instantiate arbitrary Python objects (code execution) — use `yaml.safe_load`. Stdlib XML parsers are vulnerable to entity-expansion DoS ("billion laughs") on untrusted input — use `defusedxml`.

---

## Coding

**🟡 Q14. Stream a large log file and count lines containing "ERROR".**
```python
def count_errors(path):
    with open(path, encoding="utf-8") as f:
        return sum(1 for line in f if "ERROR" in line)
```

**🟡 Q15. Convert a CSV to JSON.**
```python
import csv, json
def csv_to_json(csv_path, json_path):
    with open(csv_path, newline="", encoding="utf-8") as f:
        rows = list(csv.DictReader(f))
    with open(json_path, "w", encoding="utf-8") as f:
        json.dump(rows, f, indent=2)
```

**🟡 Q16. Read a JSON config with a safe default if missing.**
```python
import json
from pathlib import Path
def load_config(path, default):
    p = Path(path)
    if not p.exists():
        return default
    try:
        return json.loads(p.read_text(encoding="utf-8"))
    except json.JSONDecodeError as e:
        raise ValueError(f"corrupt config {path}") from e
```

**🟡 Q17. Merge many CSV files, streaming, into one.**
```python
import csv
def merge_csv(paths, out):
    with open(out, "w", newline="", encoding="utf-8") as fo:
        writer = None
        for path in paths:
            with open(path, newline="", encoding="utf-8") as fi:
                reader = csv.DictReader(fi)
                if writer is None:
                    writer = csv.DictWriter(fo, fieldnames=reader.fieldnames)
                    writer.writeheader()
                writer.writerows(reader)   # streams row by row
```

**🔴 Q18. Write a file atomically (no half-written file on crash).**
```python
import os
from pathlib import Path
def atomic_write(path, text):
    p = Path(path); tmp = p.with_suffix(p.suffix + ".tmp")
    tmp.write_text(text, encoding="utf-8")
    os.replace(tmp, p)     # atomic rename
```

---

## Rapid-fire

| Q | A |
|---|---|
| always wrap files in | `with` |
| default encoding to use | utf-8 |
| `w` mode does what | truncates |
| append mode | `a` |
| binary mode gives | bytes |
| stream a big file | `for line in f:` |
| csv needs | `newline=""` |
| csv values are | strings |
| never load untrusted | pickle / yaml.load |
| yaml safe function | `safe_load` |
| columnar big-data format | Parquet |
| modern path API | pathlib |
| force write to disk | `os.fsync` |
| huge random-access file | mmap |

---

## Practice protocol
Drill Q1 (with), Q2 (encoding), Q4 (streaming), Q6 (pickle security), Q7/Q8 (CSV vs Parquet). Be able to *write* Q14 (streaming filter) and Q15 (format conversion) instantly — data-engineering/ML interviews frequently ask you to parse/convert/stream a file live.
