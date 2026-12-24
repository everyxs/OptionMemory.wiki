# Cross-platform agent memory: Zero2x Geo–Astro demo

> **Feature 1 of the Zero2x–Haina integration plan.** This is a future demonstration plan after Stage A acceptance. The core demo requires no Stage B feature. Stage B becomes relevant for a later production federation with stable team identity, continuous cross-host plan runs, leases, handoffs, and broader memory scopes.

## Objective

Demonstrate how GeoGPT geological literature and OneAstronomy spectral observations can contribute to one governed research memory:

> Can an astronomical spectral observation be compared with impact-related mineral evidence extracted from GeoGPT literature, while preserving exact provenance and re-evaluating the comparison when the literature interpretation changes?

The demo shows evidence linkage, review, correction, dependency handling, and independent validation. It does not claim to discover an asteroid's origin, certify its composition, or release a learned capability without the applicable Stage A lifecycle evidence.

## Feature plan

| Planning field | Proposed plan |
|---|---|
| **Capability** | Zero2x-compatible cross-platform agent memory and a working Geo–Astro demonstration on Haina. |
| **Current state** | Haina and Zero2x are independent platforms with no cross-platform memory or invocation mechanism. |
| **Existing tools** | GeoGPT My Library, Reader, and Custom Extractor; OneAstronomy, Agent Builder, a custom spectral-analysis agent, and MCP tools; OptionMemory and DSH. |
| **Current interfaces** | Phase 1 uses read-only JSON/CSV exports and OptionMemory service APIs. Later phases may add authorized HTTP, OpenAI-compatible, or StreamableHTTP/SSE MCP interfaces where available. The adapter must not write mnestic directly. |
| **Inputs** | Geological literature and versions, mineral assemblages, absorption bands, source locations, spectra, dataset snapshots, extractor/agent/tool versions, and review/correction events. |
| **Outputs** | Source and revision chains, current facts, explicit Geo–Astro candidate relationships, affected/re-evaluation states, domain-specific GeoGPT and OneAstronomy views, and derived datasets. |
| **Reuse assessment** | Phase 1 adaptation. Reuse GeoGPT extraction, OptionMemory storage/revision, DSH review/controlled execution, and RocksDB persistence. Develop the Zero2x export ingestor, Geo–Astro mappings, spectral validator, and domain views. |
| **Functional demonstration** | Invoke Zero2x agents from Haina, import their evidence, complete scientist review and correction in DSH, mark dependent spectral comparisons as affected, and export geological and astronomical views. |

The related [[adaptive toolchain plan|Zero2x-Adaptive-Toolchains]] builds on this memory foundation.

## Stage boundary

The core demo uses:

- Read-only GeoGPT and OneAstronomy exports.
- `sidecar` evidence for imported records.
- OptionMemory source, fact, revision, and execution lineage.
- DSH for scientist review, correction, controlled implementation, and native held-out validation.
- One explicit correction-sensitive dependency chain rather than generalized autonomous propagation.
- One parent demonstration `plan_run`, with complete child STOMP runs when a composite Option flow is used, and DSH coordinating the workflow.

No global planner, continuous Stage B handoff, production team identity, or deep modification of existing Zero2x agents is required.

## Scientific workflow

```text
GeoGPT literature
  → impact-related minerals and spectral absorption bands

OneAstronomy observation
  → asteroid spectrum and associated observation metadata

DSH
  → reviews extracted literature values
  → links literature and observation through explicit identifiers
  → corrects literature evidence
  → marks dependent spectral comparisons for re-evaluation
  → runs deterministic held-out validation

OptionMemory
  → retains the complete cross-domain evidence and revision chain
```

## Required source material

### GeoGPT geological literature

Use two short synthetic or openly licensed papers about impact-related mineralogy.

Extract a fixed schema:

```text
literature_id
document_version
sample_id
geological_setting
mineral_assemblage
band_center_um
band_width_um
measurement_method
source_location
extractor_version
review_status
```

Example geological settings can include impact melt rock or shocked terrestrial material. Keep all values synthetic.

Include:

- One correct extraction for confirmation.
- One incorrect band or mineral value for DSH correction.
- One missing band measurement that must remain `null`.
- One revised literature version.

### OneAstronomy spectral observations

Use a custom Agent Builder agent or a prepared export for synthetic asteroid spectra.

Required fields:

```text
observation_id
target_id
spectrum_snapshot_ref
wavelength_unit
observed_bands
instrument_ref
analysis_run_id
agent_version
mcp_tool_versions
observation_time
```

The public OneAstronomy material does not establish that its specialized agents support this exact asteroid workflow. Use a custom spectral-analysis agent or export rather than assuming that LAMOST, BlinkVerse, or another existing agent supports it.

### Evaluation inputs

Create:

- `alpha` and `beta`: source literature and associated observations.
- `gamma` and `delta`: disjoint held-out spectra with known validator expectations.
- One duplicate export.
- One observation with incompatible wavelength units.
- One observation lacking an authorized dataset reference.

## Federation architecture

```text
GeoGPT My Library + Custom Extractor
  → geological literature export ───────┐
                                        ├─→ Zero2x export ingestor
OneAstronomy spectral-analysis export ──┘             │
                                                       ▼
                                        OptionMemory shared evidence memory
                                                       │
                                                       ▼
                                                    DSH
                                         ├─ Literature review/correction
                                         ├─ Explicit Geo–Astro relationship
                                         ├─ Dependent-result invalidation
                                         └─ Native gamma/delta validation
```

Large documents and spectra remain in authorized source storage. OptionMemory retains structured results, hashes, and sanitized source/snapshot references.

## Demonstration acts

### Act 1 — Extract geological evidence

Run GeoGPT Custom Extractor over the geological literature.

Show:

- The original document in Reader.
- Extracted mineral and absorption-band values.
- Page/table/row provenance.
- `sidecar` import into OptionMemory.
- Unreviewed values remaining outside canonical facts.

### Act 2 — Import the astronomical observation

Import the OneAstronomy analysis and establish an explicit relationship:

```text
relationship_id
literature_sample_id
observation_id
relationship_type = planetary_analogue_candidate
status = proposed
```

OptionMemory must not infer a relationship merely because names or descriptions look similar.

### Act 3 — Review and correct in DSH

A scientist reviews the literature extraction in DSH:

- Confirms one mineral assemblage.
- Corrects one absorption-band value.
- Leaves the missing band measurement as `null`.
- Approves a bounded spectral-validation workflow.

The corrected value becomes current while the original GeoGPT extraction remains historical evidence.

### Act 4 — Show cross-domain dependency handling

Before correction, display the proposed spectral comparison with its exact inputs:

```text
GeoGPT fact/version + OneAstronomy observation/snapshot
→ proposed spectral comparison
```

After correction, show:

```text
Corrected literature value
→ previous spectral comparison marked affected
→ re-evaluation required
```

The old comparison is not silently updated or treated as valid for the corrected literature value.

### Act 5 — Run native DSH validation

Implement one concrete controlled implementation named `geo-astro-spectral-validator@v1`.

It performs deterministic checks:

- Wavelength-unit normalization.
- Band-center and band-width compatibility.
- Required source and snapshot fields.
- Exact literature-fact and observation-version matching.
- Unknown-value handling.
- Duplicate-event detection.

Run it natively through DSH on `gamma` and `delta`.

Show:

- Two distinct DSH Option events.
- Actual inputs, outputs, and errors.
- Independent held-out validation.
- No source-episode validation.
- No duplicate verdicts on replay.

The validator reports structural and deterministic compatibility only. It does not certify the asteroid's composition.

### Act 6 — Return domain-specific views

Export two views of the same research state.

**GeoGPT view:**

- Current geological values.
- Literature source and DSH review lineage.
- Related astronomical observations.

**OneAstronomy view:**

- Spectral observation and snapshot.
- Exact geological evidence used for comparison.
- Current or affected status after correction.

Restart OptionMemory and replay both exports to show stable identities and no duplicate downstream work.

## One-month implementation sequence

### Week 1 — Scientific and export contracts

- Finalize the impact-geology and asteroid-observation scenario.
- Have a domain reviewer validate the relationship and its limits.
- Produce GeoGPT and OneAstronomy export fixtures.
- Create `alpha`, `beta`, `gamma`, and `delta`.
- Establish isolated OptionMemory/RocksDB and DSH.
- Record the existing regression baseline.

**Exit:** the scientific mapping is credible, exports contain the required provenance, and the baseline is green.

### Week 2 — GeoGPT evidence and DSH correction

- Implement the export ingestor and GeoGPT mapper.
- Add DSH review and correction.
- Build the literature source/revision lineage view.
- Prove replay and unknown-value behavior.

**Exit:** corrections have one current value with retained history, unknowns remain `null`, and replay creates no duplicate facts or revisions.

### Week 3 — OneAstronomy and native validation

- Add the OneAstronomy mapper.
- Implement explicit Geo–Astro relationships.
- Implement the correction-sensitive dependency chain.
- Build `geo-astro-spectral-validator@v1`.
- Run native DSH evaluations on `gamma` and `delta`.

**Exit:** dependent results become affected after correction, and independent DSH evaluations use distinct native runs without source-episode validation.

### Week 4 — Acceptance and rehearsal

- Test restart, replay, namespace isolation, and stale snapshots.
- Record actual fact, revision, review, execution, and evaluation IDs.
- Measure ingestion latency, storage amplification, and LLM calls by source.
- Produce GeoGPT and OneAstronomy result exports.
- Rehearse from a clean isolated environment.

**Exit:** the complete demo passes independently on clean isolated infrastructure with a runbook and explicit limitations.

## Acceptance criteria

The demo passes only when:

1. Every spectral comparison names its exact literature facts and observation snapshot.
2. Cross-domain relationships are explicit rather than inferred from text similarity.
3. A literature correction marks dependent comparisons for re-evaluation.
4. Unknown measurements and unresolved classifications remain unresolved.
5. GeoGPT and OneAstronomy exports remain `sidecar`.
6. Native DSH validation uses disjoint `gamma` and `delta` executions.
7. Replay and restart create no duplicate records or executions.
8. Namespace restrictions hold across both scientific domains.
9. The ingestor and deterministic validator require no LLM calls.
10. No asteroid-origin, composition-certification, or capability-release claim exceeds the evidence.

## Later Stage B extension

After the core demo is accepted, a production federation may add:

- Live authenticated HTTP/snapshot connectors.
- Stable principal and team identity.
- Personal, project, team, and approved cross-project scopes.
- Continuous plan runs, leases, recovery, and handoffs.
- Deterministic capability routing between Zero2x and DSH.
- Cross-host data-transfer mandates.
- Continuous re-evaluation and demotion.
- Evaluated semantic retrieval where it improves existing Zero2x search.

These are production-federation enhancements rather than prerequisites for the demonstration on this page.

## References

- [GeoGPT user manual](https://geogpt-sg.zero2x.org/manual)
- [OneAstronomy](https://oneastronomy.zero2x.org/)
- [OneAstronomy agent and MCP update](https://oneastronomy.zero2x.org/news)
- [[Evidence intake and observations|Evidence-Intake-and-Observations]]
- [[Ingestion performance and LLM budget|Ingestion-Performance-and-LLM-Budget]]
