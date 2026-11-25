---
layout: ../../layouts/DocsLayout.astro
title: Configuration
---

Every setting lives in `cognition-processor-quarkus/src/main/resources/application.properties` and can be overridden by an environment variable or a system property. Quarkus maps a property to an environment variable by upper-casing it and replacing `.` and `-` with `_`. For example, `cognition.scheduler.debounce-delay` becomes `COGNITION_SCHEDULER_DEBOUNCE_DELAY`.

The typed definitions, with defaults, are in the source: `CognitionConfig`, `MemoryServiceConfig` and `SalienceScorerConfig` under `src/main/java/io/github/rigazilla/memory/cognition/config/`. If this page and the code disagree, the code wins.

Durations use ISO-8601 (`PT1M` is one minute, `PT60S` is sixty seconds).

## What you must set

| Setting | Env var | Why |
|---|---|---|
| `memory-service.api-key` | `MEMORY_SERVICE_API_KEY` | No default. The processor cannot start without it. For the quickstart stack the key is `cognition-processor-key-123`. |
| LLM credentials | `COGNITION_OPENAI_API_KEY` (default provider) | The default provider is `openai`. Not needed if you use Ollama. |

Keep real keys in `.env` or `.env.docker` (both git-ignored). Never put them in `application.properties`. `env.example` is the template.

## Memory Service connection

| Property | Default | Notes |
|---|---|---|
| `memory-service.grpc.host` | `localhost` | gRPC endpoint of Memory Service. |
| `memory-service.grpc.port` | `8082` | In the Docker Compose stack, internal 8080 is published as 8082. |
| `memory-service.api-key` | none (required) | Sent as the API key on every call. |
| `memory-service.client-id` | `cognition_processor` | Sent as the `x-client-id` header. Memory Service must treat this client as an admin client. |

## Identity and checkpoint

| Property | Default | Notes |
|---|---|---|
| `cognition.worker.id` | `cognition_processor` | Scopes the checkpoint. Must match the client id tied to the API key in Memory Service. |
| `cognition.runtime.id` | `cognition-processor-v1` | Stamped into each memory's provenance and saved with the checkpoint. |
| `cognition.runtime.version` | `1.0.0-SNAPSHOT` | Same as above. |
| `cognition.checkpoint.reset-on-startup` | `false` | `true` replays all events from the start on every boot. Use it to re-extract from history, then set it back to `false`. |

The checkpoint is stored in Memory Service, so a restart resumes where the processor stopped.

## Debounce scheduler

Events are grouped into per-conversation windows. See [Concepts](/docs/concepts/#the-pipeline).

| Property | Default | Meaning |
|---|---|---|
| `cognition.scheduler.debounce-delay` | `PT1M` | Quiet time after the last event before a window becomes a job. |
| `cognition.scheduler.max-batch-age` | `PT5M` | A window is promoted after this long even if events keep arriving. |
| `cognition.scheduler.max-batch-entries` | `24` | Maximum entries in one processing batch. |
| `cognition.scheduler.max-checkpoint-windows` | `1000` | Maximum dirty windows kept between checkpoints. |
| `cognition.scheduler.max-concurrent-jobs` | `8` | Conversations processed in parallel. |

For a demo, `COGNITION_SCHEDULER_DEBOUNCE_DELAY=PT10S` makes memories appear sooner. The cost is more, smaller LLM calls.

## Salience filter

Controls which messages are dropped before any LLM call. All keys are optional. See [Concepts](/docs/concepts/#salience-filtering).

| Property | Default | Meaning |
|---|---|---|
| `salience.enabled` | `true` | `false` passes every event through unscored. |
| `salience.threshold` | `0.3` | A score must be strictly greater than this to be kept. Range 0.0 to 1.0. |
| `salience.min-length` | `10` | Messages shorter than this score 0.1 and are dropped. |
| `salience.metrics.enabled` | `true` | Track kept and filtered counts and the score distribution. |
| `salience.pattern.greeting-enabled` | `true` | Drop standalone greetings. |
| `salience.pattern.acknowledgment-enabled` | `true` | Drop "ok", "got it" and similar. |
| `salience.pattern.farewell-enabled` | `true` | Drop "bye", "see you" and similar. |
| `salience.pattern.filler-enabled` | `true` | Drop "um", "hmm" and similar. |
| `salience.pattern.thanks-enabled` | `true` | Drop "thanks", "thank you" and similar. |
| `salience.pattern.greetings`, `.acknowledgments`, `.farewells`, `.fillers`, `.thanks` | English term lists | Comma-separated. Supplying one **replaces** the built-in list, it does not add to it. Use these for other languages. |
| `salience.keywords.list` | not set | Comma-separated keywords that raise salience. Highest priority. Overrides the file and the bundled list. |
| `salience.keywords.file` | not set | Path to a file, one keyword per line (`#` comments allowed). Used instead of the bundled list. If unreadable, a warning is logged and the bundled list is used. |

Example for a Spanish and English deployment:

```properties
salience.pattern.greetings=hi,hello,hola,buenos dias
salience.keywords.list=error,bug,deploy,despliegue
```

## LLM provider and model

Extraction, verification, contradiction detection, profile consolidation and metadata extraction all call the same named LangChain4j model, `memory`. Changing it changes all of them.

| Property | Default | Notes |
|---|---|---|
| `quarkus.langchain4j.memory.chat-model.provider` | `openai` (env `COGNITION_MEMORY_MODEL_PROVIDER`) | `openai`, `ollama` or `vertex-ai-gemini`. |
| `quarkus.langchain4j.openai.memory.base-url` | `https://api.openai.com/v1` (env `COGNITION_OPENAI_BASE_URL`) | Any OpenAI-compatible endpoint works. |
| `quarkus.langchain4j.openai.memory.api-key` | env `COGNITION_OPENAI_API_KEY` | No default. |
| `quarkus.langchain4j.openai.memory.chat-model.model-name` | `gpt-4o` (env `COGNITION_OPENAI_MODEL_NAME`) | |
| `quarkus.langchain4j.openai.memory.chat-model.temperature` | `0.1` | Low, for stable extraction. |
| `quarkus.langchain4j.openai.memory.chat-model.max-completion-tokens` | `8192` | |
| `quarkus.langchain4j.openai.memory.timeout` | `120s` | |
| `quarkus.langchain4j.ollama.memory.base-url` | `http://localhost:11434` | Used when the provider is `ollama`. |
| `quarkus.langchain4j.ollama.memory.timeout` | `120s` | |

To use Ollama:

```bash
COGNITION_MEMORY_MODEL_PROVIDER=ollama
```

`application.properties` does not set an Ollama model name. Set one explicitly, for example `quarkus.langchain4j.ollama.memory.chat-model.model-id=llama3.2`. Small local models sometimes return empty or low-quality extractions, so prefer a larger model if results look thin.

`quarkus.langchain4j.*.log-requests` and `log-responses` are `true` by default, which writes prompts and responses (including conversation text) to the log. Turn them off if logs leave a trusted environment.

## Extraction and verification

| Property | Default | Notes |
|---|---|---|
| `cognition.durable-memory-extraction.verifier.enabled` | `true` | When `false`, the second LLM call that checks each candidate against its citations is skipped and every candidate is treated as verified. Cheaper, less strict. Can also be changed at runtime with `POST /api/processes/durable-memory-extraction/config`. |

## Contradictions

| Property | Default | Notes |
|---|---|---|
| `cognition.contradiction.neighbours` | `5` | Similar existing memories checked per new memory. Lower is cheaper, higher catches more. |
| `cognition.contradiction.max-memories-per-namespace` | `50` | Cap for the manual `contradiction-resolution` pass. It compares pairs, so cost grows quickly. |
| `cognition.contradiction.llm.*` | `ollama`, `llama3.2`, `0.1`, `512`, `PT60S` | **Informational only.** The detector is bound to the `memory` model above. These values appear in process inspection output but do not select the model. |

## LLM retries and throttling

| Property | Default | Notes |
|---|---|---|
| `cognition.llm.retry.max-attempts` | `3` | Attempts per LLM call on transient failures (timeout, 429, 503). `1` disables retry. |
| `cognition.llm.retry.initial-delay-ms` | `1000` | First back-off. Doubles each attempt. |
| `cognition.llm.retry.max-delay-ms` | `30000` | Back-off cap. |
| `cognition.llm.backfill.inter-call-delay-ms` | `0` | Pause between LLM calls in backfill loops. Use 200 to 500 for rate-limited endpoints. |

Only an individual LLM call is retried. If a job still fails, it is logged and dropped. It is not re-queued.

## HTTP, CORS and logging

| Property | Default | Notes |
|---|---|---|
| `quarkus.http.port` | `8090` | Management REST API. |
| `quarkus.http.cors.origins` | `http://localhost:8082` (env `COGNITION_CORS_ORIGINS`) | Origins allowed to call the API from a browser. |
| `quarkus.log.level` | `INFO` | The `io.github.rigazilla.memory`, `dev.langchain4j` and `io.quarkiverse.langchain4j` categories are `DEBUG`. |
| `quarkus.log.file.path` | `logs/quarkus.log` | Console logging stays on. |

## Per-process and per-resource overrides (not yet applied)

`CognitionConfig` also accepts a layered resource contract:

```properties
cognition.secrets.provider=env
cognition.resources.default.llm.provider=ollama
cognition.resources.default.llm.model=llama3.2
cognition.process.durable-memory-extraction.resources.verifier.llm.model=llama3.2:70b
```

Supported groups are `llm`, `api`, `database` and `cache`, with `*-ref` keys such as `api-key-ref` for secrets. The design is in `DONE/017-resource-configuration-system.md`.

At the time of writing, these keys are parsed and validated but nothing in `src/main` reads them to build a model, so they have no effect on which model runs. To change models today, use `quarkus.langchain4j.*`. Check this against the code before relying on it.

## Not set through the processor

These belong to Memory Service and are only referenced here. They are not verified against the Memory Service repository from this documentation.

- The API key registration for `cognition_processor` (`MEMORY_SERVICE_API_KEYS_COGNITION_PROCESSOR` in `application.properties` comments).
- The admin role for the client (`MEMORY_SERVICE_ROLES_ADMIN_CLIENTS`).
- Embedding settings (`MEMORY_SERVICE_EMBEDDING_*` in `env.example`), which Memory Service uses for semantic search.
