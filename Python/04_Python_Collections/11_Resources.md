# Resources — Python Collections

Curated, high-signal. Primary sources first.

---

## Official documentation

- **Data structures (Tutorial §5)** — https://docs.python.org/3/tutorial/datastructures.html — lists, tuples, sets, dicts, comprehensions. Start here.
- **Built-in types — sequences, sets, dicts** — https://docs.python.org/3/library/stdtypes.html — every method with semantics.
- **`collections`** — https://docs.python.org/3/library/collections.html — deque, Counter, defaultdict, OrderedDict, ChainMap, namedtuple.
- **`heapq`** — https://docs.python.org/3/library/heapq.html — priority queues; the module docstring has great notes.
- **`bisect`** — https://docs.python.org/3/library/bisect.html — sorted-list operations + recipes (grade lookup).
- **`array`** — https://docs.python.org/3/library/array.html — compact numeric arrays.
- **TimeComplexity wiki** — https://wiki.python.org/moin/TimeComplexity — *the* complexity table for every container operation. Print it.

## Deep-dive references

- **PEP 468 / PEP 520 / "compact dict"** — background on ordered dicts. Search "Python compact dict Raymond Hettinger" for the design story.
- **CPython source** — `Objects/listobject.c` (dynamic array + growth), `Objects/dictobject.c` (hash table + compact layout), `Objects/setobject.c`. Read the top comments — they explain the design.

## Books

- **"Fluent Python" (2nd ed.), Ramalho** — Ch. 2 (sequences), Ch. 3 (dicts & sets), Ch. 8/... — the best treatment of container internals and idioms. Essential.
- **"Python Distilled", Beazley** — concise container coverage with performance notes.
- **"High Performance Python", Gorelick & Ozsvald** — Ch. on lists/tuples/dicts/sets performance and memory. Excellent for the "why is it slow" instinct.
- **"Python Cookbook", Beazley & Jones** — Ch. 1 (data structures & algorithms) is full of container recipes (heapq, Counter, defaultdict patterns).

## Talks & videos

- **Raymond Hettinger — "Modern Dictionaries"** (PyCon 2017) — the definitive talk on how dicts work internally (hashing, compaction, ordering). *Watch this.*
- **Raymond Hettinger — "Fun with Python's Newer Tools"** and various — Counter/deque/heapq idioms.
- **Brandon Rhodes — "The Dictionary Even Mightier"** — dict internals and use.

## Interactive practice

- **Python Tutor** — https://pythontutor.com/ — visualize list/dict/set memory and the shared-reference traps.
- **LeetCode** — the "Hash Table," "Heap," and "Sliding Window" tags are pure Module-04 practice.
- **NeetCode.io** — curated LeetCode with video explanations; the Arrays & Hashing section maps directly here.
- **Exercism (Python track)** — container-focused exercises with mentoring.

---

## Suggested reading order for THIS module

1. Official **Tutorial §5** (data structures) + skim the **TimeComplexity wiki** — pin the complexity table.
2. This module's `02_Theory.md`, then `04_Internals.md` for the hash-table/dynamic-array models.
3. Watch **Hettinger's "Modern Dictionaries."**
4. **Fluent Python** Ch. 2 & 3.
5. Read the `collections`, `heapq`, `bisect` docs while doing the exercises.
6. Grind **NeetCode's "Arrays & Hashing"** + "Heap" sections — they're this module applied.

> **Highest-leverage:** the **TimeComplexity wiki table** (memorize it) and **Hettinger's "Modern Dictionaries"** talk (understand *why* O(1)). Those two give you the reflex to pick the right container — the exact skill interviewers test with "now make it faster."
