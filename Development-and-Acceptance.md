# Development and acceptance

This page explains how to contribute without confusing implementation, specification iteration, and acceptance.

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

## Ownership

### Line 1 — lifecycle, Learning Planner, and runtime

Owns the lifecycle ADR and procedural candidate storage/migration, registration and execution, release/revoke behavior, Learning Planner, Model transition/evaluation, runtime recovery, and associated acceptance.

### Line 2 — dataStore, evidence semantics, and recall/lineage

Owns evidence contracts, connectors and semantic mappers, controlled evidence ingestion, recall/projection annotations, source/revision lineage, held-out packages, and evidence/regression documentation.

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

## Baseline commands

```bash
pnpm install
pnpm build
pnpm test
```

The documented starting regression is **37 files and 135/135 tests passing**. Add new tests to this baseline rather than replacing it. The historical result is not a substitute for running the suite on your change.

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

Their requirements cover migration/rollback, the governed lifecycle, passive learning without forced seeds, complete bundles, Model transitions, independent held-out evaluation, source authority, recovery, and existing bilingual/memory regression.

Do not print a pass token or write a successful result file until every assertion has passed. Do not claim the full W16 Stage A exit from the W13–W14 sprint alone.

See [PR05 acceptance specification](https://github.com/everyxs/OptionMemory/blob/main/devNotes/stage-a/pr05-acceptance.md).

## Documentation precedence

When planning documents disagree, the current handbook defines this order:

1. Dual-track handbook v5.5 for staging, ownership, learning/evidence contracts, gates, and schedule.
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
