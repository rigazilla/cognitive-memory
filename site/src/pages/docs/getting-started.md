---
layout: ../../layouts/DocsLayout.astro
title: Tutorial - your first memories
---

In about 15 minutes you will watch a conversation turn into structured, verified memories, see where each memory came from, and see a newer statement replace an older one.

## Before you start

You need both services running. Setup lives in the repository READMEs:

| Service | Port | Setup |
|---|---|---|
| Memory Service (stores everything, includes a chat UI) | `8082` API, `8080` chat UI | [`memory-service/README.md`](https://github.com/rigazilla/cognitive-memory/blob/main/memory-service/README.md) |
| Cognition Processor (this project, uses LLMs) | `8090` | [`cognition-processor-quarkus/README.md`](https://github.com/rigazilla/cognitive-memory/blob/main/cognition-processor-quarkus/README.md) |

You also need `curl` and `jq`, and an LLM for the processor (an OpenAI-compatible key by default, or Ollama).

> **How to think about it.** Memory Service is the source of truth and stores everything: raw conversations and memories. The Cognition Processor never receives data directly. It watches Memory Service, uses an LLM to decide what is worth remembering, and writes the result back. Read [Concepts](/docs/concepts/) for the full picture.

## Step 1: check the processor is connected

```bash
curl -s http://localhost:8090/q/health/ready | jq
curl -s http://localhost:8090/api/processes | jq '.[] | {id, state}'
```

The readiness check includes the gRPC connection to Memory Service. In the process list you should see `durable-memory-extraction` as `ENABLED` and `store-all` as `DISABLED`.

## Step 2: have a conversation

1. Open the chat UI at <http://localhost:8080>.
2. Log in as `alice` / `alice`.
3. Send these messages, one at a time:
   - `I work at Acme Corp as a senior engineer`
   - `I prefer Python over Java for scripting`
   - `We decided to use PostgreSQL for the new project`

Use full sentences. Very short messages and plain greetings ("hi", "ok", "thanks") are dropped on purpose by the [salience filter](/docs/concepts/#salience-filtering) and never reach the LLM.

## Step 3: watch it work

The processor waits for the conversation to go quiet (1 minute by default) before processing, so that one batch covers the whole exchange.

```bash
curl -s http://localhost:8090/api/processes/durable-memory-extraction | jq '.details'
```

Look at `eventsAccepted` (events received), `activeWindows` (conversations waiting for the quiet period) and `pendingJobs`. In the processor log you will see `Event #N received`, then job steps `[0/6]` to `[5/6]` and `Job completed successfully`:

```bash
tail -f cognition-processor-quarkus/logs/quarkus.log
```

## Step 4: read the memories

After about 70 seconds:

```bash
curl -s -X POST http://localhost:8082/admin/v1/memories/search \
  -H "X-API-Key: cognition-processor-key-123" \
  -H "Content-Type: application/json" \
  -d '{"namespace_prefix": ["user", "alice", "cognition.v1"]}' | jq
```

Send the API key in `X-API-Key` only. A Memory Service with OIDC enabled rejects `Authorization: Bearer <api-key>`.

You should see items whose namespace ends in `fact`, `preference` or `decision`, like this (abridged):

```json
{
  "namespace": ["user", "alice", "cognition.v1", "preference"],
  "key": "5b0c…",
  "value": {
    "content": "User prefers Python over Java for scripting",
    "confidence": 0.95,
    "citations": ["I prefer Python over Java for scripting"],
    "observed_at": "2026-11-24T10:02:11Z",
    "provenance": { "conversation_id": "…", "entry_ids": ["…"], "runtime_id": "cognition-processor-v1" }
  }
}
```

Exact wording and confidence depend on your LLM. If nothing appears, see [Troubleshooting](#troubleshooting).

## Step 5: ask "why do you believe that?"

Every memory records which conversation entries it came from. The justify endpoint expands them into the original messages:

```bash
curl -s http://localhost:8090/api/memories/<memory-id>/justify | jq
```

`<memory-id>` is the memory's UUID `id` as reported by Memory Service, which is not the same value as its `key`. The response contains `content`, `confidence`, `citations`, `conversation_id` and `source_entries` (role, text, time).

## Step 6: change your mind

Back in the chat UI send:

- `Actually, I now prefer Go over Python`

Wait about a minute and search again. The `contradiction-on-insert` process compares each new memory with similar existing ones. If the LLM judges them contradictory, the loser is not deleted; it is marked:

```json
"status": "superseded",
"superseded_by": "<key of the winning memory>",
"superseded_at": "…",
"contradiction_type": "preference_change",
"resolution_strategy": "recency"
```

and the winner gets a `supersedes` list. Whether two memories count as a contradiction is an LLM judgement, so results can vary. Agents reading memories should ignore items where `status` is `superseded`.

## Step 7: build a profile

Memories are individual statements. A profile snapshot is a consolidated summary of everything known about a user:

```bash
curl -s -X POST http://localhost:8090/api/consolidate/alice | jq
```

The snapshot is stored in Memory Service under the namespace `["user", "alice", "cognition.v1", "profile_context"]`. This process only runs when you call it.

## Step 8 (optional): compare with "store everything"

`store-all` is a baseline that saves every message verbatim without any LLM. It is useful for benchmarking what extraction adds:

```bash
curl -s -X POST http://localhost:8090/api/processes/store-all/enable | jq '.state'
curl -s -X POST http://localhost:8090/api/processes/durable-memory-extraction/disable | jq '.state'
```

Send a few messages and look under `["user", "alice", "cognition.v1", "verbatim"]`. To switch back, disable `store-all` and enable `durable-memory-extraction`. Enable/disable state is held in memory and resets when the processor restarts.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `eventsAccepted` stays at 0 | The processor is not connected. Check `/q/health/ready`, `MEMORY_SERVICE_API_KEY`, and that Memory Service is on `localhost:8082`. |
| Events arrive but no memories | Messages were filtered as low salience (short or greeting-like), the LLM key is missing or invalid, or the job failed. Check `logs/quarkus.log`. |
| Memories appear only after several minutes | The quiet period is 1 minute and a window is promoted after at most 5 minutes. See [Configuration](/docs/configuration/). |
| Contradiction errors in the log | The contradiction detector calls the same `memory` LLM as extraction, so check that model's reachability, quota and timeouts. Contradiction checks are best-effort and never block a write. |

## Next steps

- [Concepts](/docs/concepts/): how the pipeline, memory model and provenance work.
- [Cognitive processes](/docs/processes/): what each process does and how to control it.
- [Configuration](/docs/configuration/): tune the quiet period, salience filter and LLM providers.
- [API Reference](/docs/api/): every endpoint.
