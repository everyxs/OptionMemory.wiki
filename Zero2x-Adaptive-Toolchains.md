# Adaptive toolchains for Zero2x scientific agents

> **Feature 2 of the Zero2x–Haina integration plan.** This is a future Phase 1 plan after Stage A acceptance. It builds on [[Cross-platform agent memory: Zero2x Geo–Astro demo|Zero2x-Geo-Astro-Demo]]. The bounded demonstration requires no Stage B feature or global planner.

## Objective

Add a ReAct-based orchestration layer to Haina's existing tool environment so that an agent can dynamically select and combine Zero2x tools, generate parameters, handle failures, replan within explicit bounds, and save a validated toolchain for later reuse.

The intended outcome is a governed cycle:

```text
Task goal + agent memory
  → reasoning and tool selection
  → parameterized tool invocation
  → observation and error capture
  → bounded replanning
  → task-specific validation
  → versioned toolchain reuse
  → new evidence written back to memory
```

## Current state and existing resources

Haina and Zero2x currently operate as independent platforms with no cross-platform invocation mechanism.

The planning inventory for this proposal identifies **46 domain MCP services and 332 Skills** covering academic search, web retrieval, data parsing, astronomy, geoscience, and other scientific tasks. Implementation must enumerate the exact authorized subset rather than assume that every tool is available to every agent.

Existing OptionMemory capabilities provide source, fact, revision, capability, execution, and evaluation memory. DSH provides native scientist review, controlled execution, and held-out validation.

## Architecture

```text
User task + authorized context
  → OptionMemory recall
      current facts, corrections, affected state, prior tool runs
  → ReAct orchestration layer
      reason → act → observe → bounded replan
  → Zero2x tool adapter
      MCP services, Skills, and scientific tools
  → DSH controlled execution and validation
  → OptionMemory execution evidence and toolchain versions
```

The ReAct layer proposes tool choices and parameters. It does not grant itself authority, bypass the Decision Gate, invoke arbitrary tools directly from natural-language output, or publish a toolchain without the applicable approval and evaluation.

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

### Toolchain record

Each proposed toolchain records:

```text
toolchain_id + version
task_signature + namespace + principal
ordered and conditional tool steps
exact tool versions and parameter schemas
mandate + effects + budgets
source observations and execution references
validation status + evaluation episodes
parent_toolchain_ref, when revised
```

A successful execution is evidence for a candidate toolchain, not automatic authorization for later execution or release.

## ReAct orchestration requirements

### Reason

- Recall only authorized, current task context.
- Exclude stale, superseded, contested, or affected results from current evidence unless their historical status is shown.
- Establish required inputs, outputs, effects, budgets, and data-location constraints before tool selection.

### Act

- Select only tools whose schemas, scope, availability, and declared effects are compatible.
- Generate parameters against the tool's input schema.
- Bind every invocation to an exact tool version and idempotency key.
- Route execution through the authorized adapter and Decision Gate.

### Observe

- Preserve inputs, outputs, errors, timestamps, external run IDs, and dataset snapshots.
- Keep unknown values and unavailable evidence as `null` or unresolved.
- Distinguish sidecar observations from native DSH executions.

### Replan

- Use bounded retries and a maximum planning budget.
- Distinguish parameter errors, unavailable tools, authorization failures, stale context, and scientific validation failures.
- Never retry an unauthorized or side-effecting invocation blindly.
- Return `ask`, `wait`, or a bounded failure when no eligible route remains.

### Validate and reuse

- Require task-specific deterministic validation and scientist review where applicable.
- Evaluate the exact toolchain version on disjoint held-out inputs before any release claim.
- Save the toolchain with exact versions, parent lineage, and applicable scope.
- Reuse only within the same or explicitly authorized scope.
- Replaying a completed toolchain must not duplicate remote side effects.

## Inputs and outputs

**Inputs:**

- Task goal and relevant context.
- Namespace, principal, mandate, and authorized effects/budgets.
- Available tool descriptors and current availability.
- Current and historical evidence from OptionMemory.

**Outputs:**

- A task-specific toolchain and execution result.
- Tool selections, parameters, versions, and observations.
- Bounded error-handling and replanning history.
- A validated toolchain candidate or released version when all applicable gates complete.
- New source-linked evidence written back to OptionMemory.

## Reuse assessment

| Component | Reuse decision |
|---|---|
| Zero2x scientific tools and Skills | Reuse through a normalized adapter, subject to actual authorization |
| OptionMemory recall and evidence lineage | Reuse as the memory and governance foundation |
| DSH review, OptionExecutor, and native evaluation | Reuse for controlled execution and validation |
| Zero2x tool adapter and normalized descriptors | Develop in Phase 1 |
| ReAct orchestration and bounded replanning | Develop in Phase 1 |
| Toolchain version and evaluation mapping | Adapt the Stage A candidate/Option/Model lifecycle |
| Generic MCP client | Develop or adopt a reviewed implementation; the current OptionMemory/DSH codebase has no generic MCP client |
| Domain-specific result and replay views | Develop for the demonstration |

## Demonstration scenario

Use the same geological literature and astronomical observation scenario as the [[Geo–Astro memory demo|Zero2x-Geo-Astro-Demo]].

### User task

> Combine the geological literature and astronomical spectrum to produce a traceable candidate relationship and validate it.

### Demonstration steps

1. Recall current literature facts, correction history, and affected relationships from OptionMemory.
2. Select an authorized chain such as academic search → data parsing → geoscience analysis → astronomical spectral analysis.
3. Generate schema-valid parameters and execute through the Zero2x adapter.
4. Inject one controlled tool failure and demonstrate parameter correction or an eligible replacement tool.
5. Record every observation and bounded replanning decision.
6. Complete scientist review and deterministic held-out validation in DSH.
7. Save the validated toolchain with exact versions and source/evaluation lineage.
8. Reuse it on a compatible task and show that replay creates no duplicate side effects.

The demonstration must not claim autonomous scientific discovery, unrestricted tool invocation, or capability release without the applicable evaluation evidence.

## Delivery sequence

1. **Inventory and adapter:** enumerate authorized tools, normalize descriptors, and implement authenticated invocation.
2. **Memory-driven ReAct:** add context recall, dynamic selection, parameter generation, observation capture, and bounded replanning.
3. **Governed reuse:** add toolchain candidates, exact versions, validation, approval, and held-out evaluation.
4. **Demonstration and acceptance:** run the Geo–Astro scenario, failure injection, replay, restart, and performance measurements.

## Acceptance criteria

The feature demonstration passes only when:

1. Tool selection is based on authorized task and memory context.
2. Every invocation records exact tool versions, parameters, and observations.
3. Unauthorized tools, data, effects, and budgets are blocked.
4. Failures trigger bounded and explainable replanning rather than unlimited retries.
5. Natural-language output cannot bypass the Decision Gate or invoke tools directly.
6. A toolchain is saved for reuse only after the required review and validation.
7. Held-out evaluation uses the exact toolchain version and disjoint inputs.
8. Replay and restart create no duplicate tools runs, assets, or side effects.
9. Unknown values and unavailable evidence remain unresolved.
10. LLM calls are measured separately for planning, remote models, and native evaluation.

## Later Stage B extension

A later production version may add continuous plan runs, leases, recovery, cross-host handoffs, stable team identity, broader memory scopes, and deterministic federated capability routing. Autonomous global multi-agent planning is outside this Phase 1 plan.

## References

- [[Cross-platform agent memory: Zero2x Geo–Astro demo|Zero2x-Geo-Astro-Demo]]
- [[Architecture and governance|Architecture-and-Governance]]
- [[Ingestion performance and LLM budget|Ingestion-Performance-and-LLM-Budget]]
- [GeoGPT user manual](https://geogpt-sg.zero2x.org/manual)
- [OneAstronomy agent and MCP update](https://oneastronomy.zero2x.org/news)
