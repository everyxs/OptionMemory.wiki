# OptionMemory

> **A memory layer that helps agents remember what happened, understand what is supported, learn what works, and act within explicit authority.**

OptionMemory is built on **mnestic + RocksDB**, with native OpenCode and DSH adapters. Its central idea is to govern knowledge and capability together: every recalled claim can retain its source and revision history, while every executable capability has a defined scope, implementation, evidence, and lifecycle.

```mermaid
flowchart LR
    A["Real work<br/>notes · facts · Skills"] --> B["Remember<br/>sources + versions"]
    B --> C["Understand<br/>facts + rules + evidence"]
    C --> D["Act<br/>Planner + governed Options"]
    D --> E["Learn<br/>outcomes + independent evaluation"]
    E -->|"release · revise · revoke"| C
    E -->|"new evidence"| B

    classDef source fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    classDef memory fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    classDef action fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef learn fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    class A,B source;
    class C memory;
    class D action;
    class E learn;
```

## Why OptionMemory?

An agent becomes genuinely useful when its memory survives more than one conversation and its experience can improve later work. That requires solving four connected problems:

| Agent failure | OptionMemory's answer |
|---|---|
| A decision disappears when the session ends. | Persistent, source-linked memories can be recalled and revised across sessions and hosts. |
| Old notes and new measurements blur together. | Document versions, fact status, justification lineage, and revision propagation keep current conclusions traceable. |
| A recalled procedure becomes an improvised action. | Options have explicit task scope, immutable packages, approval, mandates, and a Decision Gate. |
| Repeated successes turn into unjustified confidence. | Compatible observations create candidates; independent native evaluation determines release, revision, or rejection. |

The result is a shared foundation for **declarative memory**—what the agent believes—and **procedural memory**—what the agent is permitted and able to do.

> **Why build it this way?** Read [[Motivation and theory|Motivation-and-Theory]] for the Alberta Plan/STOMP lineage, the five-layer ontology, and the three pillars of capability, selection, and trust.

# Stage A: the main goal

> **Deliver a usable Markdown + Skills memory product with passive self-learning from ordinary real work, without requiring SuperAgent.**

Stage A turns daily activity into governed evidence. Some observations become sourced memories. Others accumulate into a concrete, evaluable capability. Both paths preserve privacy, namespace, evidence mode, and provenance.

```mermaid
flowchart TD
    O["Real observation"] --> V["Validate authority · privacy<br/>namespace · evidence mode"]
    V --> E["S7 EvidenceEnvelope"]
    E --> C{"Deterministic<br/>classification"}
    C -->|"declarative"| F["FactCandidate"]
    F --> N{"ν-gate<br/>truth + evidence"}
    N --> K["Facts + rules + J/≺<br/>versioned knowledge"]
    K --> Q["Bounded, sourced<br/>non-instructional recall"]
    C -->|"procedural"| P["Full candidate bundle<br/>subtask + Option + Model"]
    P --> R{"Approval + registration<br/>independent native evaluation"}
    R --> X["Settled / active release<br/>Option + Model"]
    X --> G["Decision Gate<br/>OptionExecutor"]
    C -->|"unknown / insufficient"| M["need_more_evidence"]

    classDef input fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    classDef gate fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef knowledge fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    classDef capability fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class O,V,E input;
    class C,N,R gate;
    class F,K,Q knowledge;
    class P,X,G capability;
```

## The five leading ideas

### 1. Memory that stays connected to its source

Markdown files, Skill packages, and source files retain their own authority. OptionMemory adds stable document and chunk references, content hashes, revisions, projections, and recall annotations. A changed source can produce a new projection while its earlier history remains inspectable.

Daily recall is deliberately **non-instructional**: it supplies relevant evidence with provenance, while current user instructions and approved project rules retain their proper authority.

### 2. One observation loop for facts and capabilities

Every supported observation enters the same validation and classification front door:

- **Declarative observations** become FactCandidates and reach facts only through the ν-gate.
- **Procedural observations** contribute to complete capability candidates and reach execution only through approval, evaluation, and registration.
- **Mixed observations** produce separate declarative and procedural components with shared source references.
- **Unknown or insufficient observations** remain unresolved and can return `need_more_evidence`.

Authorized non-personal evidence can be observed passively. Personal evidence requires opt-in and stable identity before persistence. Bounded Planner prompts can request evidence, consent, or approval; they do not themselves grant authority.

### 3. A complete unit of learned capability

Stage A learns a full bundle rather than an isolated command:

| Element | What it contributes |
|---|---|
| **Subtask** | Goal, input/output shape, applicable scope, constraints, and mandate |
| **Option** | A concrete implementation or an immutable trajectory-level natural-language policy |
| **Model** | Expected effects, required evidence, evaluation criteria, invariants, applicability, and known limits |

The Learning Planner starts with ordinary use and requires no forced seed task. Compatible real observations form a task signature and observation context. Insufficient evidence produces no candidate.

Implementation-backed Options use controlled code or tool fulfillment. Natural-language Options use controlled host inference within a concrete trajectory scope. Their text cannot invoke tools directly; downstream actions require their own authorized decisions.

A reusable fixed flow is also an immutable implementation-backed Option package, containing complete child bundle versions, ordered steps, a bounded branch, schema-checked bindings, and a package hash. Dynamic Planners remain outside the learned bundle: their versions, inputs, decisions, and outcomes are execution evidence. OptionExecutor owns flow execution and `waiting_children → resume → complete`; Scheduler only provides generic persistence, dispatch, feedback, and resume triggers. No Chain asset or second orchestration engine is added.

### 4. Evidence that can disagree with the learner

A candidate does not grade its own homework. Stage A separates learning evidence from held-out evaluation and records expected versus actual world-state transitions where applicable.

Before an authorized run, compatible candidates can register frozen, falsifiable effect predictions. One real execution can then produce independent **supporting**, **contradictory**, or **unresolved** verdicts for several candidates without duplicating side effects. Each distinct implementation or policy still needs its own approved native execution before release.

Contradictory or delayed evidence can trigger re-evaluation, demotion, revision, or revocation. Unknown confidence and outcomes remain `null` or `uncalibrated`.

### 5. A lifecycle with a way forward—and a way back

```text
observation
  → candidate_ready
  → approval + immutable package + mandate
  → independent native evaluation
  → probation → settled / active_release
  → later evidence → revise, demote, or revoke → dormant
```

Deterministic retrieval exposes eligible Options and exact versions to the Planner. Fixed Horn/provenance rules propagate explicit dependency, eligibility, conflict, and demotion consequences with why-provenance. A released Stage A capability is **settled/released**; broader certification belongs to the later certification work.

# Motivating examples

## Example 1 — “Which package manager did we choose?”

```text
Monday · OpenCode
  “Remember: this project uses pnpm.”
              │
              ▼
  sourced memory + namespace + idempotency key
              │
              ▼
Thursday · DSH or a new OpenCode session
  “Which package manager should I use?”
              │
              ▼
  “pnpm” + memory_uri + source + current revision
```

If the team later switches to Yarn, revision creates a superseding memory. Subsequent recall returns the current decision, while the earlier decision remains traceable. OpenCode and DSH share the same document and revision chain.

## Example 2 — “The old report says 512 HV; the review says 450 HV.”

A materials project contains an older experiment note reporting **512 HV** and a newer reviewed conclusion specifying **450 HV**.

```mermaid
flowchart LR
    A["2025 experiment note<br/>512 HV"] --> P["Source projections<br/>originals preserved"]
    B["2026 review conclusion<br/>450 HV"] --> P
    P --> G["Evidence + revision governance"]
    G --> C["Current working answer<br/>450 HV + sources"]
    G --> H["Historical claim<br/>512 HV + status + lineage"]

    classDef old fill:#f1f5f9,stroke:#64748b,color:#0f172a;
    classDef current fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef process fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    class A,H old;
    class B,C current;
    class P,G process;
```

The agent can explain both values and their contexts instead of flattening them into an untraceable answer. If a structured fact depended on the old premise, revision propagation can invalidate or re-derive its dependent conclusions. Narrative source text remains intact.

## Example 3 — “The agent learns a PDF conversion procedure by watching real work”

```text
Ordinary use: alpha.pdf → LaTeX
Ordinary use: beta.pdf  → LaTeX
              │
              ▼
compatible task signature + observation context
              │
              ▼
proposed subtask + implementation Option + Model
              │
              ▼
human approval + immutable package + scoped mandate
              │
              ▼
held-out native runs: gamma.pdf and delta.pdf
              │
       ┌──────┴────────┐
       ▼               ▼
 expected effects   contradictory result
 and invariants     → revise / revoke
       ▼
 settled / active_release
```

The Model can check claims such as “one expected output exists,” “the original PDF is unchanged,” and “no unauthorized writes occurred.” Installation alone supplies no execution evidence; one successful conversion supplies no general capability. A later change in PDF structure can trigger drift handling rather than blind reinforcement.

# Stage B: the outlook

Stage B extends the Stage A foundation from a useful memory product into a continuous, explainable, and personalized learning system.

| Direction | What it adds |
|---|---|
| **Continuous operation** | SuperAgent integration, long-lived task continuity, controlled cross-host handoff, scheduled re-evaluation, release, and rollback |
| **Personal and team memory** | Stable individual identity, personal/project/team/approved cross-project scopes, and broader structured memories |
| **Explanation and certification** | `memory_why`, decision-chain export, `query_achievable`, `certify`, and unified certification evidence |
| **Broader generalization** | Generalized abstract procedural generation, governed Horn-rule generation, and evaluated semantic retrieval |
| **Learning infrastructure** | Richer semantic evidence connectors and RL-ready read-only export |

W22 is reserved for hardening: longitudinal learning and revision, recovery, migration, privacy, regression, and dual sign-off.

# Design commitments

- **Candidate ≠ capability:** promotion requires the applicable gate.
- **Observation ≠ learning:** evidence must be compatible, sufficient, and independently evaluated.
- **Truth and authorization stay separate:** a true statement does not automatically authorize an action.
- **Source authority stays explicit:** projections and indexes remain rebuildable representations.
- **Evidence modes stay labeled:** native real, simulated, and imported sidecar evidence do not silently merge.
- **History survives change:** superseding, revision, demotion, and revocation retain lineage.

## Explore the wiki

- **Understand the motivation:** [[Motivation and theory|Motivation-and-Theory]]
- **Start using it:** [[Getting started|Getting-Started]] → [[Current capabilities|Current-Capabilities]]
- **Understand the boundaries:** [[Architecture and governance|Architecture-and-Governance]]
- **Follow Stage A and Stage B:** [[Roadmap|Roadmap]]
- **Build and verify it:** [[Development and acceptance|Development-and-Acceptance]]

## Canonical references

- [Dual-track handbook v6.0](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md)
- [Stage A specification index](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md)
- [Concrete-learning test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/concrete-learning-tests.md)
- [Procedural-options test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/procedural-options-tests.md)
- [Repository README](https://github.com/everyxs/OptionMemory/blob/main/README.md) · [中文说明](https://github.com/everyxs/OptionMemory/blob/main/README.zh-CN.md)
- [Issues](https://github.com/everyxs/OptionMemory/issues) · [Milestones](https://github.com/everyxs/OptionMemory/milestones)

> Stage A and Stage B describe the product target. For accepted behavior and delivery evidence, see [[Current capabilities|Current-Capabilities]], the [Phase 4 acceptance record](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-acceptance.md), and the [auditable evidence index](https://github.com/everyxs/OptionMemory/blob/main/docs/acceptance-evidence/README.md).
