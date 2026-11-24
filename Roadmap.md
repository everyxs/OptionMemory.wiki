# Roadmap

> Everything on this page is **planned unless explicitly listed as an accepted phase baseline**. Do not infer implementation or acceptance from the presence of an API, schema, milestone, or pass token here.

The authoritative target is [Dual-Track Development Handbook v5.7](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md). The schedule is a **22-week target, not a guaranteed completion date**.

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
- Compatible evidence can produce a full subtask + Option + Model candidate.
- Declarative premises, task scope, implementation package, and mandate are validated.
- Expected and actual world-state changes remain distinct, with postconditions and invariants where applicable.
- A subsequent natural task or approved isolated real run supplies independent held-out evaluation.
- The registration gate governs admission; later Planner use and contradictory evidence can lead to release, revision, or revocation.
- Schema 14 migration/rollback and the existing regression suite pass.
- The memory-governance family remains exactly seven tools and no new host tool family is introduced.

See the [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md).

## The planned self-learning loop

```text
Use an existing Skill or perform an ordinary task
  → retain native real STOMP evidence
  → map critical source metadata into an S7 EvidenceEnvelope
  → accumulate compatible task signatures in an observation context
  → propose a complete subtask + Option + Model bundle
  → explicit approval + immutable package + mandate + registration gate
  → independent S8 LearningRun on held-out evidence
  → settle/release, revise, reject, or revoke
  → later Planner selection and continued evaluation
```

Key rules:

1. **No forced seed.** Learning begins when relevant real activity appears in the user's normal workflow.
2. **Observation is not learning.** An installed Skill, a file, or one successful run is not a general capability.
3. **The learning unit is a full bundle.** Option-only learning is insufficient; declarative premises and Model semantics remain part of the chain.
4. **Two compatible native real observations** are the default MVP proposal threshold, not a success or certification threshold.
5. **World-state transitions are explicit where applicable.** Track pre-state, anticipated post-state, actual post-state, postconditions, invariants, critique, and drift. Read-only cases do not invent transitions.
6. **Evaluation is independent.** Learning and held-out references must not overlap; `generator_score=null` prevents self-certification.
7. **Candidate creation, execution, and publication are separate.** Approval and the registration gate remain mandatory.
8. **Contradictions reduce authority.** New evidence triggers re-evaluation, revision, or revocation rather than automatic reinforcement.
9. **Bounded templates only.** No arbitrary implementation generation, direct mnestic writes, or automatic `AGENTS.md` edits.

## The planned unified observation and learning loop

Stage A uses one validated observation intake for declarative and procedural learning across every PR. Preferences are only one declarative-memory subtype; assertions, corrections, recurring context, and other governed facts use the same path:

```text
Real observation → authority/privacy/namespace/evidence-mode validation
→ S7 EvidenceEnvelope → deterministic source-specific classification
→ declarative: FactCandidate → S6/ν-gate → facts + J/≺
→ procedural: S1 candidate → full bundle → approval + independent evaluation + registration → Option/Model
```

All real observations may enter validation, but only relevant validated observations produce candidates. Authorized non-personal operational evidence may be collected passively without an additional opt-in. Personal or behavioral evidence requires opt-in and a stable `principal_id` before persistent observation or candidate storage; pre-consent processing is transient. Real, simulated, and sidecar evidence never mix silently.

Classification is `declarative | procedural | mixed | unknown | insufficient`. Mixed observations produce separate components with shared source references but no shared authority. Unknown or insufficient patterns remain unmapped or return `need_more_evidence`; never invent a classification, confidence, scope, or task signature. The initial classifier is deterministic and records its version and evidence references.

Proactive prompts use existing Planner `ask`, `wait`, and `replan` decisions and host approval/event paths. Prompt IDs are deterministic over candidate ID, prompt kind, and principal ID. Prompts are bounded, idempotent, dismissable, and evidence-linked. A prompt response is new evidence or approval input only—it never grants truth, approval, execution, or certification. Personal consent must precede persistent observation; prompts cannot bypass ν-gate, registration, independent evaluation, or Decision Gate.

Only relevant `status="in"` declarative memories enter bounded `declarative_context`; candidates and `out`, `archived`, `contested`, superseded, unrelated, or out-of-scope memories are excluded. Raw observations, sensitive claims, and cross-namespace/principal content are excluded. No observation or prompt creates an Option/Model, changes budgets/effects/mandates, adds a decision type or tool, modifies `AGENTS.md`, or authorizes execution.

The Stage A specifications at **0.3.0** assign the following checks:

- **PR01A/B:** OBS-ADR-01–08 and OBS-C01–10 cover authority, storage/gates, privacy/identity, classification, inference/prompts, read scope, audit, compatibility, operational observations, personal consent, general declarative memories, replay/correction, self-confirmation, sensitive fields, evidence isolation, and prompt contracts. The M0/W13 gate approves these contracts before dependent work.
- **PR02A/B:** LIFE-09–13 prove prompts cannot approve/register/execute, mixed candidates cannot bypass full S1 evaluation/registration, replay/dismissal is not approval, partial mixed admission reconciles, and candidates are not presented as active memories/capabilities.
- **PR03A/B:** DS-09–14 cover validation of all supported observations, consent/identity, non-preference declarative and mixed mappings, unknown/insufficient outcomes, deterministic replay, sensitive content, and no direct writes or combined gates.
- **PR04A/B:** OBS-P01–12 and OBS-D01–12 cover consent, identity, prompt replay/dismissal, prompt-to-gate separation, general declarative context, namespace/principal filtering, deterministic bounds, stale hashes, scheduler state, authority invariance, mixed paths, correction lineage, partial recovery, sensitive data, and storage authority. The PR04 integration gate precedes PR05.
- **PR05A/B:** OBS-A01–10 and OBS-E01–06 cover real OpenCode/DSH observation, personal consent and principal isolation, non-preference declarative memories, procedural and mixed paths, unknown/insufficient patterns, prompt idempotency/authority, instruction/mandate precedence, restart/replay/recovery, privacy/retention/erasure, lineage, original-source regression, limitations, and bilingual parity. The existing `STAGE_A_LEARNING_PASS` additionally requires all unified-observation checks.

At W14, the experienced reviewer independently reproduces clean RocksDB and real-host scenarios and inspects actual rows/logs. Post-merge `main` verification remains mandatory. The full W16 exit revalidates observation correction, restart, retention/erasure, lineage, and remote-evidence authority after the remaining W16 work. Imported remote evidence cannot silently become native user confirmation.

See the [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md), [PR03 evidence adapters](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/pr03-evidence-adapters.md), [PR04 specification](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/pr04-learning-planner.md), and [review checkpoints](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/review.md). These are planned tests and gates, not current passing evidence.

## Stage B — continuous learning and semantic evidence

**Target: W17–W21.** See the [Stage B milestone](https://github.com/everyxs/OptionMemory/milestone/3).

### Line 1: runtime, continuous learning, and SuperAgent

- Shared continuous planner runtime, lease, handoff, and recovery.
- Scheduled re-evaluation, new capability versions, release, and rollback.
- Production `superagent-adapter v0.1` after its runtime prerequisites.
- Persistent SuperAgent memory adaptation and learning approval/stop.
- Active planning/generation, certification evidence from compliant real evaluations, and active memory governance.
- Dual-host release candidates: planned `v0.3.0` with eight memory tools, then `v0.4.0` with ten.

These tool-count changes belong to Stage B; they are not permission to change the current 13-tool or Stage A contracts early.

### Line 2: dataStore, evidence, and read-side semantics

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
