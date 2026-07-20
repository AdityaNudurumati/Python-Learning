# Common Mistakes — File Handling

What it looks like, why, and the fix.

---

## 1. Not using `with` (leaked handles, lost writes)

```python
f = open("data.txt", "w")
f.write("important")
# forgot f.close() — or an exception above skips it → data may not flush, fd leaks
```
**Fix:** always `with open(...) as f:`. It flushes and closes on every path, including exceptions.

---

## 2. Not specifying encoding

```python
with open("data.txt") as f:      # ❌ uses platform default (cp1252 on Windows!)
    text = f.read()              # UnicodeDecodeError or garbled text on another OS
```
**Why:** the default encoding is platform-dependent — the classic "works on my machine."
**Fix:** always `encoding="utf-8"` (until 3.15 makes it the default).

---

## 3. `"w"` erasing a file you meant to append to

```python
with open("log.txt", "w") as f:   # ❌ truncates existing content!
    f.write("new entry\n")
```
**Fix:** use `"a"` to append. Use `"w"` only when you intend to overwrite. Use `"x"` to avoid clobbering an existing file.

---

## 4. Loading a huge file into memory

```python
with open("10gb.log") as f:
    lines = f.readlines()         # ❌ OOM — tries to hold 10GB in RAM
```
**Fix:** stream — `for line in f:` (O(1) memory) or read in chunks.

---

## 5. Unpickling untrusted data (RCE)

```python
import pickle
obj = pickle.loads(downloaded_bytes)   # ❌ can execute arbitrary code!
```
**Why:** unpickling runs a stack language that can call any function.
**Fix:** never unpickle data you didn't create. Use JSON for interchange; treat downloaded model pickles with suspicion (or use safetensors).

---

## 6. `yaml.load` instead of `yaml.safe_load`

```python
config = yaml.load(open("cfg.yaml"))   # ❌ can instantiate arbitrary objects
```
**Fix:** `yaml.safe_load(...)`. Same class of vulnerability as pickle.

---

## 7. Forgetting `newline=""` with csv

```python
with open("out.csv", "w") as f:        # ❌ missing newline=""
    csv.writer(f).writerows(rows)      # blank lines between rows on Windows
```
**Fix:** `open("out.csv", "w", newline="", encoding="utf-8")`. Required for the csv module.

---

## 8. Assuming CSV values are typed

```python
for row in csv.DictReader(f):
    total += row["amount"]        # ❌ TypeError — row["amount"] is a str "42"
```
**Why:** CSV has no types; every value is a string.
**Fix:** convert explicitly: `total += float(row["amount"])`.

---

## 9. Splitting on commas instead of using the csv module

```python
for line in f:
    fields = line.split(",")      # ❌ breaks on quoted fields containing commas
```
**Fix:** use `csv.reader`/`DictReader` — it handles quoting, escaping, and embedded newlines correctly.

---

## 10. Writing bytes to a text file (or vice versa)

```python
with open("x.txt", "w") as f:
    f.write(b"bytes")             # ❌ TypeError: write() argument must be str
with open("x.bin", "wb") as f:
    f.write("text")               # ❌ TypeError: must be bytes
```
**Fix:** match mode to data — text mode + `str`, binary mode + `bytes`. Convert with `.encode()`/`.decode()`.

---

## 11. Relative paths breaking when run from elsewhere

```python
open("data/file.csv")             # ❌ depends on the current working directory
```
**Why:** relative paths resolve against the cwd, which varies by how the program is launched.
**Fix:** build paths relative to the script/package: `Path(__file__).parent / "data" / "file.csv"`, or take paths as arguments/config.

---

## 12. Path string concatenation (cross-platform bug)

```python
path = folder + "/" + name        # ❌ fragile; wrong separator on Windows
```
**Fix:** `Path(folder) / name` — cross-platform, correct separators.

---

## 13. Not handling missing files / bad data

```python
data = json.load(open("config.json"))   # ❌ crashes if missing or malformed
```
**Fix:** wrap in try/except (Module 06), distinguishing `FileNotFoundError` (fall back to defaults) from `json.JSONDecodeError` (report the corrupt file), and chain the error.

---

## 14. JSON can't serialize everything

```python
json.dumps({"when": datetime.now()})    # ❌ TypeError: not JSON serializable
json.dumps({1, 2, 3})                     # ❌ sets aren't JSON
```
**Fix:** convert first (dates → ISO strings, sets → lists), or pass a `default=` function / custom encoder.

---

## 15. Trusting file extensions

```python
if path.endswith(".csv"): parse_as_csv(path)   # ❌ extension can lie
```
**Why:** the extension is a hint, not a guarantee of content.
**Fix:** validate/parse defensively; catch parse errors; for security-sensitive contexts, check content, not just the name.

---

## Debugging checklist

1. `UnicodeDecodeError`/garbled text? → wrong/missing encoding; use `encoding="utf-8"`.
2. Data not saved? → didn't flush/close; use `with`.
3. `Too many open files`? → leaking fds; use `with`.
4. OOM on a big file? → loading it all; stream instead.
5. Blank lines in CSV? → missing `newline=""`.
6. `TypeError` on csv numbers? → values are strings; convert.
7. File not found when run elsewhere? → relative path vs cwd; anchor to `__file__`.
8. Security review flags pickle/yaml? → untrusted load; use JSON/safe_load.

## Root cause

File-handling bugs come from four roots: **not using `with`** (leaks/lost writes), **encoding assumptions** (the platform-default trap), **loading instead of streaming** (OOM), and **trusting untrusted data** (pickle/yaml/XML code-execution). The four habits — `with` + explicit UTF-8 + stream large + never load untrusted — prevent nearly all of them.
