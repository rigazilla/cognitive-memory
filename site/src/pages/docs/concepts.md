---
layout: ../../layouts/DocsLayout.astro
title: Concepts
---

## Two layers

| Layer | Role |
|---|---|
| **Memory Service** (substrate) | Source of truth. Stores everything: conversations, entries, memories, and access control. No LLM involved in storing. |
| **Cognition Processor** (this project) | The layer with LLMs. Reads what Memory Service stores, decides what is worth remembering, verifies it, and writes derived memories back with provenance. |

The processor is a **passive listener**. Nothing is ingested through it: agents and applications talk to Memory Service, and the processor reacts to the events Memory Service emits. Its REST API (port `8090`) is for management and inspection only.

```mermaid
flowchart LR
  A[Agent / app] -->|conversations| MS[(Memory Service)]
  MS -->|gRPC event stream| CP[Cognition Processor]
  CP -->|read transcript| MS
  CP <-->|extract, verify, detect contradictions| LLM[LLM provider]
  CP -->|derived memories + provenance| MS
  A -->|search memories| MS
```

Because derived memories live in Memory Service, they inherit its access control, and any agent that can search Memory Service can use them.

## The pipeline

```mermaid
flowchart LR
  E[Event] --> S{Salience filter}
  S -- dropped --> X[Ignored]
  S -- kept --> W[Dirty window<br/>per conversation]
  W -- quiet period or max age --> J[Job queue<br/>one job per conversation at a time]
  J --> T[Load transcript]
  T --> EX[Extract - LLM]
  EX --> D[Deduplicate vs existing]
  D --> V[Verify citations - LLM]
  V --> WR[Write to Memory Service]
  WR --> C[Contradiction check - LLM]
```

1. **Event.** Memory Service emits an event when an entry is created. The processor subscribes over a gRPC stream and records a **checkpoint** (cursor) in Memory Service, so it resumes after a restart without reprocessing.
2. **Salience filter.** Low-value messages are dropped before any LLM call. See [below](#salience-filtering).
3. **Dirty window.** Events for the same conversation are grouped. A window becomes a job after a quiet period (default 1 minute) or when it reaches a maximum age (default 5 minutes), covering at most 24 entries per batch.
4. **Job.** Jobs run per conversation (one at a time per conversation, in parallel across conversations, up to 8 by default).
5. **Job stages.** For each job the processor:
   - loads the conversation owner and transcript;
   - **extracts** candidate memories with an LLM (each with a type, content, confidence and citations);
   - **deduplicates** candidates against the user's existing memories (updating or merging where appropriate);
   - **verifies** that each candidate is supported by its citations (an LLM call that can be turned off);
   - **writes** the verified memories to Memory Service.
6. **Contradiction check.** After each write, `contradiction-on-insert` compares the new memory with similar existing ones and marks the loser as superseded.

## Memory types

`durable-memory-extraction` produces five types: `fact`, `preference`, `procedure`, `problem_solution` and `decision`. The optional `store-all` baseline writes `verbatim`.

## Memory model

Each derived memory is one item in Memory Service:

- **Namespace**: `["user", <userId>, "cognition.v1", <type>]`. The user is the conversation owner. Profile snapshots use the type `profile_context`.
- **Key**: a UUID (a merged duplicate keeps the key of the memory it updates).
- **Value** (fields written by the processor):

| Field | Meaning |
|---|---|
| `content` | The memory text. |
| `confidence` | Extraction confidence, 0 to 1. |
| `citations` | Quotes from the conversation that support it. |
| `observed_at`, `effective_at` | When the statement was made and when it applies. |
| `expires_at` | Always null today (reserved). |
| `provenance` | Where it came from: `conversation_id`, `entry_ids`, `event_cursors` (first and latest), `batch_trigger`, `runtime_id`, `runtime_version`, `processed_at`, plus evidence hashes when available. |
| `status`, `superseded_by`, `superseded_at`, `contradiction_type`, `resolution_strategy` | Present on a memory that has been superseded. |
| `supersedes` | Present on a winner: keys of the memories it replaced. |

`content`, `type`, `observed_at` and `effective_at` are also indexed for search.

## Provenance and justification

Every memory carries the conversation and entry IDs it was derived from, the runtime that produced it, and the processing time. `GET /api/memories/{memoryId}/justify` expands the entry IDs into the original messages so you can audit why a memory exists. This is what makes outputs **reviewable**: you can always trace a memory back to the stored conversation it came from. Because Memory Service keeps the raw conversations, events can also be replayed by resetting the checkpoint (`cognition.checkpoint.reset-on-startup=true`), which makes the processor reprocess the event stream from the beginning.

## Salience filtering

Before extraction, each event's text is scored from 0 to 1:

- **Low**: standalone greetings, acknowledgments, farewells, filler words and thanks; messages shorter than `salience.min-length` (10 characters by default).
- **High**: messages containing configured keywords (technical terms, preferences, decisions, procedures).
- Everything else is scored by length and content.

Events scoring at or below `salience.threshold` (0.3) are dropped. Events with no text always pass through. The check runs when the event arrives and again when evidence is assembled. See [Configuration](/docs/configuration/#salience-filter) to tune or localize it.

## Contradictions

When two memories conflict, the LLM classifies the conflict and a strategy decides the winner:

| Type | Example |
|---|---|
| `preference_change` | "prefers Python" then "prefers Go" |
| `identity_change` | "works at Acme" then "works at Beta Inc" |
| `state_change` | "uses VSCode" then "uses IntelliJ" |
| `semantic_conflict` | the same topic in mutually exclusive terms |

| Strategy | Winner |
|---|---|
| `recency` | The most recently observed memory; the older is superseded. |
| `confidence` | The higher-confidence memory. |
| `coexistence` | Neither; both are valid in different contexts. |

Superseded memories are kept and marked, never deleted. Consumers should skip items with `status: superseded`.

## Cognitive processes

Each capability is a managed process with a stable ID, a state (`ENABLED` or `DISABLED`), and live statistics. You can list, inspect and control them at runtime. See [Cognitive processes](/docs/processes/).

## What it deliberately does not do

- It does not ingest data or replace Memory Service APIs.
- It does not bypass access control: derived memories are written back into Memory Service under the owning user.
- It is not tied to one LLM provider or prompt; models are configurable and prompts live in `src/main/resources/prompts/`.
