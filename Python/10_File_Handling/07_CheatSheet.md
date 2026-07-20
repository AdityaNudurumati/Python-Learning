# Cheat Sheet — File Handling

---

## The golden rule
```python
with open(path, mode, encoding="utf-8") as f:   # with + explicit encoding, ALWAYS
    ...
```

## Modes
| Mode | Meaning |
|------|---------|
| `r` | read (default), error if missing |
| `w` | write, **TRUNCATES** |
| `a` | append |
| `x` | create, error if exists |
| `r+` | read+write |
| `b` | binary (bytes): `rb`,`wb` |
| `t` | text (str, default) |

## Reading / writing
```python
f.read()  f.read(n)  f.readline()  f.readlines()
for line in f: ...            # ✅ stream, O(1) memory
f.write(s)  f.writelines(lines)
f.seek(pos)  f.tell()  f.flush()
```

## pathlib
```python
from pathlib import Path
p = Path("a") / "b" / "c.txt"
p.suffix  p.stem  p.name  p.parent
p.exists()  p.is_file()  p.is_dir()
p.read_text(encoding="utf-8")  p.write_text(s, encoding="utf-8")
p.read_bytes()  p.write_bytes(b)
p.glob("*.csv")  p.rglob("*.py")
p.mkdir(parents=True, exist_ok=True)
Path(__file__).parent / "data"      # anchor to script, not cwd
```

## CSV
```python
import csv
with open("f.csv", newline="", encoding="utf-8") as f:   # newline="" REQUIRED
    for row in csv.reader(f): ...           # row = list of str
    for row in csv.DictReader(f): row["col"]  # dict per row (str values!)
with open("o.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=[...]); w.writeheader(); w.writerows(rows)
# CSV values are ALWAYS strings → convert: int(row["age"])
```

## JSON
```python
import json
json.load(f)   json.loads(s)      # → Python object
json.dump(obj, f, indent=2)   json.dumps(obj, indent=2, ensure_ascii=False, sort_keys=True)
# dict↔object, list↔array, None↔null, True↔true
# non-serializable → default= fn (dates→ISO, set→list)
```

## YAML (pip install pyyaml)
```python
import yaml
yaml.safe_load(f)                  # ✅ never yaml.load()
yaml.safe_dump(obj, f)
```

## XML
```python
import xml.etree.ElementTree as ET
tree = ET.parse("f.xml"); root = tree.getroot()
root.findall("tag")  el.get("attr")  el.find("child").text
# untrusted input → defusedxml
```

## Pickle (⚠️ trusted only)
```python
import pickle
with open("o.pkl", "wb") as f: pickle.dump(obj, f)
with open("o.pkl", "rb") as f: obj = pickle.load(f)   # NEVER on untrusted data
```

## Parquet / Excel (pip install pyarrow openpyxl)
```python
import pandas as pd
df.to_parquet("f.parquet");  pd.read_parquet("f.parquet", columns=["a"])  # columnar!
df.to_excel("f.xlsx", index=False);  pd.read_excel("f.xlsx")
```

## Binary + struct
```python
import struct
struct.pack("<if", 42, 3.14)       # → bytes  (< little-endian, i int, f float)
struct.unpack("<if", data)          # → (42, 3.14)
```

## Compression
```python
import gzip, zipfile, tarfile
with gzip.open("f.gz", "rt", encoding="utf-8") as f: ...   # transparent text
with zipfile.ZipFile("a.zip", "w", zipfile.ZIP_DEFLATED) as z: z.write("f")
with tarfile.open("b.tar.gz", "w:gz") as t: t.add("dir/")
```

## Streaming (O(1) memory)
```python
def lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f: yield line.rstrip("\n")
def chunks(path, n=1<<20):
    with open(path, "rb") as f:
        while c := f.read(n): yield c
```

## Format choice
```
human config → YAML/JSON      API/interchange → JSON
big analytics → Parquet       small tabular → CSV
own objects → pickle(trusted) legacy/docs → XML
```

## Gotchas
- `w` truncates; use `a` to append.
- no `encoding=` → platform default → bugs. Always UTF-8.
- CSV needs `newline=""`; values are strings.
- never `pickle.load` / `yaml.load` untrusted data.
- `readlines()` on big files = OOM → stream.
- text mode = str, binary = bytes (don't mix).
- relative paths depend on cwd → anchor to `__file__`.

## 30-second interview answer — "how do you process a file too big for memory?"
> "Stream it. File objects are lazy iterators, so `for line in f:` reads one line at a time, keeping memory flat regardless of file size — I build a generator pipeline (filter/transform) around it. For binary, I read in fixed-size chunks with a walrus loop. For structured big data I'd use a columnar format like Parquet and read only the needed columns, or process in batches. The key is never calling `read()`/`readlines()` on the whole thing — that's O(file size) memory; streaming is O(1)."
