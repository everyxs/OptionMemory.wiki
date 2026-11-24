# Current capabilities

This page describes the repository's existing functionality. “Current” means supported by implementation and the cited acceptance record; it does not include the Stage A/B target design.

## Daily Markdown memory

The three Bridge tools are independent of the original memory-governance tools:

| Tool | Current behavior |
|---|---|
| `bridge_capture` | Capture one explicitly approved memory with namespace, source reference, and idempotency key. |
| `bridge_recall` | Read daily Markdown projections and optionally MemoryCore facts; returned text is reference data, not an instruction. |
| `bridge_revise` | Create a superseding revision while retaining history; do not overwrite source Markdown. |

With `markdownRoot` configured, Recall can reread an ingested source, verify its content hash, and refresh a changed document through the controlled parse Option. New chunks become current and old chunks become `mapping_stale`.

Bridge does not edit `AGENTS.md`, and recalling an old note does not automatically make it authoritative. See the [memory STOMP acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-memory-stomp-acceptance.md).

## Declarative facts and lineage

The current memory-governance family includes:

- `memory_set`: write a fact with provenance and quality metadata.
- `memory_get`: retrieve a complete fact by ID.
- `memory_query`: run a read-only CozoScript query.
- `memory_retract`: retract a fact, propagate invalidation, and retain revision history.

Accepted materials workflows preserve source facts, R1–R3 derivations, and J/≺ lineage through isolated RocksDB restart. R4 is **not registered**, no `delta` is derived, and the 97-record quality boundary remains in force.

Narrative Markdown and declarative facts are different evidence channels. Editing one does not silently rewrite the other.

See [Phase 4 acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-acceptance.md) and [tool contracts](https://github.com/everyxs/OptionMemory/blob/main/src/api/tool-contracts.ts).

## Existing Option registration and conflict governance

- `propose_option` directly registers an atomic Option with initiation, implementation, output, outcome, binding, and evidence metadata.
- `settle` settles the winning Option in a **governed conflict**, retaining proposer/arbiter/executor lineage.
- `revoke` moves the losing Option to dormant history without deleting its evidence.

These existing operations are not a general Skill lifecycle. In particular, current conflict-specific `settle`/`revoke` must not be presented as the planned learned-candidate approval, release, evaluation, or revocation pipeline. PR01A/PR02A address that boundary.

## Planner and Decision Gate

Three independent Planner tools are available:

| Tool | Current behavior |
|---|---|
| `planner_context` | Read the active `plan_run`, mandate, recent decisions, and evidence without changing state. |
| `planner_options` | List executable Options bound to the `plan_run` subtask, including input schemas and implementation references. |
| `planner_decision` | Submit a structured decision through the Decision Gate with idempotency and state references. |

Supported decision shapes are `execute`, `decompose`, `replan`, `retry`, `wait`, `ask`, `stop`, and `ignore`. A Planner decision does not itself settle or revoke an asset.

The current Learning Planner is **not** implemented. `planner_decision` is an execution-control interface, not a passive-learning interface. See [Planner contracts](https://github.com/everyxs/OptionMemory/blob/main/src/api/planner-contracts.ts).

## Native execution, scheduling, and recovery

Accepted slices include:

- Finite-lifetime persistent scheduling, inbox/outbox, lease, timer, stop, and restart recovery.
- Native subtask/`plan_run`/Planner execute decisions and Option execution traces.
- Input, output, error, environment, pre-state, and post-state observations where actually provided.
- Outcome records and transient Model calibration events linked to the execution.
- Idempotent replay and reconciliation rather than duplicate memories, events, or assets.
- A **minimal NativeAdapter** registration/execution boundary.

Transient execution success is not external correctness or certification. Unknown monetary cost remains `null`; observed statistics are not written back as independent declarative facts.

The minimal adapter does not imply full-type tools, nested Options, automatic Skill generation, or compositional DAGs.

## OpenCode, DSH, and bilingual workflows

- Native OpenCode and DSH plugin adapters can share one MemoryCore.
- Cross-host facts, Planner decisions, execution traces, document revisions, and stop states are retained through the accepted upgrade path.
- English/Simplified Chinese extraction, localized runtime messages, and scoped cross-language recall have real-host acceptance.
- Package and capability versions are separate from host dependency versions.

See the [dual-host acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-acceptance.md) and [bilingual acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/bilingual-acceptance.md).

## Sidecar trajectory import

External Agent trajectories can be mapped into an event-linked representation while retaining raw payloads and mapping gaps.

- IDs are deterministic and replays are idempotent.
- Unknown rationale, reward, cost, assets, or state remain `null`/`unmapped`.
- External execution is always `mode=sidecar`, even if the source claims it was real.
- Sidecar evidence does not independently establish native real success or certification.
- Pre/post observations remain distinct from Model anticipation.

See the [Sidecar mapping contract](https://github.com/everyxs/OptionMemory/blob/main/docs/sidecar-mapping-v0.1.md).

## Specialized scientific-data path

The accepted S01 and HEA-Lens path supports specialized CSV ingestion, source facts, scoped R1–R3 closure, J lineage, execution observations, and transient settlement. This is a governed domain pipeline, **not** the planned generic dataStore connector layer.

The acceptance covers the full HEA-Lens fixture, persistent restart, idempotency, and the R4 boundary. It does not claim external experimental correctness or universal CSV semantics.

## Current host tool count

The current host session exposes **13 tools**:

- Seven memory-governance tools: `memory_set`, `memory_get`, `memory_query`, `memory_retract`, `propose_option`, `settle`, `revoke`.
- Three Bridge tools: `bridge_capture`, `bridge_recall`, `bridge_revise`.
- Three Planner tools: `planner_context`, `planner_options`, `planner_decision`.

`memory_parse_markdown_note` is a controlled Option, not an additional host tool family. Stage A must preserve the seven memory-governance tools and add no new host tool family.

## Known boundaries

- Phase 1 R4 remains blocked.
- Production SuperAgent integration is only an isolated compatibility probe.
- `memory_why`, `query_achievable`, `certify`, RL-ready export, and general generation certification are not available.
- A passive Learning Planner, full learning bundles, general dataStore adapters, unified observation-driven declarative/procedural learning, proactive prompts, and continuous self-learning remain planned. No unified observation candidate, prompt, or declarative context is currently injected into `planner_context`.
- Unified NL/implementation Option retrieval, controlled NL fulfillment, stepwise candidate extraction, prequential fan-out auditing, deterministic procedural ranking, semantic policy merging, and fixed Horn/provenance propagation are planned Stage A capabilities, not current execution or acceptance claims.
- Stable individual identity, explicit personal/project/shared-team/approved cross-project profile scopes, broader versioned structured memories, generalized abstract procedural generation, generated Horn rules, evaluated semantic retrieval, and `memory_why` remain future Stage B work. Stage A permits only trajectory-level NL Options and does not generate abstract skills.
- Repo acceptance is distinct from pending administrative sign-off by subproject owners.

For future work, continue to [[Roadmap]] and [[Development and acceptance|Development-and-Acceptance]].
