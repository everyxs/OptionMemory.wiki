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

The current planning documents are **Stage A spec 0.5.0** and **dual-track handbook v6.0**:

- Concrete implementation-backed and trajectory-level natural-language Options share full Option + Model bundles, deterministic retrieval, approval/registration, Decision Gate, and why-provenance. NL Options use immutable policy packages and controlled host inference; code Options retain their existing implementation path.
- An authorized NL procedure does not authorize arbitrary tools mentioned in its text. Every downstream tool/code action requires another authorized execute decision. Missing NL handlers and attempted gate bypasses block.
- Stepwise triggers extract evidence from both fulfillment paths. Before an authorized execution, every eligible hidden candidate with a compatible scope/action and frozen falsifiable effect specification is registered for prequential fan-out evaluation.
- One actual execution can produce independent supporting, contradictory, or unresolved verdicts for several candidates. It cannot validate a distinct implementation or NL policy without that procedure's own approved native execution.
- Deterministic Cozo eligibility filters plus application-level episode/task/action ranking govern unified `planner_options`. Mem is an episode cache; RocksDB is the persistent authority. Placeholder embeddings do not provide semantic scoring.
- Fixed Horn/Datalog rules and why-provenance propagate only scoped `affected`, eligibility, conflict, and demotion consequences through explicit dependencies. They never manufacture independent support, canonical facts, or execution authority.
- One shared sidecar/semantic ingestion pipeline produces one envelope, one classification result, and one projection set per source event. Optional LLM policy/merge proposals remain untrusted until deterministic validation.
- Declarative memories remain separate from procedural Options. Authorized non-personal evidence may be passive; personal evidence requires opt-in and stable principal identity before persistence. Prompts never grant truth, approval, execution, or certification.

Stage B adds stable individual identity, explicit profile scopes, broader structured memory, generalized abstract procedural generation, governed Horn-rule generation, evaluated semantic retrieval, optional masking/utility experiments, and `memory_why`.

These are future plans, not current capabilities. See the [unified observation loop](https://github.com/everyxs/OptionMemory/wiki/Roadmap#the-planned-unified-observation-and-learning-loop), [unified Option and fan-out design](https://github.com/everyxs/OptionMemory/wiki/Roadmap#unified-procedural-options-and-prequential-fan-out), [Stage B follow-ups](https://github.com/everyxs/OptionMemory/wiki/Roadmap#stage-b-personalization-follow-ups), and the canonical [concrete-learning](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/concrete-learning-tests.md) and [procedural-options](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/procedural-options-tests.md) test plans.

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
- [Dual-track handbook v6.0](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md)
- [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md)
- [Auditable acceptance evidence and source hashes](https://github.com/everyxs/OptionMemory/blob/main/docs/acceptance-evidence/README.md)
- [Delivery Project — team access](https://github.com/users/everyxs/projects/2)
