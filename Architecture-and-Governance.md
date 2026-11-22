# Architecture and governance

OptionMemory separates source documents, declarative knowledge, procedural assets, execution events, and host authority. The goal is to make memory traceable and execution governable rather than treating every recalled string as an instruction.

## Component view

```text
OpenCode / DSH
  │
  ├─ Seven memory-governance tools
  ├─ Three Bridge tools
  └─ Three Planner tools
             │
             ▼
OptionMemory services and controlled execution
  │
  ├─ Document projections and revision chains
  ├─ Facts + rules + J/≺
  ├─ Subtask → Option → Model → Planner bindings
  ├─ plan_run / Planner / Option / Model events
  └─ OptionExecutor + finite-lifetime scheduler + recovery
             │
             ▼
       mnestic + RocksDB
```

Mem is an isolated test backend, not the persistent production store. CozoScript is centralized in `src/memory/mnesticClient.ts`; higher-level services expose the business operations.

## Authority boundaries

| Content or state | Authority |
|---|---|
| Raw Markdown, Skill packages, source files, file history | Filesystem and Git |
| Facts, Option/Model/Planner assets, events, J/≺, revisions | MemoryCore |
| Host session and native question/permission state | OpenCode or DSH |
| External trajectory payload and external IDs | Original source plus retained Sidecar raw record |
| Derived indexes and projections | Rebuildable representations, not a second source of truth |
| SuperAgent Source/Ticket/Mandate/Assignment/Attention/Outbox | Stage B only; not current production authority |
| Local/remote raw datasets and physical cursors | Planned dataStore connectors and snapshots, not MemoryCore |

A document projection is not automatically a declarative fact. A fact is not automatically an executable Option. An Option proposal is not automatically authorization to execute.

## Native STOMP evidence chain

STOMP is the project label for the native governed-memory execution chain; it is not another database or queue.

```text
subtask_event
  → plan_run
  → Planner execute decision
  → option_event
  → input/output/error/environment observations + outcome
  → Model anticipation/critique/drift/calibration events where supported
  → linked J/≺ and revision evidence
```

Important distinctions:

- `projection_loaded` is not an execution outcome.
- Denial and cancellation are not success.
- Anticipated state is a Model hypothesis, not an observed post-state.
- Observed success is not external correctness or certification.
- Unknown values remain `null` or `uncalibrated`; they are not replaced with zero or generated explanations.

See the [native STOMP acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-memory-stomp-acceptance.md) and [event schema](https://github.com/everyxs/OptionMemory/blob/main/docs/planner-event-schema-v0.2.md).

## Evidence modes

| Mode | Meaning |
|---|---|
| `real` | Native execution through the accepted execution chain. |
| `simulated` | Explicitly simulated execution, not native real evidence. |
| `sidecar` | Imported historical/external trajectory evidence; remains isolated even if its source claims real execution. |

The mode must not change silently during import, replay, or projection. Sidecar preserves raw payloads, unmapped fields, and unknowns rather than fabricating missing assets or rationale.

## Memory channels

### Citations and narrative evidence

Markdown capture/revision creates documents and projections with source references and revision history. Recall returns non-instructional evidence. Source changes can refresh projections without editing the original document.

### Declarative assertions

Facts and rules use the existing evidence and revision path. Revision/retraction preserves J/≺ and propagates invalidation. A Markdown statement cannot silently overwrite an independent fact.

### Procedural authority

The current API supports direct Option registration and conflict-specific settlement/revocation. The planned general lifecycle adds a separate candidate → approval → package/mandate gate → registration → execution → evaluation → release/revoke path for learned Skill-like capabilities.

The future registration gate asks **“may this capability be admitted or run?”** It does not replace the declarative truth/evidence gate.

## Current execution governance

- A `plan_run` carries its mandate and state references.
- `planner_options` exposes only currently executable bound Options.
- `planner_decision` submits one structured decision through the Decision Gate.
- OptionExecutor records actual observations and outcomes.
- Persistent scheduler state supports bounded leases, stop, restart, and recovery.
- Runtime stop/ignore/replan is not the same operation as permanently revoking an asset.

The current `settle` and `revoke` host tools govern conflicts; they are not a complete Skill lifecycle.

## Planned learning architecture

Stage A adds **internal services and contracts**, not another host tool family:

```text
Native real usage ───────────────────────────────┐
                                                ▼
                                      Native STOMP evidence
                                                │
Local/remote evidence → dataStore → S7 envelope   │
                                      │         │
                                      └─────────┤
                                                ▼
                                      Observation context
                                                ▼
                       Learning Planner: compatible task signatures
                                                ▼
                         subtask + Option + Model candidate
                                                ▼
                              approval + registration gate
                                                ▼
                         S8 independent held-out evaluation
                                                ▼
                       settle/release, revise, or revoke
```

dataStore is a semantic evidence adapter, not a second MemoryCore or Planner. Native activity does not require a dataStore round trip. External evidence retains its mode and source authority.

### Planned declarative preference context

Lightweight personalization reuses the declarative-evidence lane rather than adding a preference-learning subsystem:

```text
Host feedback / S7 trajectory envelope
  → source-specific mapper → FactCandidate
  → S6 controlled ingestion + existing ν-gate
  → ordinary facts + J/≺
  → bounded live read through planner_context
```

Only explicit durable preferences and explicitly confirmed inference may become eligible `status="in"` facts. Unconfirmed candidates and `out`, `archived`, `contested`, superseded, unrelated, or out-of-scope facts are excluded. Observation requires opt-in, namespace isolation, inspection, correction, disablement, retention, and erasure. Agent output/actions cannot confirm themselves, and influenced feedback cannot independently strengthen the same preference.

Preference selection uses validated `subtasks.context.namespace`; missing or ambiguous namespace produces an empty projection. Only allowlisted structured fields are injected. Raw host/S7 payloads, secrets, arbitrary personal profiles, and cross-namespace content remain outside Planner context.

Mandate, explicit project/safety rules, and Decision Gate remain non-overridable. Preferences cannot create Options/Models, change budgets/effects/mandates, authorize execution, modify `AGENTS.md`, add tools or decision types, or suppress a required decision. The preference-context hash binds the exact injected fact/version references and policy/namespace inputs to Planner audit; stale context blocks before decision/execution side effects. It does not claim complete Planner-state reproducibility.

This is a planned Stage A capability, not a current feature. No preference relation, schema 15, separate lifecycle, confidence model, learner, shadow profile, or S8 held-out Skill evaluation is introduced.

## Security and privacy invariants

- Isolate test storage and Markdown roots from production.
- Constrain file roots, symlinks, namespaces, and sensitive paths.
- Keep credentials and excluded content out of projections, logs, fixtures, and evidence packages.
- Do not automatically modify `AGENTS.md` or host profiles.
- Do not turn recalled content into new instructions or expanded mandates.
- Candidate implementation code is untrusted; approval and hashes do not replace review, sandboxing, and least privilege.
- Personal-memory retention and erasure require explicit policy rather than unlimited-retention assumptions.

For the target design, see the [dual-track handbook](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md). Current accepted behavior remains defined by code and acceptance evidence, not by this planned diagram.
