# Roadmap

> Everything on this page is **planned unless explicitly listed as an accepted phase baseline**. Do not infer implementation or acceptance from the presence of an API, schema, milestone, or pass token here.

The authoritative target is [Dual-Track Development Handbook v5.9](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md). The schedule is a **22-week target, not a guaranteed completion date**.

## Baseline behind the roadmap

| Phase | Current state |
|---|---|
| Phase 0 | Closed: foundation, RocksDB/HNSW, and initial import. |
| Phase 1 | R1–R3 accepted; R4 blocked. The 97 corrected records remain isolated pending source review. |
| Phase 2 | Closed: revision propagation and Option prerequisite invalidation. |
| Phase 3 | Closed: conflict governance and dual-host seven-tool baseline. |
| Phase 4 | Closed and Repo-accepted on 2026-11-19, including P4-0–P4-6 and dual-host retention evidence. |
| Phase 5–6 scope | Planned through Stage A/B below, except for explicitly accepted foundations. |

Phase 4 acceptance does not imply production SuperAgent, a general NativeAdapter, R4 recovery, or a complete self-learning product.

## Stage A — memory product + passive self-learning MVP

**Target: W13–W16. No production SuperAgent dependency.**

### W13–W14: first implementation sprint

The [W13–W14 milestone](https://github.com/everyxs/OptionMemory/milestone/1) contains ten independently owned work packages:

| Package | Line 1 — lifecycle/runtime | Line 2 — evidence/read side |
|---|---|---|
| PR01 | [#1 Lifecycle ADR, schema 14, migration](https://github.com/everyxs/OptionMemory/issues/1) | [#2 Evidence contracts and fixtures](https://github.com/everyxs/OptionMemory/issues/2) |
| PR02 | [#3 Governed lifecycle execution](https://github.com/everyxs/OptionMemory/issues/3) | [#4 S2 fixtures and recall/lineage annotations](https://github.com/everyxs/OptionMemory/issues/4) |
| PR03 | [#5 S4 execution and STOMP linkage](https://github.com/everyxs/OptionMemory/issues/5) | [#6 dataStore connectors and semantic mappers](https://github.com/everyxs/OptionMemory/issues/6) |
| PR04 | [#7 Passive Learning Planner and Model transition](https://github.com/everyxs/OptionMemory/issues/7) | [#8 Learning and held-out evidence packages](https://github.com/everyxs/OptionMemory/issues/8) |
| PR05 | [#9 Lifecycle/learning acceptance and recovery](https://github.com/everyxs/OptionMemory/issues/9) | [#10 Evidence/source regression documentation](https://github.com/everyxs/OptionMemory/issues/10) |

PR01A/B are the independent entry packages. Later packages have explicit dependencies in their issue bodies. Use the [Delivery Project](https://github.com/users/everyxs/projects/2) for live status rather than treating the roadmap as a progress report.

This sprint targets a **W15 release-candidate demonstration**, not the complete W16 exit.

### W15–W16: complete Stage A

The [W15–W16 milestone](https://github.com/everyxs/OptionMemory/milestone/2) adds the remaining Markdown lineage work, one read-only remote snapshot or HTTP evidence connector, and full Stage A revalidation.

Required full-exit outcomes include:

- Empty memory and no forced seed; insufficient evidence returns `need_more_evidence`.
- Real activity creates an observation context without automatically creating a capability.
- Compatible evidence can produce a full subtask + Option + Model candidate using a concrete implementation; no abstract skill is generated in Stage A.
- Declarative premises, task scope, implementation package, and mandate are validated.
- Expected and actual world-state changes remain distinct, with postconditions and invariants where applicable.
- A subsequent natural task or approved isolated real run supplies independent native held-out evaluation, excluding all source episodes.
- The registration gate governs admission; compatible existing Option/Model implementations are reused or versioned with lineage, and later Planner use and contradictory evidence can lead to release, demotion, revision, or revocation.
- Schema 14 migration/rollback and the existing regression suite pass.
- The memory-governance family remains exactly seven tools and no new host tool family is introduced.

See the [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md).

## The planned self-learning loop

```text
Use an existing Skill or perform an ordinary task
  → retain native real STOMP evidence or explicitly isolated sidecar evidence
  → map critical source metadata once into an S7 EvidenceEnvelope
  → accumulate compatible task signatures in an observation context
  → propose a complete subtask + Option + Model bundle using a concrete implementation
  → explicit approval + immutable package + mandate + registration gate
  → independent native S8 LearningRun on non-source held-out evidence
  → reuse an existing Option/Model or release a lineage-preserving version
  → later Planner selection, evaluation, demotion, revision, or revocation
```

Key rules:

1. **No forced seed.** Learning begins when relevant real activity appears in the user's normal workflow.
2. **Observation is not learning.** An installed Skill, a file, or one successful run is not a general capability.
3. **The learning unit is a full bundle.** Option-only learning is insufficient; declarative premises and Model semantics remain part of the chain.
4. **Two compatible native real observations** are the default MVP proposal threshold, not a success or certification threshold.
5. **World-state transitions are explicit where applicable.** Track pre-state, anticipated post-state, actual post-state, postconditions, invariants, critique, and drift. Read-only cases do not invent transitions.
6. **Evaluation is independent.** Learning and held-out references must not overlap; `generator_score=null` prevents self-certification. Source episodes cannot independently validate their own candidate.
7. **Candidate creation, execution, and publication are separate.** Approval and the registration gate remain mandatory. Sidecar evidence can propose but never release; independent native evaluation is required.
8. **Contradictions reduce authority.** New evidence triggers re-evaluation, revision, demotion, or revocation rather than automatic reinforcement.
9. **Concrete implementations first.** Reuse a verified trajectory's implementation and preserve version lineage. Stage A does not generate abstract skills or arbitrary code, directly write mnestic, or automatically edit `AGENTS.md`.

## The planned unified observation and learning loop

Stage A uses one validated observation intake for declarative and procedural learning across every PR. Preferences are only one declarative-memory subtype; assertions, corrections, recurring context, and other governed facts use the same path:

```text
Real observation → authority/privacy/namespace/evidence-mode validation
→ S7 EvidenceEnvelope → deterministic source-specific classification
→ declarative: FactCandidate → S6/ν-gate → facts + J/≺
→ procedural: S1 concrete candidate → full bundle → approval + independent native evaluation + registration → Option/Model
```

All real observations may enter validation, but only relevant validated observations produce candidates. Authorized non-personal operational evidence may be collected passively without an additional opt-in. Personal or behavioral evidence requires opt-in and a stable `principal_id` before persistent observation or candidate storage; pre-consent processing is transient. Real, simulated, and sidecar evidence never mix silently.

One shared ingestion pipeline owns connector validation, S7 envelopes, deterministic source-specific semantic mapping, classification, candidate construction, and lineage. The trajectory-specific sidecar adapter preserves raw payload references, deterministic IDs, STOMP mappings, unknown fields, and `SidecarMappingResult` compatibility. One source event produces one envelope, one classification result, and one projection set—not two ingestion implementations or duplicate STOMP projections.

Classification is `declarative | procedural | mixed | unknown | insufficient`. Mixed observations produce separate components with shared source references but no shared authority. Unknown or insufficient patterns remain unmapped or return `need_more_evidence`; never invent a classification, confidence, scope, or task signature. The initial classifier is deterministic and records its version and evidence references.

Concrete procedural candidates preserve the observed `option_id`, `model_id`, `pi_ref`, implementation version, arguments, pre/post state, outcome, and verification provenance. Task signatures map to `proposed_subtask`, not an authoritative subtask before approval. Reuse a compatible existing Option/Model, or create a version preserving `parent_option_id`, `parent_version`, and `origin_event_id`; never duplicate an implementation merely because a new task signature was inferred. Missing implementation evidence produces no abstract Stage A candidate.

The hierarchy is **runtime observation metadata → declarative or concrete procedural candidate → independent evaluation and applicable approval → verified fact or reused/versioned Option/Model → demotion on counterevidence**. Runtime hypotheses are non-instructional read-side projections, not facts, Options, or confirming evidence. Freeze expected effects in `model_event(anticipation)` before subsequent evaluation; compare actual `option_event_observation/outcome` evidence and record `model_event(critique/drift)` for counterevidence. Each candidate gets at most one conclusive verdict per episode, and unresolved trials do not count toward deterministic support/precision. The proposed initial evidence gate—two supporting non-source episodes and precision ≥0.67—is a review heuristic, not calibrated confidence or certification.

Proactive prompts use existing Planner `ask`, `wait`, and `replan` decisions and host approval/event paths. Prompt IDs are deterministic over candidate ID, prompt kind, and principal ID. Prompts are bounded, idempotent, dismissable, and evidence-linked. A prompt response is new evidence or approval input only—it never grants truth, approval, execution, or certification. Personal consent must precede persistent observation; prompts cannot bypass ν-gate, registration, independent evaluation, or Decision Gate.

Only relevant `status="in"` declarative memories enter bounded `declarative_context`; candidates and `out`, `archived`, `contested`, superseded, unrelated, or out-of-scope memories are excluded. Raw observations, sensitive claims, and cross-namespace/principal content are excluded. No observation or prompt creates an Option/Model, changes budgets/effects/mandates, adds a decision type or tool, modifies `AGENTS.md`, or authorizes execution.

The Stage A specifications at **0.4.0** assign the following checks:

- **PR01A/B:** OBS-ADR-01–08 and OBS-C01–10 cover authority, storage/gates, privacy/identity, classification, inference/prompts, read scope, audit, compatibility, operational observations, personal consent, general declarative memories, replay/correction, self-confirmation, sensitive fields, evidence isolation, and prompt contracts. The M0/W13 gate also approves concrete evidence/reuse and source-exclusion contracts before dependent work.
- **PR02A/B:** LIFE-09–15 prove prompt-safe lifecycle behavior, mixed-candidate separation, replay/reconciliation, read-side status boundaries, implementation/version lineage, no duplicate assets, and rejection of package mismatch, failed verification, and sidecar-only release.
- **PR03A/B:** DS-09–14 cover validation of all supported observations, consent/identity, non-preference declarative and concrete procedural/mixed mappings, unknown/insufficient outcomes, deterministic replay, one shared ingestion/projection path, sensitive content, and no direct writes or combined gates.
- **PR04A/B:** OBS-P01–12 and OBS-D01–12 cover consent, identity, prompt replay/dismissal, prompt-to-gate separation, general declarative context, namespace/principal filtering, deterministic bounds, stale hashes, scheduler state, authority invariance, mixed paths, correction lineage, partial recovery, sensitive data, and storage authority. Additional evaluation checks cover expected effects, source exclusion, deterministic support/precision, native held-out evaluation, and no Stage A abstract generation. The PR04 integration gate precedes PR05.
- **PR05A/B:** OBS-A01–10 and OBS-E01–06 cover concrete OpenCode/DSH reuse, personal consent and principal isolation, non-preference declarative memories, procedural and mixed paths, unknown/insufficient patterns, prompt idempotency/authority, instruction/mandate precedence, restart/replay/recovery, privacy/retention/erasure, lineage, original-source and sidecar regression, limitations, and bilingual parity. The existing `STAGE_A_LEARNING_PASS` additionally requires all unified-observation and concrete-reuse checks.

At W14, the experienced reviewer independently reproduces clean RocksDB and real-host scenarios and inspects actual rows/logs, implementation/version lineage, and native held-out evaluation. Post-merge `main` verification remains mandatory. The full W16 exit revalidates observation correction, restart, retention/erasure, lineage, and remote-evidence authority after the remaining W16 work. Imported remote evidence cannot silently become native user confirmation.

See the [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md), [canonical concrete-learning test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/concrete-learning-tests.md), [PR03 evidence adapters](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/pr03-evidence-adapters.md), [PR04 specification](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/pr04-learning-planner.md), and [review checkpoints](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/review.md). These are planned tests and gates, not current passing evidence.

## Stage B — continuous learning and semantic evidence

**Target: W17–W21.** See the [Stage B milestone](https://github.com/everyxs/OptionMemory/milestone/3).

### Stage B personalization follow-ups

These are future Stage B capabilities, not additional Stage A acceptance claims. They extend the unified observation lane rather than creating a separate personalization subsystem. Delivery order is **stable individual identity → explicit profile scopes → broader structured memory**. W22 remains validation and hardening only.

**Stable individual identity — Line 1.** Define authenticated `principal_id` lifecycle and host/principal mapping across OpenCode, DSH, restart, and handoff. Identity must not be inferred from session names, profile text, or arbitrary client input. Principal-bound prompts and approvals remain idempotent and evidence-linked.

- **ID-01:** two principals in one namespace keep distinct observations, candidates, facts, prompts, and read projections with no fallback to namespace as identity.
- **ID-02:** host/principal mapping remains stable across restart and handoff; unauthenticated or ambiguous identity produces no personal projection.
- **ID-03:** departure, disablement, and erasure remove personal projections while retaining only permitted governance lineage and never reviving personal observations.

**Explicit profile scopes — Line 2.** Define personal, project, shared-team, and explicitly approved cross-project scopes, with scope-aware candidate/read/revision semantics. Personal is the default boundary. Cross-namespace or cross-principal sharing requires explicit approval and preserves source, principal, scope, and approval lineage. Line 1 reviews mandate and Planner authority boundaries.

- **SCOPE-01:** personal/project/team/approved cross-project fixtures apply the intended scope and default to no sharing.
- **SCOPE-02:** cross-project or cross-principal sharing requires explicit approval and never overrides current user instruction, mandate, or Decision Gate.
- **SCOPE-03:** conflicting profile values retain their distinct scopes and revision chains rather than being merged silently.

**Broader structured memory — Line 2.** Define versioned declarative-memory kinds and schemas for profile/context records beyond response style and workflow choice. Structured records retain source, principal/scope, evidence mode, candidate classification, and revision lineage. Unknown fields remain unmapped, and arbitrary free-form profiles, raw observations, secrets, and unsupported values never enter Planner context. Line 1 owns bounded Planner consumption and injection limits.

- **MEM-01:** new versioned kinds round-trip through the unified observation/classification path without creating a new top-level asset family or combined admission gate.
- **MEM-02:** unknown or sensitive fields remain unmapped/excluded and never reach Planner context or logs.
- **MEM-03:** scope/correction/restart/replay preserves fact/version lineage and deterministic read behavior without duplicates or cross-scope leakage.

These personalization follow-ups require identity, privacy, public-contract, and cross-line experienced review before implementation. Existing Stage A OBS and DS tests remain their prerequisite; future ID/SCOPE/MEM tests are added only when the corresponding Stage B issue is opened.

### Stage B abstract procedural generation

Abstract skills remain procedural candidates, not declarative memories. Generate them only after concrete trajectory reuse is exhausted, using bounded curated implementations or plan templates with explicit `proposed_subtask`, immutable packages, approval, and independent native evaluation. Stage A must not generate abstract skills or arbitrary implementations.

- **GEN-01:** missing implementation evidence produces `unknown`/`insufficient` in Stage A and never creates an abstract candidate; Stage B evaluates a bounded abstract candidate through the full procedural lifecycle.
- **GEN-02:** abstract generation never duplicates an existing implementation and preserves `parent_option_id`, `parent_version`, and `origin_event_id` when a version is created.
- **GEN-03:** generated packages remain untrusted until package hash, approval, mandate, registration, and independent native evaluation pass; sidecar-only evidence cannot release them.

Stage A concrete-learning tests are a prerequisite. GEN cases are added only when the corresponding Stage B issue is opened; they are not Stage A acceptance claims.

### Line 1: runtime, continuous learning, and SuperAgent

- Stable individual identity and host/principal mapping with ID-01–03 acceptance cases.
- Shared continuous planner runtime, lease, handoff, and recovery.
- Scheduled re-evaluation, new capability versions, release, and rollback.
- Production `superagent-adapter v0.1` after its runtime prerequisites.
- Persistent SuperAgent memory adaptation and learning approval/stop.
- Bounded abstract procedural generation with GEN-01–03, certification evidence from compliant real evaluations, and active memory governance.
- Dual-host release candidates: planned `v0.3.0` with eight memory tools, then `v0.4.0` with ten.

These tool-count changes belong to Stage B; they are not permission to change the current 13-tool or Stage A contracts early.

### Line 2: dataStore, evidence, and read-side semantics

- Explicit personal/project/shared-team/approved cross-project profile scopes and scope-aware reads with SCOPE-01–03 acceptance cases.
- Broader versioned structured declarative memories and safe source/revision/read projections with MEM-01–03 acceptance cases.
- S6/S7/S8 evidence and evaluation mapping across local/remote sources.
- `memory_why`, six-tuple queries, decision-chain reads, and event export.
- RL-ready read-only export and Horn-rule validation baseline.
- SuperAgent governance-data and STOMP-to-evaluation mapping.
- Continuing Markdown lineage, source re-read, revision, and recall maintenance.

## dataStore staging

| Stage | Planned scope |
|---|---|
| DS0, Stage A background | Storage/query/snapshot contracts, S6/S7, restore and SHA256 verification for sources that require it, inventory reconciliation. |
| DS1, W17–W19 if capacity allows | Bounded streaming, reproducible queries, on-demand Parquet, idempotent reruns, one read-only remote source, S8 packaging. |
| DS2, post-W22 by default | Additional real-data adapters and source-specific quality/lineage reports. Requires authorized restored snapshots. |
| DS3, post-W22 preview | `plan_run` integration contract preview only. |

Missing raw bulk datasets do not block the initial local connectors. They do block the corresponding real-data DS2 workloads. Raw HTML, images, large JSONL, and full inventories stay outside MemoryCore.

## W22 — hardening only

No new feature delivery is scheduled. Remaining work is longitudinal learning/revision/rollback, migration and recovery, privacy and source-authority checks, real-host evidence, and dual sign-off.

If required work misses W21, **move sign-off**. Do not relabel unfinished features as hardening or silently weaken acceptance to preserve a date.

## Explicit non-goals

No forced seed workflow, auto-registration, auto-publish, arbitrary implementation generation, automatic `AGENTS.md` edits, outcome-as-fact conversion, direct dataStore-to-mnestic writes, or unlimited-retention assumption. Stage A does not claim certification, production SuperAgent, RL training, general multilingual semantic recall, compositional DAGs, or a full-type NativeAdapter.
