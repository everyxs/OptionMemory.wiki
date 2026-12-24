# Development and acceptance

This page explains how to contribute without confusing implementation, specification iteration, and acceptance. For the canonical day-to-day lifecycle, Project status model, Definition of Done, and review cadence, use [CONTRIBUTING.md — Project workflow (plain text)](https://raw.githubusercontent.com/everyxs/OptionMemory/main/CONTRIBUTING.md).

## Start with the current repository

1. Follow [[Getting started|Getting-Started]] and run the baseline locally.
2. Read the [current implementation baseline and confidence labels](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md#01-current-baseline-and-confidence-labels).
3. Use the [repository reading paths](https://github.com/everyxs/OptionMemory/blob/main/devNotes/Dual-Track-Dev-Handbook-Line1-Procedural-Line2-Declarative.md#04-repository-reading-paths) for your role.
4. Read [Phase 4 acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/phase4-acceptance.md) and [required memory regression acceptance](https://github.com/everyxs/OptionMemory/blob/main/docs/memory-regression-acceptance.md).
5. Select an issue and read its linked specification before editing code.

For the first sprint, see the onboarding explanations in [#1 PR01A](https://github.com/everyxs/OptionMemory/issues/1) and [#2 PR01B](https://github.com/everyxs/OptionMemory/issues/2).

## Coordination model

- [Issues](https://github.com/everyxs/OptionMemory/issues) define work packages, dependencies, specification versions, and completion evidence.
- The [Delivery Project](https://github.com/users/everyxs/projects/2) tracks live ownership and review status; team access is managed separately.
- [Milestones](https://github.com/everyxs/OptionMemory/milestones) group the W13–W14, W15–W16, and W17–W21 targets.
- Repository Markdown remains authoritative for behavior, contracts, Change Logs, and historical acceptance.
- Pull requests contain implementation and specification changes together with actual test evidence.

Do not copy a roadmap entry into an issue and treat it as already implemented. Issue closure requires merged code and verification, not generated prose.

## GitHub workflow for new developers

### The basic objects

| Object | What it means here |
|---|---|
| **Issue** | A work request with scope, owner, dependencies, specification links, and completion criteria. Example: #1 PR01A. |
| **Project** | A board showing live status across issues. It does not replace the specifications or prove acceptance. |
| **Branch** | Your isolated line of development. Do not implement directly on `main`. |
| **Pull request (PR)** | A request to merge a branch, containing code/spec changes and actual test evidence for the experienced reviewer. |
| **Merge** | Inclusion into `main` by the authorized reviewer. An open or approved PR is not merged functionality. |

**PR01A, PR01B, and similar names are work-package identifiers, not GitHub PR numbers.** GitHub assigns a separate pull-request number when you open the PR.

The normal flow is:

```text
Ready issue
→ In progress branch
→ Author self-test
→ PR in experienced review
→ changes requested + another self-test iteration, if needed
→ reviewer approval and merge
→ post-merge main verification
→ Project Done and issue closed
```

### 1. Get access and prepare the repository

Ask the maintainer for repository and Project access. Repository write access and Project access are separate. Do not share access tokens with another developer.

Clone the repository, or update an existing clean checkout:

```bash
git clone https://github.com/everyxs/OptionMemory.git
cd OptionMemory
git switch main
git pull --ff-only origin main
```

Follow [[Getting started|Getting-Started]] for dependencies and initial verification. If you do not have repository write access, ask the maintainer how to proceed rather than bypassing the team workflow.

### 2. Choose and understand an issue

Open the issue from the [issue list](https://github.com/everyxs/OptionMemory/issues) or the [Delivery Project](https://github.com/users/everyxs/projects/2).

Before starting:

- Confirm that it is **Ready**, not Blocked.
- Confirm the Line 1/Line 2 label matches your responsibility and that you are assigned or have asked the maintainer to assign you.
- Read the objective, deliverables, exclusions, dependencies, and comments.
- Follow every specification and test-plan link in the issue. Check the recorded spec version.
- Check the [file ownership map](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md), including shared-file boundaries.
- Resolve any “specification clarification required” note with the experienced reviewer before editing an ambiguous contract or shared test file.

Dependency checkboxes in issue bodies are coordination aids, not automatic enforcement. Verify that the linked prerequisite issues are actually merged and accepted before starting dependent work.

Move the Project card from **Ready** to **In progress**. In this setup, Project status is maintained explicitly; opening a branch or PR does not automatically move the card.

### 3. Create a focused branch

Start from a clean checkout. Run `git status` first and deal with any existing work intentionally before changing branches.

```bash
git status
git switch main
git pull --ff-only origin main
git switch -c pr01a-lifecycle-foundation
```

The branch name is an example; use a short name tied to the work package. Keep the branch within the issue scope and ownership boundaries. Do not commit directly to `main`, rewrite shared history, or force-push.

### 4. Implement and self-test

Follow the issue's specification and the iteration loop below. Write focused tests before implementation where behavior is known, record expected failures, and refine the specification through its Change Log when evidence reveals an ambiguity.

Run focused tests before the full suite, and record exact commands and results:

```bash
pnpm build
pnpm test
```

Also run the issue's required isolated integration, migration, acceptance, and real-host scenarios. A build or unit-test result does not replace those requirements.

Review your own changes before committing:

```bash
git status
git diff
```

Stage only intended source, specification, test, and documentation files; do not include local databases, logs, backups, secrets, or unrelated generated files. Replace the example paths below with your actual files and write a commit message that names the specific change.

```bash
git add -- path/to/first-intended-file path/to/second-intended-file
git commit -m "feat: add the scoped candidate contracts"
```

Move the Project card to **Author self-test** while completing the evidence package. Keep it there until every required author check has an actual result and every failure has been classified.

### 5. Push and open a pull request

Push your branch:

```bash
git push -u origin pr01a-lifecycle-foundation
```

On GitHub, choose **Compare & pull request**. Confirm that the base is `main` and the compare branch is your branch. Fill in the PR description with:

```text
Refs #<issue-number>

Spec version: <version actually implemented>

Summary:
<what changed and why>

Scope and ownership:
<owned files/contracts and explicit exclusions>

Author self-tests:
<exact commands, actual results, and test counts>

Acceptance evidence:
<isolated environment, row/event/evidence IDs, and real-host links where required>

Specification iterations:
<Change Log, failure classifications, and changed expectations—or none>

Limitations and non-goals:
<what remains unimplemented or unverified>

Reviewer focus:
<contracts, risks, or scenarios requiring particular attention>
```

Prefer **`Refs #N`** rather than `Closes #N` for this workflow. `Closes` can automatically close an issue when the PR merges, before the required post-merge `main` verification is recorded. The reviewer/maintainer closes the issue after all completion criteria are satisfied.

Open the PR only with a complete author self-test package. Move the Project card to **In review** and request the experienced reviewer. Do not assign the other line's developer as a cross-reviewer.

### 6. Respond to review without losing the evidence trail

The experienced reviewer may approve or select **Request changes**. They independently reproduce required checks; generated prose and green claims without evidence are insufficient.

If changes are requested:

1. Move the card to **Changes requested**.
2. Discuss the contract before making a disputed semantic change.
3. Commit fixes to the same branch and push again; do not open a replacement PR just to hide history.
4. Update the specification and Change Log if the approved understanding changed.
5. Rerun focused tests and all affected required acceptance, recording new evidence.
6. Move through **Author self-test** back to **In review**, then request another review.

Respond to comments with the commit and evidence that address them, not merely “fixed.” Do not weaken a test or governance gate to preserve the schedule. Never approve or merge your own PR.

### 7. Merge, close, and continue

Only the authorized experienced reviewer merges eligible PRs. After merge, the reviewer reruns and records the required `main` build/tests. The issue can then be closed and the Project card moved to **Done**.

After the merge is confirmed, update your local `main`:

```bash
git switch main
git pull --ff-only origin main
```

A merged PR does not automatically prove the next dependent package is ready. The reviewer/maintainer confirms dependency completion, updates dependency records, and moves eligible cards from **Blocked** to **Ready**.

If anything remains unimplemented or unverified, record it as a limitation or follow-up rather than silently expanding the issue's completion claim.

## Small-team repository controls

OptionMemory remains a personal repository with three collaborators; an organization migration and formal teams are unnecessary. Give the two implementation developers Write access and the maintainer or third developer acting as experienced reviewer only the additional Maintain access their duties require. `CODEOWNERS` is optional and is not required for this setup.

CI runs on pushes and pull requests. **Branch protection is enabled on `main` and applies to administrators.** Pull requests are required, the `build-and-test` check must pass with the branch up to date, review conversations must be resolved, and force-pushes and branch deletion are blocked. While `everyxs` is the only collaborator, no independent approval is required; this enforces the PR/CI process, not an unavailable independent review. When all three collaborators are active, require one independent approval for implementation PRs and retain the no-author-self-merge rule. Do not require two approvals or introduce organization-specific review machinery.

See the repository [CONTRIBUTING.md](https://github.com/everyxs/OptionMemory/blob/main/CONTRIBUTING.md) for setup, CI, evidence, and documentation requirements.

## Ownership

### Line 1 — lifecycle, Learning Planner, and runtime

Owns the lifecycle ADR and procedural candidate storage/migration, registration and execution, release/revoke behavior, Learning Planner, Model transition/evaluation, runtime recovery, and associated acceptance. For unified observation learning, Line 1 also owns authority/privacy/identity/audit ADR decisions, bounded proactive Planner prompts, declarative context and fact/version hash binding, scheduler propagation, OBS-P tests, and OBS-A runtime/real-host evidence. Concrete learning adds implementation reuse/version lineage, runtime hypotheses, expected/actual effect evaluation, native held-out verification, and demotion. Unified procedural work adds immutable NL Option packages, inference/effect decisions, controlled NativeAdapter/OptionExecutor fulfillment, unified `planner_options`, deterministic retrieval, prequential fan-out registration, audit/hash propagation, and POL/GATE-NL/AUDIT/RET tests. Stage B adds stable individual identity and host/principal mapping with ID-01–03 and generalized abstract generation with GEN-01–08.

### Line 2 — dataStore, evidence semantics, and recall/lineage

Owns evidence contracts, connectors and semantic mappers, controlled evidence ingestion, recall/projection annotations, source/revision lineage, held-out packages, and evidence/regression documentation. For unified observation learning, Line 2 also owns the S7 ObservationPattern payload, deterministic declarative/procedural/mixed/unknown/insufficient classification, candidate/prompt lineage, S6 validation, live declarative-memory query, revision/reconciliation, OBS-C/OBS-D/DS-09–14 tests, and OBS-E evidence/documentation. One shared sidecar/semantic ingestion pipeline preserves concrete trajectory evidence and produces one projection set per source event. Unified procedural work adds StepTrigger payloads, general code/NL extraction, optional untrusted policy/merge proposals, fan-out verdict evaluation, delayed evidence, immutable merge and why-provenance, fixed Horn dependency queries, lexical candidate fallback, and STEP/DS-15–20/MERGE/DELAY/HORN/WHY/PROP tests. Stage B adds explicit personal/project/shared-team/approved cross-project profile scopes and broader versioned structured memories, with SCOPE-01–03 and MEM-01–03 acceptance cases.

Follow the exact [file ownership and shared-file merge order](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/README.md). Do not create an unowned parallel abstraction instead of using the owning line's contract.

## Review protocol

- Each developer designs and runs self-tests for their own work.
- **Line 1 and Line 2 do not cross-review.**
- One experienced reviewer handles weekly/biweekly architecture and evidence review, independent reproduction, approval or change requests, and merge.
- Initial review response is due within one business day.
- Author self-tests do not replace independent reviewer reproduction.
- No author approves or merges their own PR; any failed required gate blocks merge.
- Post-merge `main` build and tests must be rerun and recorded.

See the [complete review protocol](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/review.md).

## Specification iteration

Specifications are living drafts with explicit versions and Change Logs.

```text
spec draft
→ fixture / expected-failure test
→ implementation
→ focused result
→ classify the failure
→ update implementation, fixture, and/or spec
→ rerun focused tests
→ full regression and acceptance
→ record version and evidence
→ experienced review and merge
```

Failure classes are expected failure, implementation bug, fixture bug, spec ambiguity, changed understanding, and environmental failure.

Never change an expectation merely to match current implementation or hide a red test. Changes to gates, evidence authority, tool counts, R4, held-out independence, privacy, public APIs, or cross-line contracts require experienced-review approval.

See [iterative testing and spec change control](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/iterative-testing.md).

## Test tiers

1. Fixture and unit tests for shapes, invariants, and negative cases.
2. Isolated Mem integration for contract and gate semantics.
3. RocksDB migration, rollback, restart, retention, and idempotency.
4. Real OpenCode/DSH behavior for model-visible changes; mocks alone are insufficient.
5. Independent reproduction by the experienced reviewer.

Do not advance to the next tier while the current tier is red or its failure is unclassified.

Every increment must consider crash/retry/reconciliation, namespace and sensitive-path security, prompt injection, source authority, and explicit non-goals.

Performance acceptance must also cover asynchronous ingestion, storage amplification, replay avoidance, queue lag, and LLM-call budgets. See [[Ingestion performance and LLM budget|Ingestion-Performance-and-LLM-Budget]].

## Baseline commands

```bash
pnpm install
pnpm build
pnpm test
```

The current recorded regression is **38 files and 137/137 tests passing**; the original Stage A planning baseline was 37 files and 135 tests. Add new tests to the current baseline rather than replacing it. A recorded result is not a substitute for running the suite on your change.

Current acceptance entry points include:

```bash
node scripts/phase4_csv_acceptance.ts
node scripts/phase4_memory_stomp_acceptance.ts
```

Use isolated services and data roots as specified by each acceptance document. Never run migration or failure injection against production 9070 or production Markdown roots.

## Planned Stage A acceptance

The following are implementation targets, **not currently available pass evidence**:

- `scripts/stage_a_lifecycle_acceptance.ts` → `STAGE_A_LIFECYCLE_PASS`
- `scripts/stage_a_learning_acceptance.ts` → `STAGE_A_LEARNING_PASS`

Their requirements cover migration/rollback, governed lifecycle, passive learning without forced seeds, complete bundles, Model transitions, independent native evaluation, source authority, recovery, and existing bilingual/memory regression. Spec 0.5.0 retains the concrete-reuse scenario and adds trajectory-level natural-language Options, stepwise extraction, unified procedural retrieval, prequential fan-out, delayed evidence, and scoped Horn/provenance propagation.

Both NL and implementation-backed Options require complete Option + Model bundles, immutable packages, approval, registration, and Decision Gate for their declared fulfillment. NL Options use immutable trajectory-policy packages and controlled host inference. They do not directly invoke tools and do not validate a different policy or implementation through another Option's execution.

The [concrete-learning test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/concrete-learning-tests.md) retains alpha/beta source trajectories and gamma/delta disjoint native evaluations plus all earlier MIG/LRN/OBS/DS/LIFE requirements. The [procedural-options test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/procedural-options-tests.md) adds:

- **STEP-01–06** for code/NL stepwise extraction and replay.
- **POL-01–08** for complete policy bundles, trajectory scope, unified listing, and runtime expiry.
- **RET-01–06** for deterministic filtering, ranking, bounds, hashes, and Mem/Rocks parity.
- **MERGE-01–05** for immutable paraphrase merging and no support inflation.
- **DELAY-01–04** for pending/terminal evidence and recovery.
- **HORN-01–04** for fixed eligibility/dependency rules and no arbitrary activation.
- **WHY-01–04** for reversible sanitized provenance.
- **AUDIT-01–10** for one-execution/multi-candidate evaluation, eligibility, source/verdict deduplication, delayed feedback, overflow, and restart.
- **PROP-01–06** for scoped consequence propagation without support or authority transfer.
- **GATE-NL-01–06** for authorized inference, missing handlers, invalid output, excessive effects, and attempted tool bypass.

These are planned fixtures and tests, not files or passing results added by this planning change. Positive NL acceptance requires actual controlled OpenCode/DSH inference and independent verification; a missing-handler test covers only the blocked path.

The existing learning acceptance script—not a new script or pass token—must additionally report:

```json
{
  "stepwise_option_extraction": true,
  "prequential_candidate_fanout": true,
  "provenance_scoped_propagation": true,
  "nl_option_decision_gate": true,
  "nl_option_fulfillment_evidence": true,
  "deterministic_procedural_retrieval": true,
  "policy_merge_and_why_lineage": true,
  "negative_delayed_evaluation": true,
  "nl_tool_authority_preserved": true
}
```

Record actual observation envelope, declarative fact, procedural candidate, prompt event, native-evaluation Option event, and learning-context hash IDs as before. Also record `nlEvaluationOptionEventId`, `fanoutLearningRunId`, policy/package hashes, audit IDs, verdict keys, originating execution IDs, rule/evaluator versions, and affected-entity references. Sidecar-only evidence, generated prose, and model self-scores cannot satisfy native code or NL evaluation.

Unified observation work has four additional review gates:

1. **M0/W13:** approve authority, consent/identity/retention, public Planner and Option schemas, prompt semantics, concrete implementation/policy-package lineage, inference budget/privacy, fulfillment-adapter boundaries, fan-out identities, deterministic retrieval, fixed Horn rules, and propagation provenance before dependent work.
2. **PR04 integration:** both lines provide independent self-test packages; all existing OBS-P/OBS-D and new procedural-option suites pass on isolated Mem/RocksDB, including one execution with multiple per-candidate verdicts and no hidden-candidate injection, unsupported propagation, duplicate projections, or abstract generation.
3. **W14:** the experienced reviewer independently reproduces clean RocksDB and real OpenCode/DSH scenarios, inspects actual rows/logs and native code/NL evaluation, and verifies zero cross-namespace/principal leaks, unauthorized effects, personal evidence persisted without consent, sensitive injections, prompt-derived authority, source-episode validation, direct NL-to-tool execution, or duplicate assets.
4. **Post-merge/W16:** rerun build/tests and both acceptance scripts on `main`; revalidate observation correction, restart, retention/erasure, lineage, native independent evaluation, retrieval/propagation, and remote-source authority at the full Stage A exit.

A red or unclassified test blocks the next tier and merge. Contract changes return to the specification-change gate. Do not print a pass token or write a successful result file until every assertion has passed. Do not claim the full W16 Stage A exit from the W13–W14 sprint alone.

See [PR05 acceptance specification](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/pr05-acceptance.md), the [concrete-learning test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/concrete-learning-tests.md), the [procedural-options test plan](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/procedural-options-tests.md), and the [complete review checkpoints](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/review.md). For sanitized result artifacts, actual IDs, source hashes, and a verified CI result, see the [auditable acceptance evidence package](https://github.com/everyxs/OptionMemory/blob/main/docs/acceptance-evidence/README.md).

## Option flow and W16 acceptance (0.7.0)

After #7 and #8 merge, #9 and #10 may proceed in parallel under their established file/section ownership. [#21 PR05C](https://github.com/everyxs/OptionMemory/issues/21) depends on both and owns Markdown-lineage completion, the generic remote read-only connector, and W16 final revalidation. PR02A/B (#3/#4) retain their existing scope.

The canonical FLOW-01–08 suite in [procedural-options-tests.md](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/procedural-options-tests.md) covers:

1. Immutable implementation-backed Option flow packages with complete child bundle/version bindings and no Chain asset, Planner candidate field, third fulfillment kind, or plan-template activation.
2. OptionExecutor `waiting_children → resume → complete`, nested STOMP runs, and no root success before required children finish.
3. Independent child Planner bindings at runtime with Planner/version/context/decision/outcome evidence outside the learned bundle.
4. Bounded schema-valid argument correction with retry counts derived from persisted history.
5. Authorized complete-child-bundle replacement for unavailable tools and no automatic retry for permission denial.
6. Fixed failure branches with zero LLM calls and task-Planner recovery for unscripted failures.
7. Independent parent/child Model verdicts and exact-parent-flow native gamma/delta evaluation.
8. Cancellation, crash, restart, and replay without duplicate child runs, side effects, candidates, evaluations, verdicts, or releases.

The W15 acceptance result additionally requires `option_flow_execution`, `option_flow_pending_resume`, `nested_stomp_decision_gates`, `bounded_flow_error_recovery`, `independent_parent_child_verdicts`, `dynamic_planner_execution_evidence`, `fixed_flow_zero_llm`, and `flow_replay_idempotency`. Record actual flow hashes, parent/child events, Planner decisions, and evaluation IDs.

The W16 result adds `markdown_lineage_complete`, `remote_read_only_evidence`, `remote_sidecar_authority_preserved`, `option_flow_recovery_revalidated`, `dynamic_planner_evidence_revalidated`, and `stage_a_w16_revalidation`. Remote evidence remains read-only and sidecar-scoped and cannot silently become native user confirmation or native real execution.

These are planned checks, not current passing evidence. Use the existing learning acceptance script and result schema rather than adding another framework or pass token.

## Documentation precedence

When planning documents disagree, the current handbook defines this order:

1. Dual-track handbook v6.0 for staging, ownership, learning/evidence contracts, gates, and schedule.
2. Full domain roadmap for domain goals, phase baselines, and dataStore requirements.
3. Acceptance documents and phase baselines for historical evidence.
4. README for installation and everyday operation.
5. Week handbooks for implementation guidance subject to current overrides.

Current code plus actual reproduction evidence determines what works now. Target documents cannot establish acceptance by themselves.

## Safety checklist

- Isolate RocksDB, endpoints, fixtures, and Markdown roots.
- Back up before migration and prove rollback.
- Preserve historical IDs, J/≺, R4, the 97-record boundary, and current tool families.
- Keep `real`, `simulated`, and `sidecar` evidence separate.
- Do not directly write mnestic from dataStore or modify real `AGENTS.md` as a test side effect.
- Keep secrets and excluded contents out of all evidence and logs.
- Treat candidate implementation code as untrusted.
- Record limitations and stop conditions explicitly.
