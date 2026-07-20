# Theory — File Handling

I/O is how programs meet the real world. The recurring themes: **always use `with`** (guaranteed cleanup), **always specify encoding** (avoid `UnicodeDecodeError`), and **stream** when data is large (O(1) memory). Then it's about knowing each format's shape and trade-offs.

---

## 1. `open()` — modes and the basics

**Definition.** `open(path, mode, encoding=...)` returns a **file object** you read from / write to. It's the gateway to all file I/O.

```python
with open("data.txt", "r", encoding="utf-8") as f:   # ALWAYS use with + encoding
    content = f.read()
```

### File modes
| Mode | Meaning |
|------|---------|
| `"r"` | read (default); error if missing |
| `"w"` | write; **truncates** (erases) existing content |
| `"a"` | append; writes at end, creates if missing |
| `"x"` | exclusive create; error if the file exists |
| `"r+"` | read + write (no truncate) |
| `"b"` | binary (combine: `"rb"`, `"wb"`) — bytes, no encoding |
| `"t"` | text (default) — str, decoded via encoding |

```
   "w"  ──▶ ⚠️ erases the file first
   "a"  ──▶ adds to the end
   "x"  ──▶ safe create (won't clobber)
   "b"  ──▶ raw bytes (images, pickles, parquet)
```

### Reading and writing text
```python
f.read()            # whole file as one string (careful with large files!)
f.read(1024)        # up to 1024 chars/bytes
f.readline()        # one line
f.readlines()       # list of all lines (loads everything)
for line in f: ...  # ✅ stream line by line — O(1) memory
f.write("text")     # write a string (no newline added)
f.writelines(lines) # write an iterable of strings
```

---

## 2. Why `with` is non-negotiable

A file object holds an OS **file descriptor** — a finite, real resource. If you don't close it, you leak descriptors (eventually "too many open files") and buffered writes may not flush to disk.

```python
# ❌ leaks on error, may not flush
f = open("x"); data = f.read(); f.close()
# ✅ guaranteed close + flush, even on exception
with open("x", encoding="utf-8") as f:
    data = f.read()
```
`with` invokes the file's `__enter__`/`__exit__` (Module 06) — the file is closed and flushed no matter what. **Never** manage files without `with` in real code.

---

## 3. Encodings — the #1 file bug

**Text is bytes + an encoding.** Reading bytes as text requires knowing the encoding; guessing wrong gives garbled text or `UnicodeDecodeError`.

- **Always pass `encoding="utf-8"`** explicitly. The default encoding is platform-dependent (Windows historically cp1252) — a classic "works on my machine" bug. (Python 3.15+ is moving the default to UTF-8, but be explicit now.)
- **Binary mode (`"rb"`/`"wb"`) has no encoding** — you get raw `bytes`. Use it for images, pickles, parquet, anything non-text.

```python
with open("data.txt", encoding="utf-8") as f:      # ✅ explicit
    text = f.read()
with open("img.png", "rb") as f:                    # ✅ binary → bytes
    raw = f.read()
```

```
   TEXT MODE:    bytes on disk ──decode(encoding)──▶ str in memory
   BINARY MODE:  bytes on disk ──────────────────────▶ bytes in memory
```
`str.encode("utf-8")` → bytes; `bytes.decode("utf-8")` → str. Errors handling: `encoding="utf-8", errors="replace"` (or `"ignore"`, `"strict"` default).

---

## 4. `pathlib` — modern path handling

**Definition.** `pathlib.Path` is an object-oriented, cross-platform way to handle filesystem paths — replacing string manipulation and most of `os.path`.

```python
from pathlib import Path

p = Path("data") / "raw" / "file.csv"     # / operator joins paths (cross-platform)
p.exists()                                  # bool
p.is_file()  p.is_dir()
p.suffix                                    # '.csv'
p.stem                                      # 'file'
p.name                                      # 'file.csv'
p.parent                                    # Path('data/raw')
p.read_text(encoding="utf-8")               # read whole file (convenience)
p.write_text("hello", encoding="utf-8")     # write whole file
p.read_bytes()  p.write_bytes(b"...")
list(p.parent.glob("*.csv"))                # find files by pattern
Path("out").mkdir(parents=True, exist_ok=True)   # create dirs
```
Prefer `pathlib` over `os.path` and string concatenation: it's readable, cross-platform (handles `/` vs `\`), and less error-prone.

---

## 5. CSV — tabular text

**Definition.** CSV (comma-separated values) is the universal tabular text format. Python's `csv` module handles the tricky parts (quoting, commas inside fields, escaping) — never split on commas manually.

```python
import csv

# read rows as lists
with open("data.csv", newline="", encoding="utf-8") as f:
    for row in csv.reader(f):
        print(row)                          # ['name', 'age', ...]

# read rows as dicts (uses the header row) — usually what you want
with open("data.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["name"], row["age"])

# write
with open("out.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerow({"name": "Ada", "age": 36})
```
- Pass **`newline=""`** to `open` for CSV (lets the csv module handle line endings correctly — a required idiom).
- `csv` streams row by row → handles huge files in constant memory.
- For analysis, **pandas** `read_csv`/`to_csv` (Module 14) is higher-level; `csv` is dependency-free and streaming-friendly.

---

## 6. JSON — the web/config lingua franca

**Definition.** JSON (JavaScript Object Notation) is the dominant format for APIs, configs, and structured data. It maps cleanly to Python dicts/lists/str/int/float/bool/None.

```python
import json

# parse
with open("config.json", encoding="utf-8") as f:
    data = json.load(f)            # file → Python object
data = json.loads('{"a": 1}')       # string → Python object

# serialize
with open("out.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)   # Python object → file (pretty)
text = json.dumps(data, indent=2)   # Python object → string
```
| Python | JSON |
|--------|------|
| dict | object |
| list/tuple | array |
| str | string |
| int/float | number |
| True/False | true/false |
| None | null |

- Only these types are JSON-serializable; for others pass a `default=` function or use a custom encoder.
- `json.dumps(data, ensure_ascii=False)` to keep Unicode readable; `sort_keys=True` for stable output.
- JSON keys are always strings; sets, tuples-as-distinct-from-lists, and dates don't round-trip natively.

---

## 7. XML — structured markup

**Definition.** XML is a verbose, hierarchical markup format (legacy enterprise systems, RSS, config, document formats). Parse with the stdlib `xml.etree.ElementTree`.

```python
import xml.etree.ElementTree as ET

tree = ET.parse("data.xml")
root = tree.getroot()
for child in root.findall("item"):
    print(child.get("id"), child.find("name").text)
# build:
root = ET.Element("root")
ET.SubElement(root, "item", id="1").text = "hi"
ET.ElementTree(root).write("out.xml", encoding="utf-8", xml_declaration=True)
```
> **Security:** the stdlib XML parsers are vulnerable to entity-expansion attacks ("billion laughs") on untrusted input — use `defusedxml` for untrusted XML. JSON has largely replaced XML for new APIs.

---

## 8. YAML — human-friendly config

**Definition.** YAML is a human-readable config format (indentation-based), common for CI configs, Kubernetes, ML experiment configs. Not in the stdlib — use `pyyaml`.

```python
import yaml   # pip install pyyaml

with open("config.yaml", encoding="utf-8") as f:
    config = yaml.safe_load(f)      # ✅ safe_load — file → dict
yaml.safe_dump(config, open("out.yaml", "w"))
```
> **Always `safe_load`, never `load`** on untrusted YAML — plain `load` can instantiate arbitrary Python objects (code execution). (Same class of risk as pickle.)

---

## 9. Pickle — Python object serialization (⚠️ dangerous)

**Definition.** `pickle` serializes almost *any* Python object to bytes and back — used for caching, checkpoints, and (historically) ML models. It's Python-specific and binary.

```python
import pickle
with open("obj.pkl", "wb") as f:      # binary mode!
    pickle.dump(my_object, f)
with open("obj.pkl", "rb") as f:
    obj = pickle.load(f)
```

> **⚠️ SECURITY:** **Never unpickle data from an untrusted source.** Unpickling can execute arbitrary code (`__reduce__` runs on load). A malicious pickle can run any command on your machine. This is a real, common vulnerability (many ML model files are pickles — treat downloaded ones with caution). For untrusted data interchange, use **JSON**. Pickle is for *your own* trusted, local data only.

- Not portable across major Python versions / not human-readable.
- Modern ML prefers **safetensors** (safe) over pickle for weights.

---

## 10. Parquet — columnar, for data at scale

**Definition.** Parquet is a **columnar**, compressed, binary format — the standard for analytics/big data. It stores data by column (not row), enabling column pruning, great compression, and fast analytical queries.

```python
import pyarrow.parquet as pq       # or via pandas
import pandas as pd
df.to_parquet("data.parquet")      # write (pandas + pyarrow)
df = pd.read_parquet("data.parquet")
# read only some columns — Parquet reads just those columns from disk:
df = pd.read_parquet("data.parquet", columns=["price", "qty"])
```
- **Columnar** → reading 2 of 100 columns reads ~2% of the data. Huge win for analytics.
- Typed, compressed, splittable → the default for data lakes, Spark, and ML datasets.
- **CSV vs Parquet**: CSV is human-readable, universal, row-oriented, uncompressed (big, slow). Parquet is binary, compressed, columnar, typed (small, fast) — use it for large datasets you'll analyze repeatedly.

---

## 11. Excel — spreadsheets

Read/write `.xlsx` with `openpyxl` (or pandas `read_excel`/`to_excel`). Common for business data hand-offs.
```python
import pandas as pd
df = pd.read_excel("book.xlsx", sheet_name="Sheet1")
df.to_excel("out.xlsx", index=False)
```
Excel is convenient for humans but a poor data-interchange format (types are fuzzy, size-limited) — convert to CSV/Parquet for pipelines.

---

## 12. Binary files and `struct`

For raw bytes and fixed binary layouts (network protocols, file headers, legacy formats), use binary mode + the `struct` module to pack/unpack C-style records.
```python
import struct
packed = struct.pack("<if", 42, 3.14)      # little-endian int + float → bytes
n, x = struct.unpack("<if", packed)         # bytes → (42, 3.14)
```
Format chars: `i` int, `f` float, `d` double, `s` bytes, `<`/`>` endianness. Essential for reading binary formats byte-accurately.

---

## 13. Compression

The stdlib handles the common compressed formats:
```python
import gzip, zipfile, tarfile

# gzip a single file (transparent text over gzip)
with gzip.open("data.txt.gz", "wt", encoding="utf-8") as f:
    f.write("lots of text")
with gzip.open("data.txt.gz", "rt", encoding="utf-8") as f:
    text = f.read()

# zip archive (multiple files)
with zipfile.ZipFile("archive.zip", "w", zipfile.ZIP_DEFLATED) as z:
    z.write("data.txt")
    z.writestr("inline.txt", "content")

# tar (common for datasets/models)
with tarfile.open("bundle.tar.gz", "w:gz") as tar:
    tar.add("folder/")
```
Compressed files can be read/written as streams — you don't decompress the whole thing into memory. (Beware "zip bombs" from untrusted archives — check sizes.)

---

## 14. Streaming large files (the O(1)-memory mindset)

The single most important scaling skill: **process data incrementally**, never load a huge file entirely.

```python
# ❌ loads the whole file — crashes on a 10GB file
with open("huge.log", encoding="utf-8") as f:
    lines = f.readlines()

# ✅ streams line by line — O(1) memory regardless of file size
def error_lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:                 # file objects are lazy iterators
            if "ERROR" in line:
                yield line.rstrip("\n")  # a generator (Module 03)

# chunked binary read
def chunks(path, size=1 << 20):        # 1 MB chunks
    with open(path, "rb") as f:
        while chunk := f.read(size):
            yield chunk
```
File objects are **lazy iterators** — `for line in f` reads one line at a time. Combine with generators (Module 03) to build memory-flat pipelines. This is how you process datasets larger than RAM. For structured big data, use CSV streaming or Parquet's chunked/columnar reads.

---

## 15. Choosing the right format

| Format | Human? | Size | Speed | Use for |
|--------|--------|------|-------|---------|
| Text | ✅ | large | — | logs, notes, source |
| CSV | ✅ | large | ok | tabular interchange, small/medium data |
| JSON | ✅ | med | ok | APIs, configs, nested data |
| YAML | ✅✅ | med | slow | human-edited config |
| XML | ⚠️ | large | slow | legacy/enterprise, documents |
| Pickle | ❌ | small | fast | *trusted* Python objects only |
| Parquet | ❌ | small | fast | large analytical datasets, ML |
| Excel | ✅ | med | slow | business hand-offs |

Rules of thumb: **human-edited config → YAML/JSON; API data → JSON; large datasets → Parquet; small tabular → CSV; your own Python objects → Pickle (trusted only) or JSON.**

---

## Summary

- **Always** `with open(..., encoding="utf-8")` — guaranteed cleanup + no encoding surprises.
- **Modes**: `r/w/a/x`, add `b` for binary (bytes, no encoding), `t` for text (str, decoded).
- Text = bytes + encoding; **be explicit about UTF-8**; binary mode gives raw bytes.
- Use **`pathlib`** for paths (`/`, `.suffix`, `.glob`, `read_text`).
- **CSV** (`csv`, `newline=""`, DictReader/Writer, streams), **JSON** (`json`, dict↔object), **XML** (`ElementTree`, use `defusedxml` for untrusted), **YAML** (`safe_load` only).
- **Pickle**: powerful but **never unpickle untrusted data** (code execution); JSON for interchange, safetensors for ML weights.
- **Parquet** (columnar, compressed, typed) for large analytical data; **CSV** for human/portable.
- **`struct`** for binary layouts; **gzip/zipfile/tarfile** for compression (streamable).
- **Stream** large files with lazy iteration/generators → O(1) memory.

## Revision notes

1. `with open(..., encoding="utf-8")` always; `w` truncates, `a` appends, `b`=bytes.
2. Explicit UTF-8; binary mode = raw bytes, no encoding.
3. `pathlib.Path`: `/`, `.suffix/.stem/.name/.parent`, `.read_text`, `.glob`, `.mkdir`.
4. CSV → `csv` + `newline=""`, DictReader/DictWriter; JSON → `json.load/dump`.
5. YAML `safe_load` only; XML untrusted → `defusedxml`.
6. Pickle: never load untrusted (RCE); JSON for interchange.
7. Parquet = columnar/compressed for big data; stream large files with generators (O(1) memory).
