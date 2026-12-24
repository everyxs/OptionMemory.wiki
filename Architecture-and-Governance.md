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

For the plain-language envelope/payload model and scenario-specific flows, see [[Evidence intake and observations|Evidence-Intake-and-Observations]].

### Planned unified observation and learning

The architecture uses one validated observation intake for declarative and procedural learning rather than adding a preference-learning subsystem:

```text
Real observation → authority/privacy/namespace/evidence-mode validation
→ S7 EvidenceEnvelope → deterministic source-specific classification
→ declarative: FactCandidate → S6/ν-gate → facts + J/≺
→ procedural: S1 candidate → full bundle → approval + independent evaluation + registration → Option/Model
```

All real observations may enter validation, but only relevant validated observations produce candidates. Authorized non-personal operational evidence may be collected passively without an additional opt-in. Personal or behavioral evidence requires opt-in and a stable `principal_id` before persistent observation or candidate storage; pre-consent processing is transient.

Classification is `declarative | procedural | mixed | unknown | insufficient`. Mixed observations produce separate components with shared source references but no shared authority. Unknown or insufficient patterns remain unmapped or return `need_more_evidence`; never invent a classification, confidence, scope, or task signature. The initial classifier is deterministic and records its version and evidence references.

Proactive prompts use existing Planner `ask`, `wait`, and `replan` decisions and host approval/event paths. Prompt IDs are deterministic over candidate ID, prompt kind, and principal ID. Prompts are bounded, idempotent, dismissable, and evidence-linked. A prompt response is new evidence or approval input only—it never grants truth, approval, execution, or certification. Personal consent must precede persistent observation; prompts cannot bypass ν-gate, registration, independent evaluation, or Decision Gate.

Only relevant `status="in"` declarative memories enter bounded `declarative_context`; candidates and `out`, `archived`, `contested`, superseded, unrelated, or out-of-scope memories are excluded. Missing or ambiguous namespace or principal identity produces no personal projection. Raw host/S7 payloads, secrets, arbitrary personal profiles, and cross-namespace/principal content remain outside Planner context.

Mandate, explicit project/safety rules, and Decision Gate remain non-overridable. Observations and prompts cannot create Options/Models, change budgets/effects/mandates, authorize execution, modify `AGENTS.md`, add tools or decision types, or suppress a required decision. The declarative-context hash binds exact injected fact/version references and policy/namespace/principal inputs to Planner audit; stale context blocks before decision/execution side effects. It does not claim complete Planner-state reproducibility.

This is a planned Stage A capability, not a current feature. No observation relation, schema 15, separate lifecycle, confidence model, learner, shadow profile, combined admission gate, or new host tool family is introduced.

### Concrete trajectory reuse

The primary learning path reuses concrete verified trajectories and existing implementations rather than generating abstract skills in Stage A:

```text
Concrete verified trajectory
→ existing implementation and outcome chain confirmed
→ candidate with actual pi_ref/version/arguments
→ independent evaluation on a non-source episode
→ approved Option reuse or lineage-preserving version
→ verified Planner guidance
→ demotion on contradictory evidence
```

A concrete procedural candidate retains `option_id`, `model_id`, `pi_ref`, version, arguments, pre/post state, outcome, and verification provenance. Reuse the existing Option/Model or preserve lineage through `parent_option_id`, `parent_version`, and `origin_event_id`; never duplicate an implementation merely because a new task signature was inferred. Missing implementation evidence returns `unknown` or `insufficient` and never generates an abstract skill.

Runtime hypotheses remain non-instructional projections. Expected effects are frozen before subsequent evaluation and compared with actual post-state. Source episodes are excluded from independent validation, with at most one conclusive verdict per candidate per episode. Sidecar evidence can propose but cannot release; independent native evaluation is required.

Sidecar is the trajectory-specific compatibility implementation of the shared semantic mapper, not a second observation authority or a duplicate implementation of that mapper. One source event produces one envelope, one classification result, and one projection set. `devNotes/stage-a/concrete-learning-tests.md` defines the concrete reuse, duplicate-ingestion, source-exclusion, precision, native-evaluation, and abstract-generation-prohibition scenarios.

### Unified Options, retrieval, and prequential fan-out

Spec 0.5.0 gives NL and implementation-backed Options the same procedural identity, retrieval, lifecycle, Decision Gate, and why-provenance:

```text
Concrete implementation Option → Decision Gate → controlled code/tool fulfillment
Trajectory-level NL Option → Decision Gate → controlled host inference
```

Both require complete Option + Model bundles and immutable packages. NL Options use `pi_type="natural_language"` and immutable trajectory-policy packages, not generalized abstract Skills or reserved plan templates. An unavailable NL handler blocks. NL output cannot directly invoke tools; downstream tool/code actions require another authorized decision.

Only trajectory-level, episode-proximate, evidence-linked NL hypotheses enter runtime guidance, and immediate hypotheses expire with the episode. Verified NL Options remain restricted to their concrete trajectory scope. Generalized abstract NL Skills remain Stage B.

`planner_options` lists both fulfillment kinds with additive `fulfillment` metadata and exact versions. Fixed Cozo queries perform hard eligibility filtering; application-level deterministic ranking handles episode/task proximity, schema/action compatibility, evidence, current version, and tie-breaks. Planner hashes cover exact returned Option/policy IDs and versions. Mem is an episode cache, not another authority; RocksDB is the persistent store. Current placeholder embeddings do not provide semantic scores.

Before an authorized implementation or inference, the Learning Planner registers every eligible hidden candidate with compatible trajectory scope/action and a frozen falsifiable effect specification. `audit_id` binds candidate/version, episode, selected Option event, and predicate hash; `verdict_key` binds candidate/version and episode. Source-episode and verdict exclusions are checked at registration and recording.

One real execution can produce independent supporting, contradictory, or unresolved verdicts for several candidates. It cannot validate a distinct implementation or NL policy without that procedure's own approved native execution. Missing evidence remains unresolved, overflow stays pending, and eligible terminal/user/external evidence can resolve pending trials. Hidden candidates never enter actor guidance, and actor-influenced outcomes cannot independently confirm their source candidate.

Fixed reviewed Horn/Datalog queries propagate only explicit `affected`, `guidance_eligible`, `option_retrievable`, and `contested` consequences. Required contradictions use existing revision/demotion paths; alternative valid justifications remain effective. Support never automatically flows to dependents, merge children, or similar Options. Declarative claims still require FactCandidate → S6/ν-gate → facts + J/≺.

Why-provenance links source executions, candidate/policy/predicate versions, audit/verdicts, merge parents, generator/validator and rule versions, approval/mandate, fulfillment, and affected entities. Merges create immutable versions rather than overwriting verified originals or summing votes. No arbitrary Horn-rule activation or R4 change is permitted.

`devNotes/stage-a/procedural-options-tests.md` defines the unified POL, STEP, RET, MERGE, DELAY, HORN, WHY, AUDIT, PROP, and GATE-NL scenarios. These are planned contracts, not current capabilities.

### Composite Option flows and runtime roles (0.7.0)

Stage A composite execution keeps the existing `subtask + Option + Model` learned bundle and Schema 14. It does not add a Chain asset, Planner candidate component, separate toolchain store, or second execution architecture.

- **Reusable flow:** an immutable implementation-backed Option package containing complete child bundle references and exact versions, ordered steps, a bounded conditional branch, schema-checked argument bindings, effects/budgets, and package hashes. General DAGs, unbounded recursion, arbitrary Planner generation, and plan-template activation remain outside Stage A.
- **OptionExecutor:** the only owner of Option implementation semantics, including flow interpretation and `waiting_children → resume → complete`. The root Option cannot succeed before required child runs complete. Fixed failure branches execute deterministically; unscripted recovery returns to the task Planner.
- **Nested STOMP:** every child run has its own subtask, Option, Model, mandate, Planner decision, and Option/Model events. A child may use an independent Planner at runtime. Parent and child Models produce independent verdicts; child success does not independently validate the parent.
- **Dynamic Planner:** a runtime control-plane service outside the learned bundle. Planner ID, instructions/inference versions, actual host/model information, context/options hashes, decisions, and outcomes are execution evidence. Planner-only changes are evaluation-environment changes, not automatic Option versions.
- **Scheduler:** shared infrastructure for inbox/outbox, leases, timers, decision dispatch, outcome feedback, and generic resume triggers. It does not parse flow, select tools, choose recovery, determine success, or enter the Option package hash.
- **Recovery:** `invalid_arguments` permits bounded schema-valid correction, `tool_unavailable` may select another authorized complete child bundle, and `permission_denied` never retries automatically. Retry counts derive from persisted history.

Internal lineage needed for flow recovery and S8 evaluation is not activation of the public Stage B S5 `memory_why`/decision-chain export. See [ADR §9A](https://github.com/everyxs/OptionMemory/blob/main/docs/lifecycle-learning-adr.md) and [issue #21](https://github.com/everyxs/OptionMemory/issues/21) for the W16 revalidation contract. These are planned capabilities, not current acceptance claims.

### Stage B personalization follow-ups

These future capabilities extend the unified observation lane rather than creating a separate personalization subsystem. Delivery order is **stable individual identity → explicit profile scopes → broader structured memory**. W22 remains hardening only.

- **Stable individual identity — Line 1:** authenticated `principal_id` lifecycle and host/principal mapping across OpenCode, DSH, restart, and handoff. Identity is never inferred from session names or arbitrary client input. ID-01–03 cover principal separation, stable mapping, ambiguous identity, departure, disablement, and erasure.
- **Explicit profile scopes — Line 2:** personal, project, shared-team, and explicitly approved cross-project scopes with scope-aware candidate/read/revision semantics. Personal is the default boundary; cross-namespace or cross-principal sharing requires explicit approval. SCOPE-01–03 cover scope isolation, sharing authority, and conflicting values.
- **Broader structured memory — Line 2:** versioned declarative-memory kinds/schemas with source, principal/scope, evidence mode, classification, and revision lineage. MEM-01–03 cover versioned-kind round-trips, unknown/sensitive-field exclusion, and deterministic correction/restart/replay.

Line 1 reviews mandate, Decision Gate, and bounded Planner consumption. These follow-ups require identity/privacy/public-contract and cross-line experienced review before implementation and do not create a new top-level asset family or combined admission gate.

### Stage B generated rules and explanation

Generalized abstract NL Skills remain subject to the full Option lifecycle. Generated Horn-rule candidates may organize knowledge and normalize in-episode mining, but begin untrusted with source/merge/generator/validator provenance. Structural validation rejects unsafe recursion/negation, unauthorized effects, arbitrary CozoScript, and scope/schema violations. Positive, negative, counterexample, replay, and dependency-invalidation tests are required before activation. Identical approved rule versions and inputs must produce deterministic Mem/RocksDB results without changing R4 or Decision Gate.

Generated rules produce metadata and candidates, not generalized runtime NL instructions or execution authority. Evaluated semantic embeddings/HNSW, optional audit masking and post-promotion utility experiments, and sanitized `memory_why` explanations also remain Stage B work, not current capabilities.

## Security and privacy invariants

- Isolate test storage and Markdown roots from production.
- Constrain file roots, symlinks, namespaces, and sensitive paths.
- Keep credentials and excluded content out of projections, logs, fixtures, and evidence packages.
- Do not automatically modify `AGENTS.md` or host profiles.
- Do not turn recalled content into new instructions or expanded mandates.
- Candidate implementation code and NL policy packages are untrusted; approval and hashes do not replace review, sandboxing, and least privilege.
- Personal-memory retention and erasure require explicit policy rather than unlimited-retention assumptions.

For the target design, see the [dual-track handbook](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md). Current accepted behavior remains defined by code and acceptance evidence, not by this planned diagram.
