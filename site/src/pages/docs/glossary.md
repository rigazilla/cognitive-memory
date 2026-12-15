---
layout: ../../layouts/DocsLayout.astro
title: Glossary
---

Terms are listed alphabetically. For how they fit together, see [Concepts](/docs/concepts/).

**Admin event stream.** The gRPC stream on which Memory Service announces changes such as `entry.created`. The processor subscribes to it and reacts to what arrives. It does not accept data through it.

**Checkpoint.** A cursor saved in Memory Service that records the last event the processor handled. After a restart the processor resumes from it. Setting `cognition.checkpoint.reset-on-startup=true` resets it so all events are replayed. See [Configuration](/docs/configuration/#identity-and-checkpoint).

**Citation.** A pointer from an extracted memory back to the conversation entry that supports it. The verifier checks candidates against their citations.

**Cognition (layer).** The part of the system that uses LLMs to interpret what Memory Service stores. This project is that layer. Contrast with **substrate**.

**Confidence.** A score the LLM assigns to an extracted memory. The `confidence` resolution strategy uses it to pick a winner between contradicting memories.

**Contradiction.** Two memories of the same type that cannot both be true, for example "prefers Python" and "prefers Go". The processor marks the loser as superseded instead of deleting it. See [Processes](/docs/processes/).

**Debounce.** Waiting for a quiet period before acting, so a burst of messages is handled as one batch. The default quiet period is one minute, with a five minute upper bound.

**Dirty window.** The set of new, unprocessed entries for one conversation, held in memory while the debounce timer runs. When the window is due, it becomes a job.

**Entry.** One item in a Memory Service conversation, usually a user or assistant message.

**Evidence pack.** The transcript the LLM reads for one job: the relevant conversation entries, gathered from Memory Service. Currently it contains transcript entries only.

**Job.** One unit of work produced from a dirty window. It runs the pipeline: load transcript, extract, deduplicate, verify, write. Up to `cognition.scheduler.max-concurrent-jobs` jobs run at once.

**Memory.** A structured, durable record the processor writes back to Memory Service: a fact, preference, procedure, problem/solution or decision. Each one has content, a confidence, citations, timestamps and provenance.

**Namespace.** The path under which a memory is stored in Memory Service. For extracted memories it is `["user", <userId>, "cognition.v1", <type>]`.

**On-insert contradiction check.** The `contradiction-on-insert` process. It runs as part of every memory write and compares the new memory with its nearest neighbours.

**Process (cognitive process).** A named capability you can list and control through `/api/processes`, such as `durable-memory-extraction`. See [Processes](/docs/processes/).

**Profile consolidation.** Building a profile snapshot for one user from their extracted memories, triggered with `POST /api/consolidate/{userId}`.

**Provenance.** The record of how a memory was produced: which runtime and version, which conversation and entries, when. It makes every memory explainable. The `justify` endpoint returns it.

**Salience.** How worth keeping a message is. A rule-based scorer gives each message a score. Messages at or below the threshold (0.3 by default) are dropped before any LLM call, which saves cost. Greetings, thanks and very short messages score low. See [Configuration](/docs/configuration/#salience-filter).

**Store-all.** An optional baseline process, disabled by default, that stores every entry verbatim with no LLM. It exists to compare against extracted memories.

**Substrate.** The storage layer: Memory Service. It holds conversations, entries, memories and access control, and is the source of truth. Contrast with **cognition**.

**Superseded.** The status of a memory that lost a contradiction. It stays in storage, with a link to the memory that replaced it, so history is preserved.

**Verifier.** An optional second LLM pass that checks each extracted candidate against its citations and rejects unsupported ones. Controlled by `cognition.durable-memory-extraction.verifier.enabled`.
