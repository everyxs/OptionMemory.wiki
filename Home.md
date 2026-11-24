# OptionMemory Wiki

OptionMemory is a memory and execution-governance system built on **mnestic + RocksDB**, with native OpenCode and DSH adapters.

> **Current status:** the repository supports accepted governed-memory workflows and a limited native execution runtime. Unified observation-driven learning, proactive prompts, the general Skill lifecycle, production SuperAgent integration, and certification are **planned, not implemented**.

## Choose your path

- **Use the product:** [[Getting started|Getting-Started]] → [[Current capabilities|Current-Capabilities]]
- **Understand the design:** [[Architecture and governance|Architecture-and-Governance]]
- **See what is coming:** [[Roadmap|Roadmap]]
- **Contribute:** [[Development and acceptance|Development-and-Acceptance]]

## Current baseline

| Item | Recorded state |
|---|---|
| Package | `0.2.1` |
| Persistent storage | RocksDB; Mem is for tests only |
| Hosts | OpenCode and DSH |
| Current host tools | 13: seven memory-governance + three Bridge + three Planner |
| Phase 4 | Closed and Repo-accepted on 2026-11-19 |
| Latest documented regression | 38 test files, 137/137 tests passing |
| Next stage | Stage A: unified observation-driven learning + governed memory product |

These are documented baselines, not a claim that the wiki author reran the suite. See [Phase 4 acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-acceptance.md) and the [README](https://github.com/everyxs/OptionMemory/blob/main/README.md).

## Latest planning adjustments

The current planning documents are **Stage A spec 0.4.0** and **dual-track handbook v5.9**:

- The primary learning path reuses concrete verified trajectories and their implementations, preserving `pi_ref`, version, arguments, pre/post state, outcome, and verification lineage. Abstract procedural generation is deferred to Stage B.
- One shared sidecar/semantic ingestion pipeline produces one envelope, one classification result, and one projection set per source event—no duplicate sidecar/semantic implementations or duplicate STOMP projections.
- Runtime hypotheses remain non-instructional projections. Source episodes are excluded from independent validation, and sidecar-only evidence cannot release an Option.
- All real observations enter authority/privacy/namespace/evidence-mode validation, but only relevant validated observations produce candidates.
- Deterministic `declarative | procedural | mixed | unknown | insufficient` classification feeds separate FactCandidate/ν-gate and full-bundle approval/evaluation/registration paths.
- Declarative memories extend beyond preferences to assertions, corrections, recurring context, and other governed facts.
- Authorized non-personal evidence may be collected passively; personal evidence requires opt-in and stable principal identity before persistence.
- Proactive Planner prompts are bounded, idempotent, dismissable, and evidence-linked. Prompt responses never grant truth, approval, execution, or certification.

Stage B adds three follow-ups in dependency order:

1. **Stable individual identity** — Line 1 owns authenticated `principal_id` lifecycle and host/principal mapping.
2. **Explicit profile scopes** — Line 2 owns personal, project, shared-team, and explicitly approved cross-project scopes and scope-aware reads.
3. **Broader structured memory** — Line 2 owns versioned declarative-memory kinds/schemas and safe source/revision/read projections.

These are future plans, not current capabilities. See the [unified observation loop](https://github.com/everyxs/OptionMemory/wiki/Roadmap#the-planned-unified-observation-and-learning-loop), [Stage B follow-ups](https://github.com/everyxs/OptionMemory/wiki/Roadmap#stage-b-personalization-follow-ups), and the [canonical Stage A concrete-learning test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/concrete-learning-tests.md).

## What works today

- Capture an explicitly approved project decision, recall it in a new session, revise it, and retain its superseding history.
- Ingest external Markdown through a controlled, read-only parse Option and refresh projections when the source hash changes.
- Store and query declarative facts with provenance, revision history, and justification lineage.
- Register Options through the existing API and make structured Planner decisions through a Decision Gate.
- Persist bounded execution state, observations, outcomes, scheduler state, and recovery evidence.
- Share MemoryCore state across OpenCode and DSH, with documented English/Simplified Chinese workflows.
- Import external trajectories as isolated `sidecar` evidence rather than native real execution.

## What does not exist yet

- Unified observation classification, candidate generation, proactive prompts, or declarative-context injection.
- Passive learning from ordinary activity or automatic creation of governed learning bundles.
- A general Skill identification → approval → execution → release → revocation lifecycle.
- A general dataStore connector layer for local and remote evidence.
- Stable individual identity, explicit profile scopes, and broader structured memory beyond the current planning contracts.
- Production SuperAgent adaptation or a continuous self-learning service.
- `memory_why`, `query_achievable`, `certify`, RL-ready export, compositional DAGs, or a full-type NativeAdapter.
- Phase 1 R4 recovery; its 97 corrected records remain isolated pending source review.

## How to read this wiki

| Label | Meaning |
|---|---|
| **Accepted** | The cited isolated and/or real-host acceptance was actually executed. |
| **Implemented** | Code exists; acceptance still depends on the cited evidence. |
| **Probe** | Compatibility evidence only, not production integration. |
| **Planned** | A roadmap or specification target, not a current capability or passing result. |

The wiki is a navigational summary. The repository remains authoritative for implementation specifications, spec Change Logs, and acceptance evidence.

## Reference links

- [Repository README](https://github.com/everyxs/OptionMemory/blob/main/README.md) · [中文说明](https://github.com/everyxs/OptionMemory/blob/main/README.zh-CN.md)
- [Current issues](https://github.com/everyxs/OptionMemory/issues) · [Milestones](https://github.com/everyxs/OptionMemory/milestones)
- [Dual-track handbook v5.9](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md)
- [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md)
- [Auditable acceptance evidence and source hashes](https://github.com/everyxs/OptionMemory/blob/main/docs/acceptance-evidence/README.md)
- [Delivery Project — team access](https://github.com/users/everyxs/projects/2)
