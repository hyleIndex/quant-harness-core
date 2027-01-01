# Quant Harness Core

A lightweight, **zero-dependency** Python core for **deterministic, crash-safe iterative strategy search and Recursive Self-Improvement (RSI) loops**.

Long-running evolutionary and LLM-driven search campaigns routinely fail in predictable ways: non-deterministic sampling breaks reproducibility, duplicate candidates waste evaluation budget, mid-run crashes corrupt checkpoint files, and fixed operator schedules starve promising mutations. **Quant Harness Core** isolates the orchestration substrate into a minimal, strictly tested, stdlib-only Python package so research applications can focus entirely on candidate generation and evaluation.

---

## Key Engineering Strengths

- **Zero External Dependencies**: Pure Python 3.10+ standard library (`dependencies = []`), eliminating dependency drift and environment fragility across long-running search campaigns.
- **Deterministic Reproducibility**: Injectable `random.Random` instances across both `CandidateArchive` and `UCB1Selector`, paired with full candidate lineage (`candidate_id`, `parent_id`, `generation`, UTC ISO-8601 `created_at`) for exact experiment replay.
- **Exact-Source Deduplication & Bounded Elitism**: Content-addressed **SHA-256** source fingerprinting (`Candidate.fingerprint`) prevents redundant archive entries, keeps only strictly improving re-evaluations, and guards against `NaN`/`inf`/`None` scores via safe finite ranking.
- **Crash-Safe Persistence & Auditability**: `atomic_write_json` writes to a same-directory temporary file, flushes and `os.fsync()`s to disk, and commits via atomic `os.replace()`—eliminating half-written checkpoints. `EventLog` records every step to an append-only, flushed `JSONL` trail.
- **Adaptive Compute Allocation & Hard Budgets**: `UCB1Selector` balances exploration and exploitation across mutation/synthesis operators with guaranteed cold-start coverage and serializable snapshots; `RunBudget` enforces monotonic wall-clock (`time.monotonic`) and work-unit caps.
- **Strict Security & Domain Decoupling**: The core never imports, evaluates, or executes candidate code, and contains no data-provider bindings, model configs, or proprietary alpha logic.

---

## Architecture Overview

| Module | Primary API | Responsibility & Guarantees |
| :--- | :--- | :--- |
| `quant_harness.candidate` | `Candidate` | Serializable proposal record with SHA-256 `fingerprint`, lineage fields, and `NaN`/non-finite-safe `ranking_score`. |
| `quant_harness.archive` | `CandidateArchive` | Bounded top-K archive with exact-source deduplication, worst-eviction, seeded parent sampling, and `to_list()` / `from_list()` round-trip serialization. |
| `quant_harness.bandit` | `UCB1Selector` | Multi-armed bandit operator scheduler (`mean + c * sqrt(ln(N) / n_i)`) with finite-reward validation and `snapshot()` export. |
| `quant_harness.budget` | `RunBudget` | Monotonic wall-clock and work-unit accounting returning explicit `(exhausted, reason)` status tuples. |
| `quant_harness.events` | `EventLog` | Append-only, immediately flushed newline-delimited JSON (`JSONL`) event logger with streaming iteration. |
| `quant_harness.persistence` | `atomic_write_json` | Crash-safe atomic JSON checkpoint writer (`mkstemp` → `flush` → `fsync` → `os.replace`). |

---

## Installation & Quick Start

Requires **Python 3.10+**.

```bash
pip install -e .
```

Run the included standalone numeric example (no external data or model calls):

```bash
python examples/minimal_run.py
```

### End-to-End Harness Loop

```python
from pathlib import Path
from random import Random

from quant_harness import (
    Candidate,
    CandidateArchive,
    EventLog,
    RunBudget,
    UCB1Selector,
    atomic_write_json,
)

rng = Random(42)
archive = CandidateArchive(capacity=50, rng=rng)
selector = UCB1Selector(["mutate_params", "rewrite_signal", "crossover"], rng=rng)
budget = RunBudget(max_seconds=60.0, max_work_units=200)
log = EventLog("runs/demo/events.jsonl")

# Seed initial candidate
archive.insert(Candidate(source="alpha_v0", score=0.50, generation=0))

while True:
    exhausted, reason = budget.exhausted()
    if exhausted:
        log.append({"event": "stopped", "reason": reason})
        break

    parent = archive.sample_parent()
    operator = selector.select()

    # Application-supplied generation & evaluation go here
    score = rng.uniform(0.0, 1.0)
    child = Candidate(
        source=f"{parent.source} -> {operator}({budget.work_units})",
        score=score,
        parent_id=parent.candidate_id,
        generation=parent.generation + 1,
        metadata={"operator": operator},
    )

    accepted = archive.insert(child)
    selector.update(operator, reward=score)
    budget.record(1)
    log.append({"event": "trial", "operator": operator, "score": score, "accepted": accepted})

# Crash-safe checkpoint of final state
atomic_write_json(
    Path("runs/demo/checkpoint.json"),
    {"archive": archive.to_list(), "bandit": selector.snapshot()},
)
```

---

## Scope & Licensing

This repository intentionally contains only general-purpose orchestration primitives. Credentials, private datasets, proprietary research strategies, and generated run artifacts should remain outside this repository; applications are responsible for sanitizing any metadata persisted to event logs or checkpoints.

No open-source license is currently included. Public visibility alone does not grant permission to reuse or redistribute the code.
