# Projects & Capstones — Advanced Python

Ladder: **10 Beginner → 10 Intermediate → 5 Advanced → 3 Production → 1 Enterprise Capstone.** Each forces a concurrency/typing/performance decision.

---

## 10 Beginner projects

1. **GIL benchmark tool** — compare threads/processes for CPU vs I/O.
2. **Concurrent downloader** — ThreadPool over a list of URLs.
3. **Async hello** — first event-loop program.
4. **Typed calculator** — full type hints + mypy clean.
5. **Dataclass models** — a small domain (products/orders) as dataclasses.
6. **Frozen value objects** — Money/Point with hashing.
7. **Slots memory demo** — measure the savings.
8. **Weakref cache** — WeakValueDictionary example.
9. **Timeit harness** — micro-benchmark comparisons.
10. **Async sleep race** — gather vs sequential timing.

## 10 Intermediate projects

1. **Async web scraper** — httpx + gather + semaphore.
2. **Parallel image/file processor** — process pool.
3. **Producer/consumer** — asyncio.Queue with workers.
4. **Generic data structures** — typed Stack/Queue/LinkedList.
5. **Protocol-based plugin interface** — structural typing.
6. **Rate limiter (async)** — token bucket with a semaphore.
7. **Typed config system** — dataclasses/pydantic with validation.
8. **CPU profiler wrapper** — decorate + report hot functions.
9. **Thread-safe cache** — locks + TTL.
10. **Async retry/timeout library** — resilience for coroutines.

## 5 Advanced projects

1. **Async job scheduler** — priority queue, workers, timeouts, cancellation.
2. **Map-reduce framework** — process-pool parallel with typed stages.
3. **Async connection pool** — bounded, reusable, with health checks.
4. **Memory-profiled data engine** — slots + streaming + optimization.
5. **Concurrent LLM client (mock)** — batch async calls with backpressure + retries (bridges Module 21).

## 3 Production-level projects

1. **`aioclient` — a production async HTTP client** (packaged, typed, tested): pooling, retries, timeouts, rate limiting, typed responses; ≥90% coverage; benchmarked.
2. **`parallelkit` — a parallel-processing library**: unified thread/process/async executors with a typed API and auto workload detection.
3. **`fastmodels` — a typed data-modeling toolkit**: dataclass/pydantic helpers, validation, serialization, slots optimization.

---

## 🏆 ENTERPRISE CAPSTONE — "AsyncQueue: A Distributed-Style Async Job Queue & Worker System"

Build a production-grade **async job queue** — the kind of system that powers background processing in real applications (think Celery/RQ, but async and from scratch). It exercises every Module-08 concept: asyncio + the event loop, concurrency limits, thread/process offloading for blocking/CPU jobs, typed job definitions (dataclasses/generics/Protocols), graceful shutdown, and profiling. This is exactly the infrastructure AI systems use to run inference/data jobs at scale.

### Requirements

**Functional**
- **Submit jobs** to a queue; each job is a typed unit of work (a `Protocol`/dataclass) with priority, retries, and a timeout.
- **A pool of async workers** pulls and runs jobs concurrently, respecting a **max-concurrency limit** (`asyncio.Semaphore`).
- **Job types**: async I/O jobs (run on the loop), blocking-I/O jobs (offloaded with `asyncio.to_thread`), and CPU-bound jobs (offloaded to a `ProcessPoolExecutor`) — the worker picks the execution strategy by job type.
- **Retries with backoff** and **per-job timeouts** (`wait_for`); permanently failed jobs go to a **dead-letter queue** (bridges Module 06).
- **Priorities** via a heap-backed async priority queue (bridges Module 04).
- **Graceful shutdown**: stop accepting jobs, drain in-flight work, cancel cleanly.
- **Metrics**: throughput, in-flight count, success/failure/retry counts, latency percentiles.
- **Fully typed** job API with generics (`Job[Result]`) and Protocols.

**Non-functional**
- Standard library + optionally `httpx` for demo I/O jobs.
- `mypy --strict`, `ruff`, `black` clean; fully type-hinted.
- ≥85% test coverage (including concurrency and failure paths).
- Benchmarked: demonstrate scaling with concurrency and correct CPU offloading.

### Architecture diagram

```
   submit(job) ──▶ ┌───────────────────────────────┐
                   │   PRIORITY QUEUE (heap, async) │
                   └───────────────┬───────────────┘
                                   │ workers pull (bounded by Semaphore)
        ┌──────────────┬───────────┼───────────────┬──────────────┐
        ▼              ▼           ▼               ▼              ▼
   ┌─────────┐   ┌──────────┐  ┌──────────┐   ┌──────────┐  ┌────────────┐
   │ worker  │   │ worker   │  │ worker   │   │ worker   │  │  metrics   │
   │ (async) │   │ (async)  │  │ (async)  │   │ (async)  │  │ collector  │
   └────┬────┘   └────┬─────┘  └────┬─────┘   └────┬─────┘  └────────────┘
        │             │             │              │
        ▼ pick execution strategy by job type ────────┐
   ┌──────────────┬──────────────────┬────────────────┴──┐
   ▼              ▼                   ▼                    ▼
 async I/O   asyncio.to_thread   ProcessPoolExecutor   retry/timeout
 (on loop)   (blocking I/O)      (CPU-bound)           → dead-letter on fail
```

### Folder structure

```
asyncqueue/
├── pyproject.toml
├── README.md · LICENSE · CHANGELOG.md · .gitignore · .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── src/asyncqueue/
│   ├── __init__.py
│   ├── job.py           # Job[T] generic, JobProtocol, priority/retry/timeout config
│   ├── queue.py         # async priority queue (heap-backed)
│   ├── worker.py        # worker loop, semaphore, execution-strategy dispatch
│   ├── executors.py     # thread/process offload helpers
│   ├── resilience.py    # retry + backoff + timeout + dead-letter
│   ├── metrics.py       # counters, latency percentiles
│   └── engine.py        # QueueEngine: submit, start, graceful shutdown
├── tests/
│   ├── test_queue.py
│   ├── test_worker.py
│   ├── test_resilience.py
│   └── test_engine.py
├── benchmarks/
│   └── bench.py
└── examples/
    └── demo.py          # mix of I/O, blocking, and CPU jobs
```

### Implementation plan / milestones

- **M1 (day 1–2):** `job.py` — typed `Job[T]` (generic), `JobProtocol`, config (priority/retries/timeout). `queue.py` — heap-backed async priority queue.
- **M2 (day 3):** `worker.py` — a single async worker pulling and running async jobs with a semaphore. Tests.
- **M3 (day 4):** `executors.py` + strategy dispatch — offload blocking jobs to `to_thread`, CPU jobs to a process pool.
- **M4 (day 5):** `resilience.py` — retries w/ backoff, `wait_for` timeouts, dead-letter queue (bridges Module 06).
- **M5 (day 6):** `engine.py` — worker pool, submit API, graceful shutdown (drain + cancel).
- **M6 (day 7):** `metrics.py` — throughput, in-flight, success/fail/retry, latency percentiles.
- **M7 (day 8–9):** tests ≥85% (concurrency, failure, shutdown), mypy strict, benchmarks, docs, `demo.py`.

### Best practices to enforce
- **Never block the loop** — blocking/CPU jobs *must* be offloaded; enforce via the strategy dispatch and test it.
- **Bounded concurrency** — a semaphore caps in-flight jobs; process pool sized to CPU count.
- **Structured concurrency & clean cancellation** — `TaskGroup`/explicit cancellation; no orphaned tasks on shutdown.
- **Fully typed** — generics for job results, Protocols for job interface; `mypy --strict`.
- **Resilience** — retries, timeouts, dead-letter; failures isolated per job.
- **Metrics** — observability baked in.

### Testing strategy
- Queue: priority ordering, FIFO within a priority.
- Worker: respects the semaphore limit (assert max in-flight never exceeds K); async/blocking/CPU jobs dispatched to the right executor.
- Resilience: a job that fails N times then succeeds (retry); a always-failing job → dead-letter; timeout fires.
- Engine: graceful shutdown drains in-flight jobs and doesn't drop them; no tasks leak.
- Benchmarks: throughput scales with worker count for I/O; CPU jobs actually parallelize (wall-clock < sum).
- Property-based (Module 11): every submitted job ends up completed or dead-lettered (none lost).

### Deployment
- Package + install; `python -m asyncqueue.examples.demo` runs a mixed workload.
- Optional: wrap in a FastAPI service exposing submit/status endpoints (bridges Module 23).
- Optional: back the queue with Redis for real distribution (bridges Module 23).

### Interview questions this project prepares you for
- "Design a job/task queue." (This whole system.)
- "How do you run CPU-bound work in an async app?" (Process-pool offload.)
- "How do you limit concurrency?" (Semaphore.)
- "How do you shut down gracefully?" (Drain + cancel.)
- "How would you make it distributed?" (Redis-backed queue — your stretch goal.)
- The GIL / threads-vs-processes-vs-async question (your dispatch logic *is* the answer).

### Possible improvements (stretch)
- Redis/RabbitMQ backend for true distribution (Module 23).
- Scheduled/delayed jobs (cron-like).
- Job dependencies (DAG) — bridges Airflow (Module 23).
- Web dashboard for metrics.
- Autoscaling workers based on queue depth.
- Free-threaded (no-GIL) mode experiment.

---

## How to treat these
- Beginner/Intermediate: 30–120 min; each drills a concurrency/typing concept.
- Advanced/Production: 1–5 days; the async client and parallel framework are strong interview pieces.
- **Capstone: ~2 weeks.** AsyncQueue is *the* Module-08 showcase — it proves you can reason about the GIL, choose concurrency models correctly, write typed generic APIs, and build resilient async infrastructure. It's directly relevant to AI-systems roles (job/inference queues) and a genuine portfolio standout.
