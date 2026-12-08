# TCI — MVP Validation Roadmap

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*  
Version: v0.1.0 | Status: Proposed research and engineering roadmap

## 1. Purpose and release boundary

This roadmap translates TCI's structural research claims into independently testable engineering increments. The initial deliverable is a deterministic computing core, not an autonomous intelligence system. The v0.1.0 research release is specification-first; publication of a specification does not certify an implementation.

![TCI overview](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

The governing principle is to establish a small qualified computation before expanding its capability boundary. Each increment must expose inputs, assumptions, outputs, evidence, failure modes, resource costs and version identity. Later research may fail without invalidating earlier qualified computations.

Read alongside [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), and [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md). RC-01–RC-08 and H-01–H-10 retain their program-level meanings. The gates below are engineering milestones, not replacements for those hypotheses.

## 2. Scope: minimum core versus research extensions

| Capability | Initial MVP | Deferred research |
|---|---|---|
| CCC trajectory | Ordered occurrences, native evidence references, 2D Euclidean position | Learned encoding, arbitrary metric spaces |
| Alignment | Common coordinate, piecewise linear interpolation, explicit missing/ambiguous status | Learned alignment, nonlinear correspondence |
| Cross-section | Centroid-radius, observed-passage union, convex hull plus extension | Learned shapes, high-dimensional adaptive models |
| Index | Dyadic quadtree, conservative block certificates, native fallback | Learned granularity and addressing policies |
| Qualification | Deterministic geometric membership, provenance, residual and independent oracle | Calibrated confidence, domain-specific learned qualification |
| Evolution | Manual candidate delta, full rebuild oracle, immutable versions | Autonomous branching and method evolution |
| Decision | Deferred to Gate II | Qualified channel graph and bounded search |
| LLM | Not required | Method proposals, active imitation and distillation |

The first MVP does not authorize external actions, predict market returns, infer geological deposits, or establish the existence of logical channels inside neural networks.

## 3. Four validation gates

| Gate | Deliverable | Main hypotheses | Relay priority |
|---|---|---|---|
| I — Computing Foundation | Reproducible deterministic core | H-01, H-02, H-03 | P0 |
| II — Channel Intelligence | Qualified selection, switching and reversible evolution | H-04, H-05, H-06 | P1 |
| III — Method Intelligence and Applications | Shared core, two domain adapters, bounded method selection | H-07, H-10; further H-02 | P2 |
| IV — Intelligence Development | Controlled LLM experiments | H-08, H-09; further H-10 | P3 |

RP-013 (evidence, replication and related work) applies throughout. These priorities describe implementation dependencies, not scientific importance. Gate III and IV experiments may proceed independently using frozen symbolic fixtures if their prerequisites are available.

## 4. Proposed implementation organization

The following is a candidate layout under `implementation/`, not a claim that these modules already exist.

```text
implementation/
  README.md
  src/tci/
    model.py
    alignment.py
    extraction.py
    plugins/
      centroid_radius.py
      passage_union.py
      convex_hull.py
    index.py
    qualification.py
    snapshots.py
    graph.py              # Gate II
    methods.py            # Gate III
  tests/
    unit/
    fixtures/
    property/
    integration/
  benchmarks/
  adapters/               # Gate III
  experiments/            # Gate IV or separate Relay
```

Python and local JSON/SQL storage are suggested starting choices, not mandatory standards. Pin dependencies and use a reproducible command-line runner. Keep native evidence, derived artifacts and experiment outputs separate. A minimal interface may be implemented in another language if the same conformance fixtures pass.

## 5. Gate I-A — Native evidence, alignment and extraction

Implement [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md) and [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md). Every passage must refer to a trajectory occurrence or source segment, an alignment version, a section definition, a coordinate perspective and an origin class. Observed, derived and generated passages must remain distinguishable; qualification is independent of origin.

![Alignment and extraction](../figures/Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png)

Support a common coordinate u, initially time or normalized progress, and a geometric section defined by a reference point and normal. Coordinate sampling and geometric intersection are distinct operations. For a segment with signed plane distances a and b of opposite sign, the intersection parameter is a/(a-b). Handle endpoint contacts, coplanar intervals, multiple visits, reversed direction and missing support explicitly. Do not silently select the first crossing.

**Acceptance:** replay EX-006 and SPEC-002 fixtures; preserve source references; reject incompatible units and perspectives; report ambiguous and missing cases without fabricating passages. Test nonuniform sampling, repeated timestamps, zero-length segments and nonmonotonic progress. Alignment accuracy on real trajectories remains a separate empirical question.

## 6. Gate I-B — Three cross-section plugins

![Three construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

Use [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md) as the contract. Construction and evaluation belong to a common versioned plugin family. Implement build and evaluate first; update, block certification and explanation are optional capabilities with explicit support flags.

For passages p_j in a common Euclidean section:

- Algorithm 11: centroid C = mean(p_j), radius R = max_j ||p_j-C||, region ||x-C|| <= R+s.
- Algorithm 12: union of closed balls B(p_j,r_j); membership is an OR over individual balls.
- Algorithm 13A: convex hull H of the passages, extended by a closed ball of radius s; membership is dist(x,H) <= s.
- Algorithm 13B (optional): generated interior samples and passage union with a declared approximation bound. Generated support must not be relabeled as observed evidence.

Require nonnegative radii and extensions, finite coordinates and explicit empty-input handling. Degenerate hulls (point or segment) are valid geometric cases. Preserve the declared boundary convention. For floating-point uncertainty, use a robust predicate or return unresolved rather than claiming certainty from an arbitrary epsilon.

### Reference fixture

Two passages (-2,0) and (2,0), extension/radius 0.5:

| Query | 11 | 12 | 13A |
|---|---|---|---|
| (0,0) | Yes | No | Yes |
| (0,1) | Yes | No | No |
| (2.5,0) | Yes | Yes | Yes |
| (3,0) | No | No | No |

These are analytical expectations, not new execution results. Differences are intentional model semantics, not necessarily implementation defects. A domain oracle is needed to decide which model is appropriate.

Replay EX-001–004. Compare against independently implemented geometric predicates; test permutation invariance, translation invariance, duplicates, tangency and degenerate cases. No plugin is presumed universally superior.

## 7. Gate I-C — Variable-size Block Index

![Hybrid qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

Implement [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md). For a block B and region S, certify INSIDE only if B is a subset of S, OUTSIDE only if B and S are disjoint, otherwise UNRESOLVED. A missing key is not an outside certificate. Boundary queries fall back to the native plugin or trigger qualified refinement.

For a closed rectangular enclosure and a ball, use minimum and maximum squared distances from the center to the enclosure. A union block is safely inside if one ball covers the entire block, and safely outside if all balls are disjoint. The inside rule is sufficient but not necessary. Use a consistent half-open addressing convention with conservative closed enclosures for certification.

Compare tree descent, level-key hashing and an optional finest-cell directory. Expected constant-time dictionary lookup is conditional on the addressing scheme; it does not imply constant memory or worst-case constant runtime. A variable-depth tree may require multiple steps.

### Prior limited computational evidence

EX-005 records a synthetic two-disk experiment with 65,536 queries per depth:

| Depth | Leaves | Directory entries | Native fallback | Recorded mismatches |
|---:|---:|---:|---:|---:|
| 2 | 16 | 16 | 32,768 | 0 |
| 4 | 64 | 256 | 6,144 | 0 |
| 6 | 256 | 4,096 | 1,152 | 0 |
| 8 | 880 | 65,536 | 264 | 0 |

The recorded experiment covers 262,144 query-depth combinations and 524,288 indexed evaluations across two addressing approaches. It was not rerun for this roadmap. The workload is exterior-heavy; directory entries are not measured memory bytes, and fallback counts are not latency measurements. Independent replication is required.

### Acceptance and benchmark protocol

Require zero definitive membership disagreements with the independent oracle on the registered deterministic fixtures. Report unresolved outcomes separately. Sample interior, exterior, boundary-heavy and shifted distributions; vary passage count, overlap, dimension and query volume. Measure build time, median and tail query latency, peak memory, update time, certificate coverage and fallback cost. Record hardware, software versions, seeds and warm-up procedure. Include direct native evaluation and a fixed grid baseline.

For build costs B_i and B_n and average query costs q_i and q_n, an illustrative break-even volume is (B_i-B_n)/(q_n-q_i) when B_i>B_n and q_n>q_i. Otherwise interpret the inequalities directly; include update and memory costs in real workloads. No speedup is assumed.

## 8. Gate I-D — Qualification and reproducibility

Implement [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md). Keep input validity, geometric membership, evidence qualification, domain qualification, execution authorization and observed outcome separate. The initial core may leave domain qualification and authorization not evaluated.

A residual is a typed discrepancy, not a probability or confidence score. For Algorithm 11 the radial margin is ||x-C||-(R+s); for Algorithm 12 use min_j(||x-p_j||-r_j). These margins need not be exact signed boundary distances or comparable across plugins. Preserve units and sign convention. For Algorithm 13A use dist(x,H)-s, which is not signed interior depth of the hull.

The test runner must report expected and actual results, source fixture, plugin version and failure classification. Separate oracle errors, implementation errors, approximation errors, alignment errors and model capability residuals. A successful replay establishes only the registered test scope.

## 9. Gate I exit checklist

- [ ] Data model and alignment contracts implemented and versioned.
- [ ] Three native plugins pass registered deterministic fixtures.
- [ ] Independent oracle and boundary-heavy property tests available.
- [ ] Conservative block index agrees with native and independent evaluation.
- [ ] Missing, invalid, ambiguous and unresolved inputs are explicitly represented.
- [ ] Provenance and residual records survive serialization and replay.
- [ ] Build/query/memory benchmarks recorded with reproducibility manifest.
- [ ] Minimal manual update can be compared with full rebuild; no stale certificate reused without proof.
- [ ] Independent reviewer can reproduce results from a clean environment.

All boxes are proposed acceptance tasks, not completion claims. Gate I can be released as a small standalone library even if no learned methods are implemented.

## 10. Gate II-A — Multi-perspective localization

![Multi-perspective channels](../figures/Fig-006-Multi-Granularity-and-Multi-Perspective-Channels.png)

Introduce multiple views of the same native evidence. Candidate localization may use a coarse metric or projected view, but final qualification must preserve required joint constraints. Independent marginal membership does not establish joint membership. Compare single-view, multi-view intersection, coarse-to-fine and native-only evaluation using the same evidence and budgets. Measure candidate recall, false acceptance/rejection, unresolved rate and computational cost. H-04 is supported only if gains survive held-out contexts and resource controls.

## 11. Gate II-B — Channel graph, selection and switching

![Channel graph](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

Implement [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md) and replay EX-007. Distinguish similarity, overlap, correspondence, refinement, lineage, dependency and transition edges. Only independently qualified transitions are candidates for execution, and execution authorization remains separate. A graph path must be replayed with state, guards, resources and context; individually feasible edges need not compose.

Forward Two-Ways CCC evaluates candidate paths toward goals. Reverse Two-Ways CCC discovers necessary conditions and missing evidence; it is not generally an inverse function. Test bounded search against exhaustive enumeration on small graphs. Include insufficient budget, missing permits, incompatible states, disconnected channels with qualified connectors, and overlapping channels without valid transitions. Budget exhaustion is unresolved, not proof of infeasibility.

## 12. Gate II-C — Residual-driven evolution and rollback

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

Implement [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md) incrementally: observe, localize, propose, stage, qualify, publish and restore. Start with single-writer immutable snapshots and manual proposals. Compare local updates with a full rebuild oracle. Publish atomically against the expected base version; stale proposals require rebase and requalification. Rollback publishes a new manifest referencing historical artifacts; it does not undo external actions or erase the evidence ledger.

Replay EX-008. A synthetic example uses centers (0,0),(1,0) and a newly qualified center (3,0), radius 0.6. A local union accepts the new center while rejecting (2,0); a global centroid envelope accepts (2,0). This is an analytical counterexample to indiscriminate expansion, not proof that branching is always preferable. If identical positions have conflicting labels under different contexts, geometric refinement alone cannot separate them; context evidence or abstention is needed.

Compare no change, unconditional expansion, full rebuild, local repair and contextual branching. Track false acceptance/rejection, old experience retention, branch count, routing ambiguity, update cost and rollback fidelity. Test merge, retire and defer as alternatives to proliferation. Gate II requires replayable state transitions and version consistency, not autonomous evolution.

## 13. Gate III-A — Growing method intelligence

![Method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

Use [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md) and EX-009. Register methods with version, input/output contract, hard preconditions, empirical support, counterexamples, unknown regions, resource limits and side effects. Begin with manually selected policies. Record method episodes as trajectories containing problem state, candidate methods, residual localization, qualification, cost and outcome.

Progress from static registry to flat episode retrieval, structured method channels and bounded learned selection. Compare equal evidence, candidate methods and budgets. Test on held-out problem families and contexts, not random near-duplicate episodes. Evaluate selection regret against a finite oracle where possible, invalid selections, abstention, transfer failures and maintenance cost. Separate experience learning, method learning and meta-method learning. Any learned policy remains subject to hard constraints and independent qualification.

## 14. Gate III-B — Discrete–continuous perspective intelligence

![Perspective unification](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

Treat transformation as a method object with preserved properties, approximation error, provenance and capability boundaries. Start with discrete passages to continuous region, continuous region to discrete index, and native boundary fallback. Compare fixed, conventional adaptive and learned transformation policies under matched accuracy and resource constraints. Test projection distortion, quantization, interpolation and numerical uncertainty. A shared structural identity does not imply mathematical equivalence or lossless conversion. H-10 remains open until controlled comparative evidence exists.

## 15. Gate III-C — Two cross-domain graduation projects

![AI-native architecture](../figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

Use a shared computing core with separate adapters and independent domain qualification. The candidate Structural Process Intermediate Representation is an interoperability hypothesis, not an established standard.

| Component | Market Informetrics (MI-SESI) | AI Geometrics / RDI |
|---|---|---|
| Native evidence | Time-stamped market events and observations | Spatial observations, surveys and historical events |
| Alignment | Time, event stage, normalized progress | Spatial reference, survey stage, event sequence |
| Channel | Historical pattern families | Candidate spatial or investigative experience corridors |
| Residual | Regime change, intervention, failed pattern | Missing observation, conflicting evidence, model discrepancy |
| Domain qualification | Temporal holdout, transaction costs, risk and data integrity | Geological constraints, spatial holdout, uncertainty and expert review |
| Active inquiry | What conditions or evidence are missing? | What did we miss; what should be observed next? |

For markets use chronological splits, point-in-time data, realistic costs and leakage checks. Historical replay is not evidence of future profitability. For geometrics use spatially separated holdouts and preserve sampling bias and coordinate uncertainty. Geometry alone does not establish mineralization. Start with synthetic or authorized historical data, offline replay and shadow evaluation; do not connect autonomous external execution to the MVP.

Compare existing modular domain software, shared SI core, LLM-assisted orchestration and LLM+SI where appropriate. Measure domain-specific accuracy, integration effort, reusable code, adapter size, validation burden, maintenance effort and failure recovery. Count actual engineering effort, not merely lines of code. H-07 requires comparative evidence of reuse without unacceptable loss of domain reliability.

## 16. Gate IV — Active trajectory channel distillation

![Implicit logical channels](../figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

![Active distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

Follow [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md) and EX-010. Begin with a finite symbolic environment and independent path oracle. Preserve full state occurrences, not just node names; graph compression must not introduce invalid recombinations.

| Group | Supervision |
|---|---|
| G0 | Question and answer |
| G1 | Answer and relevant knowledge |
| G2 | Single valid CoT |
| G3 | Shuffled CoT control |
| G4 | Multiple valid CoTs, flat representation |
| G5 | Structured channel organization of matched paths |
| G6 | Channel plus boundary, counterexample and switching supervision |

The central comparison is G4 versus G5. Match base model, data splits, knowledge, valid paths, token and compute budgets as closely as possible; separately control formatting and added relational information. Report remaining mismatches. G6 tests additional supervision, not the isolated effect of organization. Use multiple seeds and preregister primary endpoints and meaningful effect sizes before confirmatory runs.

Measure answer correctness, valid unseen path generation, invalid path detection, repair, switching and cross-domain transfer. Keep behavioral evidence distinct from internal representation and causal evidence. Hidden-state clustering and probing are exploratory; causal interventions need matched controls and tests for nonspecific degradation. A positive distillation result does not prove that pretrained LLMs internally implement CCC or TCI. No neural training or causal intervention is claimed in this roadmap.

## 17. Experiment manifest and evidence admission

```yaml
experiment_id: TCI-G1-INDEX-001
status: planned
claim_refs: [RC-03]
hypothesis_refs: [H-03]
fixture_refs: [EX-005]
implementation_commit: null
spec_version: v0.1.0
oracle_version: null
data_digest: null
split_policy: registered_synthetic_queries
seed: null
hardware: null
software_environment: null
primary_endpoints:
  - definitive_membership_disagreements
  - query_latency
  - peak_memory_bytes
secondary_endpoints:
  - fallback_rate
  - build_time
  - update_time
acceptance:
  deterministic_fixture_disagreements: 0
  comparative_performance_threshold: null
results: null
limitations: []
review_status: pending
```

This is a proposed manifest, not an executed experiment. Store raw outputs and exact reproduction commands, distinguish planned, executed, failed, qualified and independently replicated states. Use evidence classes F/S/A/C/E/R/M from Claims and Evidence. Negative and inconclusive results are admissible research assets. Freeze test sets and thresholds before confirmatory evaluation; exploratory tuning must use separate data. Report denominators, uncertainty intervals and missing values rather than replacing undefined metrics with zero.

## 18. Traceability and release discipline

| Work package | Main source | Examples | Claim |
|---|---|---|---|
| I-A | SPEC-001/002 | EX-006 | RC-01 |
| I-B | SPEC-003 | EX-001–004 | RC-02 |
| I-C/D | SPEC-004/005 | EX-005 | RC-03 |
| II-A/B | TCI-006/007/009, SPEC-006 | EX-007 | RC-04 |
| II-C | TCI-008, SPEC-007 | EX-008 | RC-05 |
| III-A/B | TCI-010/011, SPEC-008 | EX-009 | RC-06 |
| III-C | TCI-012, EXT-004 | EX-009 plus domain pilots | RC-07 |
| IV | EXT-005/006 | EX-010 | RC-08 |

Release each qualified increment with versioned interfaces, tests, known limitations, evidence records and migration notes. A failed gate should localize the residual, propose a bounded correction and rerun affected tests. Do not redefine success retrospectively. Candidate research thresholds in TESTABLE-HYPOTHESES require pilot calibration; no universal percentage gain is imposed here. A systematic related-work review and independent replication remain necessary before comparative novelty or performance claims.

## 19. Practical sequencing and resource discipline

A small team should first implement I-A and I-B, then I-C and I-D, before expanding the runtime. Prefer one end-to-end fixture over a large untested architecture. Parallelize independent oracle construction and documentation. Gate II may start with finite graphs and manual deltas. Gate III should reuse a frozen core in two small adapters before generalizing. Gate IV should begin with symbolic data generation and a small open-weight model only after the oracle and experimental controls are stable.

No calendar deadlines, staffing commitments or compute budget are assumed. Estimate them after a pilot. Stop or defer an increment when evidence is insufficient, cost exceeds its declared budget, or a simpler baseline already meets the objective. Keep advanced research in independent Relay Pieces rather than making the foundation depend on it.

## 20. Conclusion

TCI's engineering value should grow through qualified increments: discrete evidence, continuous cross-sections, conservative indexing, native qualification, channel decisions, reversible evolution and eventually method intelligence. Its scientific value depends on testing each proposed advantage against independent evidence and credible alternatives.

**Build the smallest qualified computation first. Let residuals identify the next intelligence to grow.**

Next research document: [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md). See also [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md) and [Implementation README](../implementation/README.md).
