# Internals — File Handling

What happens beneath `open()`: file descriptors, buffering, the text-encoding layer, and memory-mapping.

---

## 1. File descriptors — the OS resource

When you `open()` a file, the OS returns a small integer **file descriptor (fd)** identifying the open file in the kernel. Python's file object wraps it.
```python
with open("x.txt", "w") as f:
    print(f.fileno())      # the OS file descriptor (e.g. 3)
```
- FDs are a **finite resource** (a per-process limit, e.g. 1024). Leaking them → `OSError: Too many open files`.
- `with` (or explicit `close()`) returns the fd to the OS. This is *why* not closing files is a real bug, not just untidiness.
- Standard streams are fds 0 (stdin), 1 (stdout), 2 (stderr).

---

## 2. Buffering — why writes don't hit disk immediately

Disk/OS calls are expensive, so file objects **buffer**: writes accumulate in a memory buffer and are flushed in bulk. This is why data can be "lost" if the program crashes before flush/close.
```python
f = open("x.txt", "w")
f.write("data")     # sits in the buffer, NOT on disk yet
# f.flush()         # force it to the OS
# f.close()         # flushes then closes  (with does this automatically)
```
Buffering modes (the `buffering=` arg): line-buffered (text, terminal), block-buffered (files, e.g. 8KB), or unbuffered (`buffering=0`, binary only). `f.flush()` pushes the buffer to the OS; `os.fsync(f.fileno())` forces the OS to write to the physical disk (durability). `with` guarantees a flush on exit — the main reason to always use it.

---

## 3. The I/O stack: raw → buffered → text

CPython's `io` module layers file objects:
```
   TextIOWrapper      ← text mode: decodes bytes↔str via a codec, handles newlines
        │
   BufferedReader/Writer  ← buffering layer (the 8KB buffer)
        │
   FileIO (raw)       ← unbuffered OS read()/write() on the fd
        │
   OS / disk
```
- `open("f", "rb")` → `BufferedReader` over `FileIO` (bytes).
- `open("f", "r", encoding=...)` → `TextIOWrapper` over that (str). The **TextIOWrapper is the encoding layer** — it's where bytes become `str` (decode on read) and `str` becomes bytes (encode on write), and where universal-newline translation happens (`\r\n`↔`\n`).
```python
import io
f = open("x.txt", encoding="utf-8")
print(type(f))            # <class '_io.TextIOWrapper'>
print(type(f.buffer))     # <class '_io.BufferedReader'>
print(f.encoding)         # utf-8
```

---

## 4. Why `newline=""` for CSV

The `csv` module does its own newline handling (quoted fields can contain `\r\n`). If the text layer *also* translates newlines, you get doubled/blank lines on some platforms. Passing `newline=""` to `open` **disables** the text layer's newline translation, letting `csv` control it. This is a required idiom, not optional.

---

## 5. Encoding is decode/encode at the boundary

Text on disk is always bytes. The codec (encoding) is the rule mapping bytes↔characters:
```python
"café".encode("utf-8")     # b'caf\xc3\xa9'  — é is 2 bytes in UTF-8
b'caf\xc3\xa9'.decode("utf-8")   # 'café'
b'caf\xc3\xa9'.decode("ascii")    # UnicodeDecodeError — é isn't ASCII
```
- **UTF-8** is variable-width (1–4 bytes/char), ASCII-compatible, the web/Linux default → the right default choice.
- `UnicodeDecodeError` = you decoded bytes with the wrong codec (or the file isn't the encoding you assumed).
- `errors=` policy: `"strict"` (raise, default), `"ignore"` (drop), `"replace"` (→ �), `"surrogateescape"` (round-trip bad bytes).
- A **BOM** (byte-order mark) at a file's start can trip parsers; `encoding="utf-8-sig"` strips it.

---

## 6. `seek`/`tell` — random access

Files support positioning within the stream:
```python
with open("x.txt", "rb") as f:
    f.seek(10)        # move to byte offset 10
    print(f.tell())   # 10 — current position
    f.seek(0)         # rewind to start
    f.seek(-5, 2)     # 5 bytes before the end (whence=2)
```
Text-mode `seek` is limited (offsets must come from `tell()` because char↔byte isn't 1:1). Binary mode allows byte-precise seeks — essential for reading file headers, indexed formats, and Parquet's footer.

---

## 7. Why streaming beats loading (memory model)

```python
f.readlines()   # builds a list of ALL lines → O(n) memory (n = file size)
for line in f:  # holds ONE line at a time → O(1) memory
```
`readlines`/`read` materialize the whole file as Python objects (each line a `str` with object overhead — Module 09). Iterating the file object pulls one buffer's worth from the OS and yields lines lazily. For a 10GB file, `read()` needs ~10GB+ of RAM (impossible); the loop needs kilobytes. This is the difference between a job that runs and one that OOMs.

---

## 8. `mmap` — memory-mapped files

For random access to large files without loading them, `mmap` maps a file into the process's address space; the OS pages data in on demand.
```python
import mmap
with open("big.bin", "rb") as f:
    with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm:
        print(mm[0:10])       # read bytes like a bytes object, but lazily paged
        idx = mm.find(b"PATTERN")
```
Great for huge files you index into (search, columnar formats, shared memory between processes). NumPy's `memmap` uses this for arrays bigger than RAM.

---

## 9. How Parquet's columnar layout works (conceptually)

```
   ROW format (CSV):  [r1c1,r1c2,r1c3][r2c1,r2c2,r2c3]...  ← read a column → touch every row
   COLUMN format (Parquet):
     column1: [r1c1, r2c1, r3c1, ...]   ← stored together, compressed as a unit
     column2: [r1c2, r2c2, r3c2, ...]
     footer: schema + column offsets
```
Because a column's values are contiguous and same-typed, they compress far better and a query for 2 columns reads only those 2 column chunks (plus the footer with offsets) — the "column pruning" win. This is why Parquet dominates analytics; the internals are the reason for the API's `columns=` parameter.

---

## 10. Pickle's danger, mechanically

Unpickling isn't passive data parsing — the pickle format is a small **stack language** the unpickler *executes*, and `__reduce__`/`REDUCE`/`GLOBAL` opcodes can import modules and call functions. A crafted pickle can do `os.system("rm -rf ...")` on load. That's why "never unpickle untrusted data" is a hard rule, and why `hmac`-signed pickles or format alternatives (JSON, safetensors) are used for anything crossing a trust boundary.

---

## Summary

- `open()` returns a file object wrapping an OS **file descriptor** (finite → close them, use `with`).
- Writes are **buffered** in memory; `with`/`close`/`flush` push them out; `os.fsync` forces disk.
- The `io` stack is **TextIOWrapper (encoding) → Buffered → raw FileIO → OS**; text mode decodes/encodes and translates newlines.
- `newline=""` disables text-layer newline translation for `csv`.
- Encoding = bytes↔chars codec; use **UTF-8**; `UnicodeDecodeError` = wrong codec; `errors=` policies exist.
- `seek`/`tell` give random access (byte-precise in binary mode).
- **Streaming** (iterate file / chunked read) is O(1) memory vs O(n) for `read`/`readlines`.
- `mmap` maps huge files lazily for random access.
- Parquet stores data **by column** → compression + column pruning.
- Unpickling **executes** a stack language → arbitrary code → never trust external pickles.

## Revision notes

1. File object = wrapped OS fd; fds are finite → `with`.
2. Writes buffered; flush/close/fsync control durability.
3. io stack: TextIOWrapper(encoding)→Buffered→FileIO; `newline=""` for csv.
4. UTF-8 default; UnicodeDecodeError = wrong codec; `errors=` policies.
5. Iterate/chunk = O(1) memory; `read()`/`readlines()` = O(n).
6. `mmap` for lazy random access to huge files.
7. Parquet columnar → compression + read-only-needed-columns.
8. Pickle load = code execution → trusted data only.
