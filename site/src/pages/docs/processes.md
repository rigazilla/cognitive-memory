---
layout: ../../layouts/DocsLayout.astro
title: Cognitive processes
---

Every capability of the Cognition Processor is a **managed process**. A process has a stable ID, a state (`ENABLED` or `DISABLED`), and live statistics, and the same management API works for all of them. `GET /api/processes` is always the authoritative list; this page explains what each one is for.

## Catalogue

| Process ID | What it does | Trigger | LLM | `start` | `enable` / `disable` | Default |
|---|---|---|---|---|---|---|
| `durable-memory-extraction` | Extracts, deduplicates, verifies and writes memories from conversations | Automatic, after a quiet period | Yes (extract, verify) | yes | yes | Enabled |
| `contradiction-on-insert` | Checks each newly written memory against similar existing ones and supersedes the loser | Automatic, on every memory write | Yes | no | yes | Enabled |
| `contradiction-resolution` | Batch pass that detects and resolves contradictions in memories that already exist | Manual | Yes | yes | yes | Enabled |
| `profile-context-consolidation` | Consolidates a user's memories into one profile snapshot | Manual, `POST /api/consolidate/{userId}` | Yes | no | no | Always on |
| `metadata-enrichment` | Adds entity and topic metadata to existing memories | Manual | Yes | yes | no | Always on |
| `temporal-metadata-enrichment` | Backfills `observed_at` and `effective_at` on memories that lack them | Manual | - | yes | no | Always on |
| `store-all` | Stores every conversation entry verbatim, without any LLM (benchmark baseline) | Automatic, when enabled | No | no | yes | **Disabled** |

"Always on" means the process cannot be disabled; it only acts when you trigger it.

### durable-memory-extraction

The main pipeline, described in [Concepts](/docs/concepts/#the-pipeline). Output: memories of type `fact`, `preference`, `procedure`, `problem_solution` and `decision` under `["user", <userId>, "cognition.v1", <type>]`. Its inspection details include `eventStreamConnected`, `eventsAccepted`, `activeWindows`, `pendingJobs`, `activeQueues`, and per-resource LLM and token information.

The verification stage can be switched off at runtime, which skips one LLM call per job and treats every candidate as verified:

```bash
curl -s -X POST http://localhost:8090/api/processes/durable-memory-extraction/config \
  -H "Content-Type: application/json" \
  -d '{"config": {"verifierEnabled": false}}' | jq '.state'
```

The startup default comes from `cognition.durable-memory-extraction.verifier.enabled`. A non-boolean value is rejected with `400`.

### contradiction-on-insert and contradiction-resolution

Both use the same detector (which calls the `memory` LLM, like extraction) and the same resolution strategies (`recency`, `confidence`, `coexistence`). They differ in when they run:

- `contradiction-on-insert` runs inside every memory write and looks at the `cognition.contradiction.neighbours` (default 5) most similar existing memories. It is best-effort: a failure is logged and never blocks the write. Its counters (`checksPerformed`, `contradictionsFound`, `contradictionsResolved`, `errors`, batch and fallback call counts) are in its inspection details.
- `contradiction-resolution` compares memories pairwise, which grows quickly with size, so each namespace is capped at `cognition.contradiction.max-memories-per-namespace` (default 50). Scope a run with a namespace prefix:

```bash
curl -s -X POST http://localhost:8090/api/processes/contradiction-resolution/start \
  -H "Content-Type: application/json" \
  -d '{"namespacePrefix": ["user", "alice", "cognition.v1"]}' | jq '.details'
```

Omit the body to process all namespaces. `metadata-enrichment` accepts the same `namespacePrefix` body.

To disable contradiction checking completely, disable **both** processes.

### profile-context-consolidation

Reads a user's extracted memories and asks an LLM to write a structured profile (sections such as work and preferences, each with a confidence and the source memory keys). The result is stored under `["user", <userId>, "cognition.v1", "profile_context"]` with the key `latest`.

```bash
curl -s -X POST http://localhost:8090/api/consolidate/alice | jq
```

It is manual only. There is no scheduled run yet.

### metadata-enrichment and temporal-metadata-enrichment

Backfill processes for memories that already exist: entity and topic metadata (LLM), and `observed_at` / `effective_at` timestamps. Start them with `POST /api/processes/{id}/start`.

### store-all

A baseline for benchmarking, not for production use. It writes one `verbatim` memory per conversation entry (`[USER] …` or `[ASSISTANT] …`, confidence 1.0, the entry as its citation) with no LLM, no salience filtering and no debounce. For a fully LLM-free run, disable the LLM-based processes too:

```bash
curl -s -X POST http://localhost:8090/api/processes/store-all/enable
curl -s -X POST http://localhost:8090/api/processes/durable-memory-extraction/disable
curl -s -X POST http://localhost:8090/api/processes/contradiction-on-insert/disable
```

To return to normal operation, reverse the three calls.

## Management API

| Call | Purpose |
|---|---|
| `GET /api/processes` | List processes and their state |
| `GET /api/processes/{id}` | Inspect one process, including live statistics |
| `POST /api/processes/{id}/start` | Run a manual process (optional body `{"namespacePrefix": [...]}`) |
| `POST /api/processes/{id}/enable`, `/disable` | Turn a process on or off |
| `POST /api/processes/{id}/config` | Change runtime settings (body `{"config": {...}}`) |

Operations a process does not support return `501`; an unknown ID returns `404`. Only `durable-memory-extraction` currently has runtime configuration (`verifierEnabled`); unrecognised keys are ignored.

> **Runtime state is not persistent.** `enable`, `disable` and `config` changes are held in memory and revert to the defaults after the processor restarts. Make permanent changes in configuration.

See the [API Reference](/docs/api/) for schemas.
