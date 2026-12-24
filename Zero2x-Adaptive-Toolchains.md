# Adaptive toolchains for Zero2x scientific agents

> **Feature 2 of the Zero2x–Haina integration plan.** This is a future Phase 1 plan after Stage A acceptance. It builds on [[Cross-platform agent memory: Zero2x Geo–Astro demo|Zero2x-Geo-Astro-Demo]]. The bounded demonstration requires no Stage B feature, global planner, or separate ReAct orchestration engine.

## Objective

Reuse the OptionMemory Planner as the authoritative control plane and DSH as the reasoning layer so that an agent can dynamically select and combine Zero2x tools, generate parameters, handle failures, replan within explicit bounds, and save a validated toolchain for later reuse.

The intended outcome is a governed cycle:

```text
Task goal + agent memory
  → DSH reasoning and candidate decisions
  → planner_context / planner_options
  → planner_decision
  → Decision Gate
  → OptionExecutor + Zero2x tool adapter
  → observations and execution evidence
  → the next planner context
  → task-specific validation and versioned toolchain reuse
```

No parallel orchestration, replanning, or execution-state architecture is introduced.

## Current state and existing resources

Haina and Zero2x currently operate as independent platforms with no cross-platform invocation mechanism.

The planning inventory for this proposal identifies **46 domain MCP services and 332 Skills** covering academic search, web retrieval, data parsing, astronomy, geoscience, and other scientific tasks. Implementation must enumerate the exact authorized subset rather than assume that every tool is available to every agent.

Existing OptionMemory capabilities provide source, fact, revision, capability, execution, and evaluation memory. Its Planner exposes `planner_context`, `planner_options`, and `planner_decision`, with structured decisions including `execute`, `decompose`, `retry`, `replan`, `ask`, and `wait`.

DSH provides task reasoning, native scientist review, controlled execution, and held-out validation. Its detailed reasoning can remain transient; OptionMemory retains structured decisions and real observations rather than hidden chains of thought.

## Planner and DSH responsibilities

| Component | Responsibility |
|---|---|
| **DSH** | Understand the task, reason over current context, propose parameters, and generate the next candidate Planner decision |
| **planner_context** | Supply the active plan run, mandate, recent decisions, and scoped evidence |
| **planner_options** | Supply only currently eligible and reachable tool/capability implementations |
| **planner_decision** | Submit structured execute, decompose, retry, replan, ask, or wait decisions |
| **Decision Gate** | Enforce mandate, scope, effects, budgets, package identity, and approval before execution |
| **OptionExecutor** | Execute atomic implementations and Option-owned flows, including `waiting_children → resume → complete`, and record actual observations and outcomes |
| **Scheduler** | Provide generic inbox/outbox, leases, timers, decision dispatch, outcome feedback, and resume triggers without interpreting flows or selecting tools |
| **Zero2x adapter** | Translate authorized MCP services and Skills into controlled implementations and execution targets |
| **OptionMemory** | Preserve source, decision, execution, evaluation, and Option-flow-version lineage |

## Architecture

```text
User task + authorized context
  → OptionMemory recall
      current facts, corrections, affected state, prior tool runs
  → DSH reasoning
      candidate decisions and schema-constrained parameters
  → planner_context / planner_options
  → planner_decision
  → Decision Gate
  → OptionExecutor + Zero2x tool adapter
      MCP services, Skills, and scientific tools
  → observations, errors, and STOMP evidence
  → OptionMemory and the next planner context
```

The Planner controls execution and recovery. DSH supplies reasoning but receives no independent authority to invoke arbitrary tools or publish a toolchain.

## Tool and toolchain contracts

### Tool descriptor

Each available tool needs a normalized descriptor containing:

```text
tool_id + tool_version
host + endpoint_ref
input_schema + output_schema
required_scope + declared_effects + resource_budget
availability + idempotency semantics
implementation/package reference
```

Credentials stay in host secret storage and never enter prompts, evidence payloads, or logs.

### Reusable toolchain = immutable Option flow package

A reusable toolchain is an implementation-backed Option with an immutable flow package, not a separate Chain asset or parallel capability store. Each candidate records:

```text
option_id + version + package_ref + package_hash
task_signature + namespace + principal
complete child subtask + Option + Model bundle references and exact versions
ordered steps and one bounded conditional branch
schema-checked parameter bindings
mandate + effects + budgets
source observations and execution references
validation status + evaluation episodes
parent Option/version lineage, when revised
```

Dynamic Planner decisions are execution evidence rather than candidate components or a second task-specific flow store. OptionExecutor owns flow interpretation and `waiting_children → resume → complete`; Scheduler only provides generic persistence, dispatch, outcome feedback, and resume triggers. A successful execution is evidence for a candidate flow Option, not automatic authorization for later execution or release.

## Planner-native reasoning and execution

### Reason with DSH

- Recall only authorized, current task context through `planner_context` and memory reads.
- Exclude stale, superseded, contested, or affected results from current evidence unless their historical status is shown.
- Establish required inputs, outputs, effects, budgets, and data-location constraints before tool selection.
- Generate candidate decisions and parameters without persisting hidden reasoning as evidence.

### Select and act through the Planner

- Use `planner_options` to select only tools whose schemas, scope, availability, and declared effects are compatible.
- Validate DSH-generated parameters against the tool's input schema before submission.
- Represent tool steps through `decompose` and invoke them through structured `planner_decision` calls.
- Bind every invocation to an exact tool version and idempotency key.
- Route execution through the Decision Gate, OptionExecutor, and authorized Zero2x adapter.

### Observe

- Preserve inputs, outputs, errors, timestamps, external run IDs, and dataset snapshots.
- Keep unknown values and unavailable evidence as `null` or unresolved.
- Distinguish sidecar observations from native DSH executions.
- Refresh the next Planner context from actual stored evidence rather than from assumed tool success.

### Retry and replan

- Use existing `retry`, `replan`, `ask`, and `wait` decisions with bounded retries and a maximum planning budget.
- Distinguish parameter errors, unavailable tools, authorization failures, stale context, and scientific validation failures.
- Never retry an unauthorized or side-effecting invocation blindly.
- Return `ask`, `wait`, or a bounded failure when no eligible route remains.

### Validate and reuse

- Require task-specific deterministic validation and scientist review where applicable.
- Evaluate the exact Option flow package version on disjoint held-out inputs before any release claim.
- Save the flow Option with exact child bundle versions, package hash, parent lineage, and applicable scope.
- Map reusable decompositions into the Stage A candidate/Option/Model lifecycle through the existing registration gate rather than creating a parallel capability store.
- Reuse only within the same or explicitly authorized scope.
- Replaying a completed flow Option must not duplicate remote side effects, and the root Option cannot succeed while required children remain pending.

## How this retains the ReAct pattern

| ReAct concept | Planner + DSH implementation |
|---|---|
| **Thought** | DSH reasons over `planner_context`, current memory, and eligible Options |
| **Action** | A structured `planner_decision` passes through the Decision Gate to a controlled implementation |
| **Observation** | OptionExecutor records actual inputs, outputs, errors, and execution evidence |
| **Iterative adaptation** | DSH reads the updated context and submits `retry`, `replan`, `ask`, or `wait` |
| **Multi-step reasoning** | `decompose` and subsequent Planner decisions form a versioned toolchain |

The architecture therefore preserves the reason → act → observe → adapt loop without requiring a separate ReAct engine.

## Inputs and outputs

**Inputs:**

- Task goal and relevant context.
- Namespace, principal, mandate, and authorized effects/budgets.
- Available tool descriptors and current availability.
- Current and historical evidence from OptionMemory.

**Outputs:**

- A task-specific toolchain and execution result.
- Planner decisions, tool selections, parameters, versions, and observations.
- Bounded error-handling and replanning history.
- A validated toolchain candidate or released version when all applicable gates complete.
- New source-linked evidence written back to OptionMemory.

## Reuse assessment

| Component | Reuse decision |
|---|---|
| Zero2x scientific tools and Skills | Reuse through a normalized adapter, subject to actual authorization |
| OptionMemory Planner and evidence lineage | Reuse as the control plane and governance foundation |
| DSH reasoning, review, OptionExecutor, and native evaluation | Reuse for candidate decisions, controlled execution, and validation |
| Zero2x tool adapter and normalized descriptors | Develop in Phase 1 |
| Planner `decompose` to Zero2x step mapping | Develop in Phase 1 |
| Failure classification and bounded-replan policies | Develop in Phase 1 using existing Planner decisions |
| Toolchain version and evaluation mapping | Adapt the Stage A candidate/Option/Model lifecycle |
| Generic MCP client | Develop or adopt a reviewed implementation; the current OptionMemory/DSH codebase has no generic MCP client |
| Domain-specific result and replay views | Develop for the demonstration |

## Demonstration scenario

Use the same geological literature and astronomical observation scenario as the [[Geo–Astro memory demo|Zero2x-Geo-Astro-Demo]].

### User task

> Combine the geological literature and astronomical spectrum to produce a traceable candidate relationship and validate it.

### Demonstration steps

1. Recall current literature facts, correction history, and affected relationships through OptionMemory and `planner_context`.
2. Let DSH propose a chain such as academic search → data parsing → geoscience analysis → astronomical spectral analysis using eligible `planner_options`.
3. Submit schema-valid parameters and structured decisions through `planner_decision`, then execute through the Decision Gate and Zero2x adapter.
4. Inject one controlled tool failure and demonstrate parameter correction or an eligible replacement through existing `retry` or `replan` decisions.
5. Record every observation and bounded Planner decision.
6. Complete scientist review and deterministic held-out validation in DSH.
7. Save the validated toolchain with exact versions and source/evaluation lineage.
8. Reuse it on a compatible task and show that replay creates no duplicate side effects.

The demonstration must not claim autonomous scientific discovery, unrestricted tool invocation, or capability release without the applicable evaluation evidence.

## Delivery sequence

1. **Inventory and adapter:** enumerate authorized tools, normalize descriptors, and implement authenticated invocation.
2. **Planner-native reasoning loop:** connect DSH reasoning to `planner_context`, `planner_options`, and `planner_decision`, including parameter validation and observation refresh.
3. **Decomposition and bounded recovery:** map Planner decompositions to Zero2x steps and add failure classification and bounded retry/replan policies.
4. **Governed reuse:** add toolchain candidates, exact versions, validation, approval, and held-out evaluation.
5. **Demonstration and acceptance:** run the Geo–Astro scenario, failure injection, replay, restart, and performance measurements.

## Acceptance criteria

The feature demonstration passes only when:

1. Tool selection is based on authorized task and memory context and eligible `planner_options`.
2. Every invocation records exact tool versions, parameters, Planner decisions, and observations.
3. Unauthorized tools, data, effects, and budgets are blocked.
4. Failures use bounded and explainable `retry` or `replan` decisions rather than unlimited retries.
5. DSH or natural-language output cannot bypass the Decision Gate or invoke tools directly.
6. A toolchain is saved for reuse only after the required review and validation.
7. Held-out evaluation uses the exact toolchain version and disjoint inputs.
8. Replay and restart create no duplicate tool runs, assets, or side effects.
9. Unknown values and unavailable evidence remain unresolved.
10. LLM calls are measured separately for DSH reasoning, remote models, and native evaluation.

## Later Stage B extension

A later production version may add continuous plan runs, leases, recovery, cross-host handoffs, stable team identity, broader memory scopes, and deterministic federated capability routing. Autonomous global multi-agent planning is outside this Phase 1 plan.

## References

- [[Cross-platform agent memory: Zero2x Geo–Astro demo|Zero2x-Geo-Astro-Demo]]
- [[Architecture and governance|Architecture-and-Governance]]
- [[Ingestion performance and LLM budget|Ingestion-Performance-and-LLM-Budget]]
- [GeoGPT user manual](https://geogpt-sg.zero2x.org/manual)
- [OneAstronomy agent and MCP update](https://oneastronomy.zero2x.org/news)
