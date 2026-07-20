# Coding Exercises — File Handling

**goal → task → success check.** Use `with` + `encoding="utf-8"` everywhere; stream when data could be large.

---

## Beginner

### B1 — Read & count
Read a text file; print line count, word count, char count.
✅ Matches `wc`.

### B2 — Write a report
Write a multi-line report with `write`/`writelines`; read it back.
✅ Round-trips.

### B3 — Append log
Append timestamped entries to a log file across multiple runs (mode `"a"`).
✅ Entries accumulate.

### B4 — pathlib tour
Given a folder, list all `.txt` files, print each name/stem/suffix/size.
✅ Uses `glob`, path properties.

### B5 — CSV read
Read a CSV with `DictReader`; print one field per row; convert a numeric field to int.
✅ Correct types after conversion.

### B6 — CSV write
Write a list of dicts to CSV with `DictWriter` (+ header). Verify `newline=""`.
✅ No blank lines; header present.

### B7 — JSON round-trip
Serialize a nested dict to JSON (indented); load it back; assert equality.
✅ Equal; readable output.

### B8 — YAML config
Write and `safe_load` a small YAML config.
✅ Round-trips.

### B9 — Binary copy
Copy an image/binary file in chunks (`rb`/`wb`).
✅ Files identical (compare bytes/hash).

### B10 — gzip a file
Compress a text file with gzip; read it back transparently.
✅ Decompressed content matches.

---

## Intermediate

### I1 — Streaming line filter
Generator that yields only lines matching a predicate from a large file; count matches.
✅ O(1) memory; correct count.

### I2 — CSV → JSON converter
Convert any CSV to a JSON array of objects (streaming the read).
✅ Handles quoted fields.

### I3 — JSON → CSV (flatten)
Flatten a list of JSON objects into a CSV (handle missing keys → blank).
✅ Consistent columns.

### I4 — Word frequency from a file
Stream a large text file; build a `Counter` of word frequencies; top-10.
✅ Memory flat; correct counts.

### I5 — Config loader with fallback
Load config from JSON/YAML; missing → defaults; malformed → clear chained error.
✅ Distinguishes missing vs corrupt.

### I6 — Pickle a cache (trusted)
Cache an expensive computation to a pickle; load if present, else compute+save.
✅ Second run is instant; note the trust caveat.

### I7 — Parquet vs CSV size/speed
Write the same DataFrame to CSV and Parquet; compare file sizes and read times.
✅ Parquet smaller/faster; you explain why.

### I8 — Column pruning
Read only 2 columns from a wide Parquet file; contrast with reading all.
✅ Faster; explain columnar benefit.

### I9 — struct binary format
Define a fixed binary record (id:int, score:float, tag:4 bytes); write/read many records.
✅ Byte-accurate round-trip.

### I10 — zip bundle
Create a zip with several files; list and extract them; add an in-memory string entry.
✅ Correct namelist + contents.

---

## Advanced

### A1 — Large-file dedup
Deduplicate lines of a huge file using a streaming pass + a set (or external sort if it won't fit).
✅ Correct unique output; bounded memory.

### A2 — Log analyzer
Stream a big log; parse fields; aggregate counts per level/hour; write a summary report.
✅ Handles malformed lines; O(1)-ish memory.

### A3 — Atomic writer
Implement atomic write (temp file + `os.replace`) and a safe "update JSON file" helper.
✅ No half-written file on simulated crash.

### A4 — Multi-format loader
`load(path)` that dispatches on extension to CSV/JSON/YAML/Parquet and returns a common structure.
✅ Uniform output; clear errors. (Seed of the capstone.)

### A5 — Chunked hashing
Compute the SHA-256 of a multi-GB file by streaming chunks into `hashlib`.
✅ Correct hash; constant memory.

---

## Real-world

### R1 — ETL: CSV → clean → Parquet
Read a messy CSV (bad rows, wrong types), validate/convert into typed records, write Parquet; report skipped rows. Bridges Modules 06/08.
✅ Clean Parquet + error report.

### R2 — Config management tool
Support layered config (defaults → file → env), multiple formats, validation into a dataclass/pydantic model.
✅ Correct precedence; typed output.

### R3 — Dataset packer
Bundle a dataset (many files + a manifest) into a compressed tar/zip; a loader that streams it back. Guard against decompression bombs.
✅ Round-trips; size-checked.

---

## Practical drills

1. **Diagnose** a `UnicodeDecodeError` and fix it (encoding).
2. **Fix** blank-line CSV output (missing `newline=""`).
3. **Convert** JSON with dates to valid JSON (custom `default=`).
4. **Turn** a `readlines()` OOM into a streaming solution.
5. **Explain** why a downloaded `.pkl` is a security risk and rewrite to JSON.

---

## Self-grading

- **Safety:** every file in a `with`, every text open with `encoding`? Any untrusted `pickle`/`yaml.load`?
- **Scale:** do your large-file solutions stream (constant memory)? Test with a big generated file.
- **Correctness:** round-trip each format; verify types after CSV/JSON parsing.
- **Robustness:** handle missing/corrupt files with clear, chained errors.
- **Format choice:** can you justify CSV vs JSON vs Parquet for each exercise?

**Mastery bar for Module 10:** build the multi-format loader (A4) and the CSV→clean→Parquet ETL (R1), stream a multi-GB file for hashing/dedup (A5/A1) at constant memory, and explain the pickle security risk from memory.
