# Examples — File Handling

Type each; run them (they create/read real files). Outputs as comments.

---

## 1. Reading & writing text with `with`

```python
# write
with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("line 1\n")
    f.writelines(["line 2\n", "line 3\n"])

# read whole
with open("notes.txt", encoding="utf-8") as f:
    print(f.read())              # line 1 / line 2 / line 3

# read line by line (streaming)
with open("notes.txt", encoding="utf-8") as f:
    for i, line in enumerate(f, 1):
        print(i, line.rstrip())  # 1 line 1 / 2 line 2 / 3 line 3
```

## 2. Modes: append vs truncate

```python
with open("log.txt", "w", encoding="utf-8") as f:
    f.write("first\n")
with open("log.txt", "w", encoding="utf-8") as f:   # ⚠️ truncates!
    f.write("second\n")
print(open("log.txt", encoding="utf-8").read())     # only "second"

with open("log.txt", "a", encoding="utf-8") as f:   # append
    f.write("third\n")
print(open("log.txt", encoding="utf-8").read())     # second / third
```

## 3. Encodings

```python
text = "café — naïve — 日本語"
with open("uni.txt", "w", encoding="utf-8") as f:
    f.write(text)
with open("uni.txt", encoding="utf-8") as f:
    print(f.read())              # café — naïve — 日本語

# str <-> bytes
b = text.encode("utf-8")
print(type(b), len(b))           # <class 'bytes'>  (more bytes than chars)
print(b.decode("utf-8") == text) # True

# tolerate bad bytes
with open("uni.txt", encoding="ascii", errors="replace") as f:
    print(f.read())              # non-ascii replaced with �
```

## 4. pathlib

```python
from pathlib import Path
p = Path("project") / "data" / "file.csv"
print(p)                         # project/data/file.csv (or \ on Windows)
print(p.suffix, p.stem, p.name)  # .csv file file.csv
print(p.parent)                  # project/data

Path("project/data").mkdir(parents=True, exist_ok=True)
(Path("project/data") / "hi.txt").write_text("hello", encoding="utf-8")
print((Path("project/data") / "hi.txt").read_text(encoding="utf-8"))   # hello
print(list(Path("project/data").glob("*.txt")))   # [PosixPath('.../hi.txt')]
```

## 5. CSV (reader / DictReader / DictWriter)

```python
import csv

rows = [{"name": "Ada", "age": 36}, {"name": "Bob", "age": 25}]
with open("people.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["name", "age"])
    w.writeheader()
    w.writerows(rows)

with open("people.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["name"], int(row["age"]))   # Ada 36 / Bob 25  (all values are str!)

with open("people.csv", newline="", encoding="utf-8") as f:
    for row in csv.reader(f):
        print(row)                              # ['name','age'] then data rows
```

## 6. JSON

```python
import json

data = {"model": "gpt", "layers": 12, "active": True, "tags": ["a", "b"], "bias": None}
with open("config.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)

with open("config.json", encoding="utf-8") as f:
    loaded = json.load(f)
print(loaded["layers"], loaded["tags"])   # 12 ['a', 'b']

s = json.dumps(data, indent=2, ensure_ascii=False, sort_keys=True)
print(s)
back = json.loads(s)
print(back == data)                        # True

# non-serializable type → custom default
import datetime
def enc(o):
    if isinstance(o, datetime.datetime): return o.isoformat()
    raise TypeError
print(json.dumps({"t": datetime.datetime(2026, 1, 1)}, default=enc))
```

## 7. XML (ElementTree)

```python
import xml.etree.ElementTree as ET

root = ET.Element("catalog")
book = ET.SubElement(root, "book", id="1")
ET.SubElement(book, "title").text = "Python"
ET.ElementTree(root).write("cat.xml", encoding="utf-8", xml_declaration=True)

tree = ET.parse("cat.xml")
for book in tree.getroot().findall("book"):
    print(book.get("id"), book.find("title").text)   # 1 Python
# For UNTRUSTED xml: use `defusedxml.ElementTree` instead.
```

## 8. YAML

```python
import yaml   # pip install pyyaml

cfg = {"lr": 0.001, "epochs": 10, "layers": [64, 32], "shuffle": True}
with open("cfg.yaml", "w", encoding="utf-8") as f:
    yaml.safe_dump(cfg, f)

with open("cfg.yaml", encoding="utf-8") as f:
    loaded = yaml.safe_load(f)        # ✅ safe_load, never load()
print(loaded["lr"], loaded["layers"])  # 0.001 [64, 32]
```

## 9. Pickle (trusted data only!)

```python
import pickle

obj = {"weights": [1.0, 2.0], "meta": ("v1", 2026)}
with open("obj.pkl", "wb") as f:      # binary!
    pickle.dump(obj, f)
with open("obj.pkl", "rb") as f:
    loaded = pickle.load(f)           # ⚠️ ONLY on data you created/trust
print(loaded == obj)                  # True
# NEVER pickle.load() a file downloaded from the internet — it can run code.
```

## 10. Parquet (columnar)

```python
import pandas as pd   # needs pyarrow: pip install pandas pyarrow

df = pd.DataFrame({"name": ["Ada", "Bob"], "age": [36, 25], "score": [9.1, 7.3]})
df.to_parquet("people.parquet")

full = pd.read_parquet("people.parquet")
print(full)
# read ONLY some columns — Parquet reads just those from disk (columnar win)
subset = pd.read_parquet("people.parquet", columns=["age"])
print(subset)
```

## 11. Excel

```python
import pandas as pd   # needs openpyxl
df = pd.DataFrame({"a": [1, 2], "b": [3, 4]})
df.to_excel("book.xlsx", index=False, sheet_name="Data")
print(pd.read_excel("book.xlsx", sheet_name="Data"))
```

## 12. Binary + struct

```python
import struct

# pack a record: little-endian int + float + 4-byte string
packed = struct.pack("<if4s", 42, 3.14, b"PY!!")
with open("rec.bin", "wb") as f:
    f.write(packed)

with open("rec.bin", "rb") as f:
    n, x, tag = struct.unpack("<if4s", f.read())
print(n, round(x, 2), tag)        # 42 3.14 b'PY!!'
```

## 13. Compression

```python
import gzip, zipfile, tarfile

# gzip transparent text
with gzip.open("data.txt.gz", "wt", encoding="utf-8") as f:
    f.write("compress me\n" * 1000)
with gzip.open("data.txt.gz", "rt", encoding="utf-8") as f:
    print(len(f.readlines()))     # 1000

# zip archive
with zipfile.ZipFile("bundle.zip", "w", zipfile.ZIP_DEFLATED) as z:
    z.writestr("note.txt", "hello from a zip")
with zipfile.ZipFile("bundle.zip") as z:
    print(z.namelist())           # ['note.txt']
    print(z.read("note.txt").decode())   # hello from a zip
```

## 14. Streaming a large file (O(1) memory)

```python
# make a "big" file
with open("big.log", "w", encoding="utf-8") as f:
    for i in range(100_000):
        f.write(f"line {i} {'ERROR' if i % 1000 == 0 else 'ok'}\n")

# stream + filter with a generator — memory stays flat
def errors(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            if "ERROR" in line:
                yield line.rstrip()

count = sum(1 for _ in errors("big.log"))
print(count)                      # 100  (never held the whole file in memory)

# chunked binary read
def chunks(path, size=4096):
    with open(path, "rb") as f:
        while chunk := f.read(size):
            yield chunk
print(sum(len(c) for c in chunks("big.log")))   # total bytes
```

## 15. Convert between formats (CSV → JSON)

```python
import csv, json

with open("people.csv", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))
with open("people.json", "w", encoding="utf-8") as f:
    json.dump(rows, f, indent=2)
print(open("people.json", encoding="utf-8").read())
```

---

## Predict-then-run challenge

```python
# 1. What mode erases the file?
with open("t.txt", "w") as f: f.write("A")   # "w" truncates
with open("t.txt", "w") as f: f.write("B")   # file now just "B"

# 2. CSV values are always...
import csv
with open("t.csv", "w", newline="") as f:
    csv.writer(f).writerow([1, 2])
row = next(csv.reader(open("t.csv", newline="")))
print(row)                        # ['1', '2']  — strings, not ints!

# 3. JSON round-trip loses tuple-ness
import json
print(json.loads(json.dumps((1, 2))))   # [1, 2]  — tuple → list

# 4. binary vs text
with open("b.bin", "wb") as f: f.write(b"\x00\x01")
print(open("b.bin", "rb").read())        # b'\x00\x01'
```
