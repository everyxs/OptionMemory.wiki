# OptionMemory Wiki

OptionMemory is a memory and execution-governance system built on **mnestic + RocksDB**, with native OpenCode and DSH adapters.

> **Current status:** the repository supports accepted governed-memory workflows and a limited native execution runtime. The passive self-learning system, general Skill lifecycle, production SuperAgent integration, and certification pipeline are **planned, not implemented**.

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
| Latest documented regression | 37 test files, 135/135 tests passing |
| Next stage | Stage A: memory product + passive self-learning MVP |

These are documented baselines, not a claim that the wiki author reran the suite. See [Phase 4 acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-acceptance.md) and the [README](https://github.com/everyxs/OptionMemory/blob/main/README.md).

## What works today

- Capture an explicitly approved project decision, recall it in a new session, revise it, and retain its superseding history.
- Ingest external Markdown through a controlled, read-only parse Option and refresh projections when the source hash changes.
- Store and query declarative facts with provenance, revision history, and justification lineage.
- Register Options through the existing API and make structured Planner decisions through a Decision Gate.
- Persist bounded execution state, observations, outcomes, scheduler state, and recovery evidence.
- Share MemoryCore state across OpenCode and DSH, with documented English/Simplified Chinese workflows.
- Import external trajectories as isolated `sidecar` evidence rather than native real execution.

## What does not exist yet

- Passive learning from ordinary activity or automatic creation of governed learning bundles.
- A general Skill identification → approval → execution → release → revocation lifecycle.
- A general dataStore connector layer for local and remote evidence.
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
- [Dual-track handbook v5.5](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md)
- [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md)
- [Delivery Project — team access](https://github.com/users/everyxs/projects/2)
