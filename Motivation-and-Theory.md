# Motivation and theory

> **Research question:** what must an agent remember, revise, price, and verify when its experience—and the agent itself—continues to change?

OptionMemory's answer is a **governed library of symbolic artifacts**. Facts, goals, procedures, and predictive models persist with explicit evidence and lineage. Capabilities are priced by their outcomes and costs. Library membership changes through measured selection. Every write has revision semantics.

The theory can be summarized in one sentence:

> **Priced capability + derived selection + substrate-native trust for long-term self-evolution.**

```mermaid
flowchart LR
    W["A changing world<br/>tasks · tools · models · hosts"] --> X["Experience<br/>observations · actions · rewards"]
    X --> L["Governed symbolic library<br/>data · knowledge · subtasks · options · models"]
    L --> P["Planner<br/>choose · combine · interrupt"]
    P --> A["Action"]
    A --> W
    A --> E["Settlement<br/>outcomes · costs · critique"]
    E --> L
    L --> G["Verification · revision<br/>selection · lineage"]
    G --> L

    classDef world fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    classDef memory fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    classDef action fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef govern fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    class W,X world;
    class L memory;
    class P,A action;
    class E,G govern;
```

## 1. Motivation: experience outlives its conditions

Long-lived LLM agents accumulate artifacts that can outlast the conditions under which they were learned:

- task rules and user needs change;
- tools, APIs, and host environments evolve;
- model backbones are replaced;
- Skills and workflows acquire new versions;
- other agents and people write into the same memory.

A memory system must therefore answer more than **“what similar text did I store?”** It must answer:

1. **Is this claim still supported?**
2. **What depends on it?**
3. **Is this capability still applicable, and at what cost?**
4. **Who changed it, under which authority, using which evidence?**
5. **What should happen when a prediction fails?**

The dangerous failure is **unregistered surprise**: a prediction fails, but the failure is never observed, recorded, or propagated. Its symptoms can include repeated expensive retries, high confidence after performance collapses, uncontrolled cascading invalidation, attribution errors, shrinking exploration, and recoveries whose apparent success leaves a contaminated library behind.

### The symbolic substrate changes the problem

LLM agents increasingly learn by writing symbolic objects: notes, rules, prompts, workflows, code, Skills, and policies. This has two important consequences.

**Learning becomes observable.** A symbolic write is a first-class event. Its source, dependencies, author, version, and evidence can be inspected directly.

**Learning becomes self-modification.** The artifacts being rewritten help determine the agent's future behavior. Each persistent write therefore needs justification, protection against unsupported authority, and a way to reverse or revise its consequences.

The theoretical problem is not only how to grow a library. It is how to govern its **birth, revision, use, dormancy, and revival** over an unending experience stream.

## 2. The Alberta Plan blueprint

The [Alberta Plan](https://arxiv.org/abs/2208.11173) frames this challenge through a **continuing agent** that learns from ordinary experience without a boundary between training and deployment.

| Alberta commitment | Meaning for a long-lived LLM agent |
|---|---|
| **Ordinary experience** | Learn from observations, actions, tool returns, and scalar or structured feedback rather than privileged environment state. |
| **Temporal uniformity** | Learning, planning, representation building, and evaluation continue throughout the experience stream. |
| **Computational scalability** | Prefer learning and search mechanisms that improve with additional computation. |
| **Other agents and intelligence augmentation** | Support multiple writers, explicit permissions, audit, and human–agent collaboration. |

Its base architecture combines perception, reactive policies, value functions, a learned transition model, and asynchronous planning. Its later steps add two mechanisms that directly inspire OptionMemory: **STOMP** and **Oak**.

### STOMP: features become plannable capabilities

STOMP—SubTask, Option, Model, Planning—constructs temporally extended capabilities from useful features of experience:

```mermaid
flowchart LR
    F["Useful features<br/>ranked from experience"] --> S["Reward-respecting<br/>Subtask"]
    S --> O["Option<br/>temporally extended behavior"]
    O --> M["Option Model<br/>predicted outcome + termination"]
    M --> P["Planning<br/>compose capability models"]
    P --> U["Use + outcome statistics"]
    U -->|"new utility"| F
    U -->|"unused or harmful"| D["Prune / retire<br/>OptionMemory: reversible dormancy"]

    classDef input fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    classDef capability fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef model fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    classDef govern fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    class F input;
    class S,O capability;
    class M,P model;
    class U,D govern;
```

A reward-respecting subtask preserves the main task's reward accounting. Solving it produces an Option; learning that Option's outcome model makes it available to planning. **Oak** adds utility-driven birth and death: structures that remain useful persist, while unused structures make room for new candidates.

OptionMemory retains this constructive loop but makes retirement **reversible**. Dormancy preserves lineage and allows re-evaluation when old evidence was incomplete or conditions change again.

### From the blueprint to OptionMemory

| Alberta concept | OptionMemory interpretation |
|---|---|
| Perception and state summary | Data projections, source references, and knowledge promotion |
| Features | Measurements and knowledge-layer predicates |
| Subtasks | Governed goal registrations outside the Horn truth closure |
| Options | Versioned, temporally extended, callable capabilities |
| Option models | Predictions of effects, cost, applicability, and termination calibrated from experience |
| Planning | A Planner that composes and selects among eligible capability models |
| STOMP | Bottom-up construction of subtask → Option → Model capability chains |
| Oak | Utility-sensitive lifecycle, extended with dormant/revivable assets and governance lineage |

The blueprint specifies the required learning discipline. OptionMemory investigates how that discipline changes when the evolving material consists of symbolic artifacts and the default proposer is an LLM.

## 3. Three theoretical pillars

```mermaid
flowchart TD
    C["Capability semantics<br/>What can be done, where, and at what cost?"]
    S["Selection semantics<br/>Which artifacts deserve to persist?"]
    T["Trust semantics<br/>Why should this write be believed or authorized?"]
    C --> I["Governed self-evolving library"]
    S --> I
    T --> I
    I --> Q["support(π) ⊆ E<br/>choose within the living library"]

    classDef capability fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef selection fill:#ffedd5,stroke:#ea580c,color:#7c2d12;
    classDef trust fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    classDef core fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    class C capability;
    class S selection;
    class T trust;
    class I,Q core;
```

The pillars answer different questions and share one ledger:

- **Options and the Alberta lineage** supply capability semantics.
- **Option Epiplexity**, a companion measurement theory, supplies a derived selection objective and an implementable admission gate.
- **AGM belief revision, truth maintenance, and provenance** supply native trust semantics for symbolic content.

## 4. Pillar I — capability semantics

### Five layers, two lines of growth

The theoretical ontology organizes persistent artifacts into **D/S/O/M/K** layers. Beliefs and capabilities grow along different paths but retain cross-layer references.

| Layer | Persistent content | Truth and governance |
|---|---|---|
| **D — Data** | Raw artifacts, measurements, trajectories, document projections | Source and lifecycle lineage; no direct Horn inference |
| **S — Subtask** | Goals, deliverables, constraints, initiation scope | Non-monotonic planning objects; goals are valuable or applicable rather than true or false |
| **O — Option** | Repeatable implementation or policy with initiation, execution, termination, and interface semantics | Usability, authorization, version, and lifecycle rather than factual truth |
| **M — Model** | Option-level predictions, evidence, expected effects, cost, applicability, and evaluation | Predictions can be calibrated against observed outcomes |
| **K — Knowledge** | Declarative world claims and certified capability claims | Horn closure where applicable, active justifications, belief revision, and truth maintenance |

The two growth lines are:

```text
Belief line:     data → fact candidate → evidence gate → knowledge + justification
Capability line: data → subtask proposal → Option + Model → evaluation/registration
                       → governed execution → settlement → capability knowledge
```

This separation prevents a parsed document from becoming a fact for free, and a proposed Skill from becoming an executable capability for free.

### Citizenship for persistent artifacts

A persistent entry is represented by a six-tuple:

```text
e = ⟨claim, layer, J, ε, ≺, verify⟩
```

| Field | Role |
|---|---|
| `claim` | The content, goal, program, or prediction being persisted |
| `layer` | Its ontological layer and applicable rules |
| `J` | Active justification edges for truth-bearing claims |
| `ε` | Typed evidence, confidence, utility, or calibration information |
| `≺` | Full lineage: source, actor, authority, transformation, and relevant model versions |
| `verify` | The protocol by which the entry can be checked or revised |

**Lineage and justification are distinct.** Lineage is required across layers and records history. Active justification edges belong to truth-bearing layers and drive failure propagation. A goal or program can become unavailable through its lifecycle without being logically false.

### The governed capability chain

OptionMemory expands capability into a `subtask:option:model` chain:

```text
subtask s = what should be achieved, within which scope
option  o = how the capability is implemented and terminated
model   m = what should happen, with which cost, evidence, and limitations
```

A knowledge-layer claim can summarize the certified chain:

```text
achievable(s, o, ε₀)
```

Its justification points back to the exact subtask, Option, Model, and evaluation evidence. The Planner can therefore ask both:

- **Declarative:** which premises or constraints hold?
- **Procedural:** which capability is currently achievable, with what estimated confidence and cost?

The broad theory also recognizes behavioral, cognitive, and maintenance Options—acting in the environment, querying or simulating over the library, and revising the library itself. The engineering architecture keeps their external effects behind controlled execution and governance boundaries rather than granting authority through an Option label alone.

## 5. Pillar II — selection semantics

A growing library needs an explicit objective. Adding every successful trajectory creates duplication, stale procedures, rising retrieval costs, and unmeasured authority. Deleting by recency or frequency alone loses rare but valuable knowledge.

### Option Epiplexity: a derived library objective

The companion **Option Epiplexity** theory treats persistence as an investment. An artifact earns its place when the computation or prediction value it provides amortizes its description, retrieval, maintenance, and governance costs.

A simplified density–usage view is:

```text
L_o(n) = |o| + n · c_s(|o|)
```

- `|o|` is the artifact's description cost.
- `n` is its expected use horizon.
- `c_s` is the per-use cost influenced by that representation.

Frequently used artifacts can justify richer representations; rarely used artifacts need compactness or dormancy. Shared structure in the library graph should be charged once rather than duplicated across every dependent.

This supplies a **derived selection principle**: retain an artifact when its expected net contribution justifies its total cost. It also motivates a weakened, implementable admission gate: structural audit plus investment pricing replaces an undecidable demand for a universal proof of beneficial self-modification.

### A two-timescale library objective

At the library level, OptionMemory writes the objective as:

```text
J(E, π) = Eτ~D_t[Eρ R(τ, ρ)] − λ · C_gov(E)
subject to support(π) ⊆ E
```

- `E` is the living artifact library.
- `π` is the policy that selects Options within that library.
- `R` is task reward or evaluated utility under the experience distribution.
- `C_gov(E)` includes description, evaluation, retrieval, maintenance, and governance costs.
- `λ` prices those costs against expected utility.

Two loops act on different time scales:

| Loop | Decision | Theoretical role |
|---|---|---|
| **Fast** | Choose and combine existing Options | Policy optimization within the living support set |
| **Slow** | Admit, revise, merge, demote, release, or revoke artifacts | Evolution of the library and its support set |

The invariant `support(π) ⊆ E` joins them: the Planner may choose only from currently living, eligible capabilities, while slow governance determines which capabilities exist in that eligible set.

Evolution strategies, textual revision, and gradient-based learning can be viewed through the shared score-function accounting pattern:

```text
∇J = E[F · ∇ log p]
```

They differ in the coordinate being changed, the proposal distribution, and where stochasticity enters. A frozen LLM can serve as a pretrained proposal distribution over symbolic candidates; settlement supplies typed fitness that keeps inferred priors separate from verified evidence. This is a common analytical lens, not a claim that every optimization method has identical guarantees.

## 6. Pillar III — trust semantics

Symbolic knowledge needs operations for correction and dependency failure. OptionMemory expresses every write as a change pipeline:

```text
proposal q
  → admission gate ν
  → truth maintenance / lifecycle propagation
  → immutable lineage ≺
```

### Admission: should this change enter?

The gate combines several checks:

1. **Belief-revision discipline:** consistency and minimal change in the spirit of AGM revision.
2. **Structural and investment audit:** inspect provenance, scope, dependencies, and expected net value.
3. **Write guards:** fidelity checks, anti-overgeneralization measures, namespace and authority validation.
4. **Protection and circuit breaking:** protect human-approved assets, bound automated deprecation, support dry runs, and isolate failures.

In the engineering architecture, truth admission and execution authorization remain separate. A declarative claim can pass the ν-gate without granting any action authority. A procedural candidate requires its own approval, package identity, mandate, evaluation, registration, and Decision Gate.

### Propagation: what else must change?

Truth maintenance follows active justification edges:

- retracting a premise can mark dependent claims `out`;
- an alternative valid justification can keep a conclusion active;
- restoring a premise can permit rederivation;
- capability claims can become unavailable when their supporting chain enters dormancy.

Lifecycle changes and truth propagation are related but distinct operations. Data, Subtask, and Option lineage records consequences without treating every historical link as an active truth justification.

### Lineage: who did what, and why?

The lineage record preserves sources, transformations, approvals, actors, permissions, verification, and relevant model versions. It supports audit, rollback, scoped re-evaluation, and accountability after compound changes.

The invariant is not permanent residence for every claim. It is **no unaccounted write**: content can be revised or retired while its history remains governable.

## 7. Interruption economics: commitment has a price

Classical options provide temporal abstraction: an agent can commit to a multi-step procedure before returning to higher-level planning. In an LLM agent, interruption and replanning consume context, tokens, retrieval, verification, and sometimes human attention.

A simplified classical comparison is:

```text
interrupt iff Q(s, o′) > V^o(s)
```

With switching costs, drift, and governance, OptionMemory uses the richer structural template:

```text
interrupt iff
  Q_t(s, o′) > V_t^o(s)
               + C_switch
               + uncertainty_penalty(t)
               + governance_cost(o′)
```

The motivating consequence is an **LLM interruption reversal**: when replanning is expensive, rigid commitment can outperform frequent interruption even when a locally better Option occasionally appears. Calibration matters in both directions—switching too late wastes work on a broken capability, while switching too often pays unnecessary deliberation costs.

This makes interruption a measurable economic decision rather than an unconditional preference for flexibility.

## 8. What evolves?

The deeper object of evolution is the agent's **belief state about the world and its own capabilities**.

A Skill file can remain unchanged while its applicability collapses. A model backbone can improve while an old Option Model becomes miscalibrated. A fact can remain historically authentic while no longer being the current working conclusion. OptionMemory therefore versions and evaluates relationships among:

```text
source evidence ↔ current claims ↔ capability implementations
                ↔ predictive models ↔ Planner decisions ↔ observed outcomes
```

This also explains why a successful run alone is insufficient. The system must distinguish:

- anticipated state from observed state;
- an inferred prior from telemetry-learned calibration;
- task success from external correctness;
- runtime demotion from permanent asset revocation;
- native execution evidence from simulated or imported trajectories.

## 9. Deliberate tensions in the LLM instantiation

The sources identify two places where an LLM-based implementation departs from a strict reading of the Alberta blueprint. Making these tensions explicit keeps the research measurable.

### LLM proposals versus ordinary experience

A pretrained LLM proposes structures from a hypothesis space shaped by its training, which is broader than the agent's own ordinary experience. OptionMemory constrains that advantage rather than treating generated text as evidence:

- bottom-up feature and task-signature ranking grounds candidates in actual activity;
- programmatic verification criteria remain separate from proposal generation;
- an LLM can name or structure a candidate without deciding its truth;
- inferred priors remain labeled until settlement and independent evaluation supply evidence.

### Batch distillation versus strict temporal uniformity

Frequent artifacts may eventually be distilled into parameters or another faster implementation. Proposal can be event-driven, but training or compilation often remains batch-oriented. The theory treats this as an explicit multi-timescale design decision: execution and read-side cognition run in the fast loop, governed writes occur at event time, and distillation or library-wide re-evaluation runs more slowly. A distilled replacement still enters as a probationary artifact and must pass evaluation before replacing its source chain.

## 10. The research program

Three connected works separate the foundation, construction, and measurement:

| Work | Role |
|---|---|
| **Option Epiplexity** | Derives the library objective, weakened admission gate, investment accounting, and conditions under which the ledger is meaningful |
| **OptionMemory** | Constructs the five-layer ontology, capability chains, change semantics, Planner interface, and governed lifecycle |
| **OptionBench** | Tests the construction on continuous, perturbed task streams with temporal uniformity and governance-sensitive measurements |

The evaluation motivation includes more than average task score. Important measurements include calibration under drift, contradiction and lineage coverage, cascade precision, interruption economics, rollback and recovery quality, cost-versus-utility behavior, and the morphology of collapse.

The shared research question is:

> **Are priced capability, derived selection, and substrate-native trust jointly sufficient for long-term self-evolution?**

[[Stage A|Home#stage-a-the-main-goal]] is the engineering test of the first practical slice: ordinary observations become governed memories and complete capability candidates, followed by approval, independent native evaluation, release, and later revision or revocation. [[Stage B|Roadmap#stage-b--continuous-learning-and-semantic-evidence]] extends that slice toward continuous learning, explanation, certification, and broader generalization.

## References and source material

### Project sources

- [OptionMemory paper — theory working document](https://github.com/everyxs/OptionMemory/blob/main/devNotes/OptionMemory论文-理论部分写作.md)
- [From Alberta Plan to self-evolving LLM Agent — slides](https://github.com/everyxs/OptionMemory/blob/main/devNotes/从%20Alberta%20Plan%20到自演进%20LLM%20Agent.pptx)
- [[Architecture and governance|Architecture-and-Governance]]
- [[Roadmap|Roadmap]]

### Foundational literature

- Sutton, Bowling & Pilarski. [The Alberta Plan for AI Research](https://arxiv.org/abs/2208.11173).
- Sutton et al. [Reward-Respecting Subtasks for Model-Based Reinforcement Learning](https://arxiv.org/abs/2202.03466).
- Sutton, Precup & Singh. *Between MDPs and Semi-MDPs: A Framework for Temporal Abstraction in Reinforcement Learning*. Artificial Intelligence, 1999.
- Alchourrón, Gärdenfors & Makinson. *On the Logic of Theory Change: Partial Meet Contraction and Revision Functions*. 1985.
- Doyle. *A Truth Maintenance System*. Artificial Intelligence, 1979.
- Green, Karvounarakis & Tannen. *Provenance Semirings*. PODS, 2007.
- Jiang et al. [SoK: Agentic Skills — Beyond Tool Use in LLM Agents](https://arxiv.org/abs/2602.20867).

> This page presents the project's motivating theory and research hypotheses. Formal guarantees, empirical validation, and delivered implementation behavior are established separately through the papers, OptionBench, and acceptance evidence.
