# Ingestion performance and LLM budget

> This page records engineering guidance for PR03–PR05. The microbenchmark below is a design-review measurement, not production acceptance evidence.

## Design conclusion

The envelope → observation → payload model is appropriate for governed learning when used selectively.

Its pure TypeScript operations are lightweight. The primary scaling concerns are metadata amplification, repeated large-payload processing, database writes, embeddings, optional LLM extraction, and synchronous scheduling.

The contracts should remain internal infrastructure behind a small caller-facing API.

## Competitor patterns

| Product | Caller-facing model | Processing behind the API |
|---|---|---|
| Mem0 | Messages, entity IDs, optional metadata | Default LLM extraction; managed asynchronous processing |
| Zep/Graphiti | Text or JSON episodes | Entity/fact extraction, graph resolution, enrichment, and optional concurrency |
| Letta | Memory blocks or archival content with tags | Prompt-visible blocks or vector-backed archival retrieval |
| LangGraph | Namespace, key, JSON value | Persistent storage with optional embeddings and semantic search |

References:

- [Mem0 add operation](https://docs.mem0.ai/core-concepts/memory-operations/add)
- [Mem0 asynchronous Add API](https://docs.mem0.ai/api-reference/memory/add-memories)
- [Graphiti quick start](https://help.getzep.com/graphiti/getting-started/quick-start)
- [Graphiti concurrent ingestion](https://help.getzep.com/graphiti/core-concepts/concurrent-ingestion)
- [Letta memory blocks](https://docs.letta.com/v1-sdk/memory/memory-blocks/)
- [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory)

These products expose simpler inputs while placing extraction and storage complexity behind their services. OptionMemory additionally models replay, consent, concrete procedural evidence, approval, and release authority.

## PR01B pure-contract microbenchmark

Measured against PR #20 head `9ca2bff` using local Windows/Node 24 synthetic inputs:

| Operation | Average |
|---|---:|
| Small observation: normalization, hashing, creation, validation, persistence check, replay comparison | 13.75 μs |
| Same path with an 8 KB trajectory | 36.60 μs |
| 64 KB document envelope: hashing, creation, validation, replay comparison | 104.57 μs |

These measurements exclude database, network, embeddings, and LLM work.

The small observation grew from 283 bytes to 824 bytes as serialized JSON, adding approximately 541 bytes. Metadata amplification matters more than contract CPU cost at high volumes.

## Engineering requirements

### PR03A/B — connectors and ingestion

- Callers supply source and scope; connectors construct envelopes internally.
- Reference-only documents stop at DocumentProjection.
- Expensive extraction and classification run asynchronously.
- Queue depth, concurrency, backpressure, retry, and batch behavior are explicit.
- Replay detection prevents duplicate classification, LLM calls, embeddings, projections, and writes.
- Large content uses `payload_ref` according to a documented size policy.
- Raw and normalized copies are both retained only when required.
- Metrics cover source bytes, envelope bytes, stage duration, queue lag, replay count, and avoided downstream work.

### PR04A/B — learning scheduler

- Classification, optional extraction, evaluation, and LLM calls have bounded concurrency.
- Processed envelopes and candidate versions create no duplicate learning work.
- Ordinary memory recall performs no synchronous extraction or evaluation.
- Pending triggers, prompts, and evaluations have explicit limits.
- Metrics show how many envelopes become observations, candidates, evaluations, and releases.

### PR05A/B — performance acceptance

Use realistic workloads to measure:

- p50 and p95 ingestion latency.
- Throughput by source type.
- Stored-byte/source-byte amplification.
- Memory use and temporary copies for large payloads.
- Queue lag under sustained ingestion.
- Interactive agent latency during background ingestion.
- Replay cost and avoided expensive downstream work.
- Restart and recovery without duplicate processing.

Production budgets must be established from these end-to-end workloads rather than from the pure-contract microbenchmark alone.

## LLM-call budget

The deterministic no-LLM path is mandatory.

Expected model usage:

| Path | LLM usage |
|---|---|
| Reference-only DocumentProjection | None |
| Deterministic CSV/JSONL or trajectory mapping | None |
| Duplicate replay | No new extraction call |
| Deterministic unknown/insufficient result | None |
| Fixed-rule propagation and structural filtering | None |
| Fixed Option flow execution, including deterministic branches and resume | None |
| Dynamic task-Planner selection, decomposition, or unscripted recovery | Host inference may be required; measured separately from fixed flow |
| Optional policy extraction or merge proposal | Bounded |
| NL Option fulfillment | Host inference required |
| Agent-based native evaluation | Model calls may be required |

The expected ingestion advantage comes from selective routing, deterministic mapping, and deduplication—not from the metadata fields alone.

Record:

- LLM calls per envelope by source and route.
- Percentage of envelopes completed with zero LLM calls.
- Calls avoided by replay detection.
- Calls used for optional extraction and merging.
- Calls used for NL fulfillment and native evaluation.
- Fixed-flow executions and resumes, whose LLM-call count must remain zero.
- Dynamic Planner calls by selection, decomposition, and unscripted recovery, kept separate from fixed-flow and ingestion measurements.
- Unknown/insufficient rates, ensuring lower cost does not hide lost mapping coverage.

Lower ingestion LLM usage does not establish lower total agent-model usage. Native evaluation and NL execution remain separate budget categories.
