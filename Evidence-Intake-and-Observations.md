# Evidence intake and observations

> This page explains the planned Stage A evidence pipeline. PR01B defines the contracts; connectors, classification, and the complete learning lifecycle are delivered by later work packages.

## The mental model

The evidence pipeline has three layers:

- **EvidenceEnvelope:** the outer provenance and replay container. It records source, namespace, content hash, connector/mapping versions, evidence mode, observation time, and deterministic identity.
- **Payload:** the source-specific content carried by the envelope. A payload can contain document content, trajectory data, an ObservationPattern, or a StepTrigger.
- **ObservationPattern:** a structured payload used for learning-relevant events. It records actor, source event, principal, consent, pattern scope/value, and influence provenance.

An observation is not automatically created for every envelope.

```text
Raw source
  → EvidenceEnvelope
      provenance, identity, evidence mode, replay handling
  → Payload-specific processing
      document / observation / trajectory / StepTrigger
  → Applicable mapping and governance gates
  → Projection, candidate, unresolved result, or governed asset
```

## What an envelope can produce

An envelope can lead to several different outputs:

- **DocumentProjection:** source-backed chunks for retrieval and inspection.
- **Raw trajectory projection:** imported execution history with external lineage.
- **FactCandidate:** a proposed declarative assertion awaiting the S6/ν-gate.
- **S1 candidate:** a proposed procedure awaiting approval, evaluation, and registration.
- **Evaluation package:** evidence for later held-out evaluation.
- **Unmapped or unresolved output:** insufficient or unsupported content with no candidate.

A projection states that content exists at a source with particular provenance. It does not assert that the content is true or authorized.

A source can produce both a projection and a candidate, but a projection does not automatically graduate into a candidate.

## Common intake steps

Every supported external source follows the same controlled boundary:

1. An authorized connector reads the source and rejects traversal, unauthorized symlinks, and prohibited content.
2. The connector computes the exact content hash and establishes sanitized source references.
3. Authority, privacy, namespace, and evidence-mode checks run before governed persistence.
4. The envelope receives deterministic identity and connector/mapping versions.
5. Replay handling returns `new`, `reused`, or `conflict`.
6. Source-specific mapping selects the document, observation, trajectory, or unresolved path.
7. Only applicable governance gates can create canonical facts or executable capabilities.

Changed source content creates a new envelope. Exact replay avoids duplicate projections, candidates, facts, and execution records.

## Markdown scenarios

### Reference-only documentation

```text
Markdown
  → source-backed chunks
  → DocumentProjection
  → bounded non-instructional retrieval
```

No observation or candidate is required.

### Declarative assertion

```text
“Build output is in dist”
  → ObservationPattern
  → classification = declarative
  → FactCandidate
  → declarative authority check
  → S6/ν-gate
  → governed fact with source and justification lineage
```

Classification does not itself make the assertion canonical.

### Correction

A correction creates a new source event and envelope while resolving to the same observation target. The replacement passes through the applicable fact gate and existing revision APIs. Partial correction returns `reconcile_required`.

### Personal or sensitive content

- Missing personal consent permits only transient processing and a bounded consent prompt.
- Denied consent prevents persistent observations, candidates, and raw payloads.
- Granted consent remains restricted to the approved principal and namespace.
- Sensitive and unsupported fields are excluded or reported as unmapped.

## Skill scenarios

### Reference-only Skill documentation

The Skill narrative can become a DocumentProjection. File presence supplies no execution or release entitlement.

### Procedural candidate

A sufficiently described package can produce an S1 candidate containing a complete proposed subtask + Option + Model bundle.

```text
SKILL.md + package
  → procedural mapping
  → S1 candidate, status = proposed
  → verifiable operator or standing-policy approval
  → immutable package registration
  → governed native execution
  → independent non-source evaluation
  → settlement/release, revision, or rejection
```

New executable code, expanded effects or budgets, wrong scope, material changes, and unresolved conflicts require the applicable escalation path.

## Trajectory and native-execution scenarios

Imported OpenCode/DSH trajectories remain `sidecar` evidence. They can propose candidates but cannot release them without independent native evaluation.

Native activity uses the existing Planner → Decision Gate → Option/Model/STOMP chain. It does not require a dataStore round trip.

## Mixed evidence

One source event can produce separate declarative and procedural components:

```text
One envelope
  → classification = mixed
  → FactCandidate → S6/ν-gate
  → S1 candidate → procedural lifecycle
```

The components share source references but not authority.

## Step triggers

A StepTrigger marks a concrete execution moment worth examining. It does not execute anything, create a candidate, call an LLM, or register a verdict.

| Trigger | Example evidence |
|---|---|
| `verified_output` | Output reference plus execution evidence |
| `state_change` | Different complete pre/post-state hashes |
| `explicit_error` | Concrete error code |
| `no_progress` | At least two consecutive identical complete state hashes |
| `terminal_feedback` | External terminal feedback reference |
| `user_feedback` | User feedback reference with applicable consent |

Run completion or stopping alone is not a trigger because it establishes neither success nor failure.

## Option flow and dynamic Planner evidence (0.7.0)

S7 and S8 preserve composition evidence without adding a Chain asset, Planner candidate component, separate toolchain store, or new relation.

- Reusable fixed flows are immutable implementation-backed Option packages. They reference complete child `subtask + Option + Model` bundles and exact versions, ordered steps, a bounded branch, schema-checked bindings, effects/budgets, and package hashes.
- Run-specific dynamic plans remain in Planner/plan-run events. Planner ID, instructions/inference versions, context/options hashes, decisions, and outcomes are execution evidence, not candidate components.
- Mappings preserve Option flow refs/hashes, child bundle/version refs, parent/child STOMP runs, normalized errors, parameter mappings, branches, retries, and recovery references. Missing bindings remain `unknown`/`null`.
- OptionExecutor uses `waiting_children → resume → complete`; waiting is not success. Scheduler only supplies generic persistence, dispatch, feedback, and resume triggers.
- Parent and child Models have independent verdicts. Child success cannot independently confirm the parent composition, which requires its own expected-effect evaluation on disjoint native episodes.
- Flow/package/child/Model material changes require a new Option version or scoped reevaluation. Dynamic Planner changes are evaluation-environment changes and do not automatically create Option versions.

Fixed deterministic flows make zero LLM calls. Dynamic Planner inference is measured separately from connectors, validators, fixed flows, and native evaluation. Internal recovery lineage does not activate the public Stage B S5 export.

## Delegated authority

Authority references connect a requested transition to verifiable host evidence and, for `policy_auto`, an operator-authorized standing policy.

Supported transitions are:

- `declarative_admission`
- `approval_registration`
- `probation_execution`
- `settlement_release`

A standing policy can delegate narrow automatic behavior by defining issuer, version, namespace, principal, task/procedure family, effects, budget, transitions, expiry, and revocation.

The discrepancy checker compares the request, evidence, and policy. An empty discrepancy list is not approval; the host must still resolve genuine evidence and run every applicable gate.

See [[Ingestion performance and LLM budget|Ingestion-Performance-and-LLM-Budget]] for the selective-processing and asynchronous-ingestion requirements.
