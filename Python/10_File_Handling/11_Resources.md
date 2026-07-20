# Resources — File Handling

Curated, high-signal. Primary sources first.

---

## Official documentation

- **Reading and Writing Files (Tutorial §7.2)** — https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files — the basics: `open`, modes, `with`.
- **`open` / built-in** — https://docs.python.org/3/library/functions.html#open — modes, encoding, newline, buffering.
- **`io` module** — https://docs.python.org/3/library/io.html — the text/buffered/raw stack; how encoding layers work.
- **`pathlib`** — https://docs.python.org/3/library/pathlib.html — modern paths. Bookmark it.
- **`csv`** — https://docs.python.org/3/library/csv.html — reader/writer/DictReader/DictWriter, dialects.
- **`json`** — https://docs.python.org/3/library/json.html — load/dump, encoders/decoders.
- **`xml.etree.ElementTree`** — https://docs.python.org/3/library/xml.etree.elementtree.html (+ **defusedxml** https://pypi.org/project/defusedxml/ for untrusted).
- **`pickle`** — https://docs.python.org/3/library/pickle.html — *read the big red security warning.*
- **`struct`** — https://docs.python.org/3/library/struct.html — binary pack/unpack.
- **`gzip` / `zipfile` / `tarfile`** — https://docs.python.org/3/library/archiving.html.
- **`mmap`** — https://docs.python.org/3/library/mmap.html.
- **Unicode HOWTO** — https://docs.python.org/3/howto/unicode.html — *the* guide to text/bytes/encodings. Read it.

## Third-party libraries

- **PyYAML** — https://pyyaml.org/wiki/PyYAMLDocumentation — `safe_load`/`safe_dump`.
- **pandas I/O** — https://pandas.pydata.org/docs/user_guide/io.html — `read_csv`/`read_parquet`/`read_excel` and friends (Module 14).
- **PyArrow / Parquet** — https://arrow.apache.org/docs/python/parquet.html — columnar format details.
- **openpyxl** — https://openpyxl.readthedocs.io/ — Excel `.xlsx`.
- **safetensors** — https://github.com/huggingface/safetensors — safe alternative to pickle for ML weights.

## Articles & references

- **Ned Batchelder — "Pragmatic Unicode" / "Unipain"** — https://nedbatchelder.com/text/unipain.html — the clearest explanation of text vs bytes and why encoding bugs happen. *Watch/read this.*
- **RealPython — "Reading and Writing Files in Python"** — https://realpython.com/read-write-files-python/.
- **RealPython — "Working With JSON Data in Python"** and **"Python's pathlib Module"**.
- **"Why Parquet?"** — Apache Arrow blog / any columnar-format explainer — understand the row-vs-column trade-off.
- **The pickle security posts** — search "python pickle security" — understand the RCE risk concretely.

## Books

- **"Python Cookbook", Beazley & Jones** — Ch. 5 (files and I/O), Ch. 6 (data encoding & processing: CSV/JSON/XML/binary). Excellent, practical recipes.
- **"Fluent Python", Ramalho** — the text/bytes chapter is the definitive treatment of encodings.
- **"High Performance Python", Gorelick & Ozsvald** — streaming, memory, and large-file processing.

## Practice

- **Build the universal converter** (capstone) — touches every format.
- **Advent of Code** — most puzzles are "parse this file and process it" — great I/O practice.
- **Process a real large dataset** (e.g., a public CSV in the hundreds of MB) — force yourself to stream it.

---

## Suggested reading order for THIS module

1. Official **Tutorial §7.2** (files) + this module's `02_Theory.md`.
2. **Ned Batchelder's "Pragmatic Unicode"** — solve encoding confusion once and for all.
3. Skim the **Unicode HOWTO** and the **`pathlib`** docs; do the pathlib/CSV/JSON exercises.
4. Read the **`csv`** and **`json`** docs while coding; note `newline=""` and non-serializable types.
5. Read the **`pickle`** security warning + a pickle-RCE article — internalize "never trust external pickles."
6. Skim **"Why Parquet?"** and the pandas I/O guide for the columnar trade-off.

> **Highest-leverage:** **Batchelder's "Pragmatic Unicode"** (kills the #1 file bug forever) + the **`pickle` security warning** (kills a real vulnerability) + hands-on **streaming a genuinely large file**. Those three make you safe and scalable at the data boundary — exactly what data/ML-engineer work demands.
