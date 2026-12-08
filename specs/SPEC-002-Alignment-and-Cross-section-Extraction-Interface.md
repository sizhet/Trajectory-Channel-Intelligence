# SPEC-002 — Alignment and Cross-section Extraction Interface

**Trajectory Channel Intelligence (TCI) · Engineering Specification · v0.1.0**  
**Status:** Proposed contract; implementation and conformance testing pending.

## 1. Purpose and scope

Historical trajectories rarely share identical sampling positions, timestamps, durations or event sequences. Equal array indices do not establish equivalent process states. This specification defines independent interfaces for establishing correspondence and extracting passages at common channel sections. It complements [SPEC-001](SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md) and [TCI-003](../papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md).

The normative terms MUST, SHOULD and MAY describe proposed conformance requirements, not existing implementation guarantees.

## 2. Architectural separation

![Trajectory alignment and cross-section extraction](../figures/Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png)

Three independent plugin families cooperate:

| Family | Input | Output | Responsibility |
|---|---|---|---|
| Alignment | Native trajectories and coordinate policy | Correspondence artifact | Establish comparable progress or state |
| Extraction | Correspondence, trajectories and section definition | Passage sets and diagnostics | Locate supported section crossings |
| Construction | Qualified or explicitly permitted candidate passages | Cross-section model | Construct a computable region |

Construction MUST NOT silently repair alignment. Extraction MUST NOT silently select a crossing merely because it produces a convenient region. Alignment MUST NOT overwrite native CCC evidence. Construction is specified in SPEC-003.

## 3. Common channel coordinate

Let a trajectory be an ordered sequence T = ((p_j, a_j, t_j)) where p_j is a position in a declared perspective, a_j references native CCC attributes, and t_j denotes optional time. Let U be a shared coordinate domain. A section identifier references a coordinate u in U and a versioned section definition.

U MAY be elapsed time, absolute time, arc length, normalized progress, reference-curve position, event stage or a logical milestone. These coordinates are not interchangeable. Normalized progress, for example, can align endpoints while misaligning intermediate events.

A coordinate policy MUST declare units, ordering, reference identity, admissible range, interpolation policy and missing-data policy. Categorical stages MUST NOT be interpolated numerically without an explicit semantic mapping.

## 4. Alignment artifact

For each trajectory, an alignment artifact defines a partial correspondence A_k(u) to one or more native sample references or segment locations. A correspondence is not necessarily a bijection. Missing intervals, repeated events and ambiguous mappings are first-class outcomes.

A segment location consists of endpoint references and a parameter lambda in [0,1]. A monotone alignment policy MUST preserve the declared traversal order; policies allowing reversal or repeated visits MUST identify visit and direction. A correspondence MUST retain the source trajectory version and coordinate-policy version.

## 5. Alignment plugin interface

```python
class AlignmentPlugin:
    def describe(self) -> CapabilityDescriptor: ...
    def align(self, request: AlignmentRequest) -> AlignmentResult: ...
```

`AlignmentRequest` contains trajectory references, perspective reference, coordinate policy, optional reference trajectory, optional anchors, configuration, tolerance and resource budget. `AlignmentResult` contains status, correspondence references, supported coordinate intervals, diagnostics, provenance and plugin version.

The plugin MUST declare supported coordinate types, dimensions, metric assumptions, monotonicity requirements, handling of repeated samples, and deterministic or stochastic behavior. A stochastic implementation MUST record seed and relevant configuration where reproducibility is supported.

## 6. Baseline alignment methods

### 6.1 Shared time

Use timestamps in a common clock and unit. Interpolate only between bracketing samples within the configured maximum time gap. Clock uncertainty and synchronization error MUST be recorded where relevant. Absolute time and elapsed time require distinct policies.

### 6.2 Arc length and normalized progress

For Euclidean positions define cumulative length L_j = sum of distances between successive positions. Normalized progress is L_j/L_last when total length is positive. Zero-length trajectories require an explicit degenerate-case policy. Repeated positions may produce identical progress values; their native occurrences remain distinct.

### 6.3 Event and milestone alignment

Match typed event anchors and their context. Repeated event types require occurrence identifiers or contextual matching. Missing anchors yield partial correspondence rather than fabricated events.

### 6.4 Reference-based alignment

Map trajectories to a reference curve or process skeleton. Nearest-position projection alone can be ambiguous near self-intersections. Direction, ordering, event context and continuity MAY constrain candidate correspondences. Dynamic time warping or other sequence matching methods MAY be registered as additional plugins, subject to explicit cost and admissibility policies.

## 7. Section definition

A section definition MUST identify its coordinate, perspective, extraction mode, reference geometry or event predicate, tolerance, and version. Two principal modes are distinguished:

- Coordinate sampling: obtain a trajectory position at a shared coordinate using a supported correspondence.
- Geometric intersection: intersect a trajectory with a specified geometric section, optionally restricted by aligned progress, direction or event context.

These modes need not produce the same passage. A time slice is not necessarily a plane perpendicular to a reference trajectory.

For a differentiable reference curve gamma(u) in Euclidean space with nonzero tangent, define the hyperplane H(u) by (p - gamma(u)) dot t(u) = 0, where t(u) is the normalized tangent. A zero tangent or undefined corner requires a declared alternative frame or an unresolved result. A local orthonormal basis Q for H permits section coordinates z = Q^T(p - gamma(u)). Frame orientation MUST be versioned and reproducible.

## 8. Extraction plugin interface

```python
class ExtractionPlugin:
    def describe(self) -> CapabilityDescriptor: ...
    def extract(self, request: ExtractionRequest) -> ExtractionResult: ...
```

The request references immutable trajectory versions, alignment artifact, section definitions, extraction policy, interpolation policy, tolerance and budget. The result provides per-trajectory and per-section outcomes, passage references, unresolved candidates, diagnostics and provenance. Partial success MUST be represented explicitly; an empty passage set MUST NOT be interpreted as proof that a channel is empty.

## 9. Piecewise-linear geometric extraction

For segment endpoints a,b and section origin c with unit normal n, let d_a = n dot (a-c), d_b = n dot (b-c). When endpoints have strictly opposite signs, the crossing parameter is lambda = d_a/(d_a-d_b), and p = a + lambda(b-a).

An implementation MUST distinguish proper crossing, endpoint contact, coplanar segment, no crossing and numerically unresolved case. It MUST deduplicate shared endpoint contacts without deleting distinct visits. A coplanar segment represents an interval of possible passages, not automatically a unique point. Tolerance MUST have declared units and MUST NOT turn an arbitrary near-plane point into exact evidence.

For numerical uncertainty near a classification threshold, return unresolved or use a documented robust predicate. A section frame MUST be checked for dimensional compatibility and orthogonality within tolerance.

## 10. Multiple crossings and missing passages

A trajectory can cross one section several times. Supported policies include retaining all crossings, selecting by an explicit visit identifier, selecting by direction and progress window, or deferring to domain qualification. A first-crossing policy is allowed only when declared and justified for the intended process.

If no admissible crossing is found, distinguish complete search with no crossing from incomplete coverage, missing data, unsupported perspective, ambiguity and budget exhaustion. These outcomes have different evidential meanings. A trajectory that ends before a section is not a negative example of membership at that section.

## 11. Interpolation and provenance

Linear interpolation is a derived estimate, not an observed sample. Higher-order interpolation MAY be used when its assumptions and error behavior are declared. Extrapolation is disabled by default. No interpolation may silently invent native CCC events, categorical attributes, permissions or causal transitions.

Every passage MUST reference its source trajectory, native endpoint or sample references, alignment artifact, section definition, extraction plugin and configuration. Preserve source origin separately from qualification. A passage obtained by interpolating observed endpoints has derived origin; hypothetical synthetic augmentation has generated origin. Neither becomes observed through validation.

## 12. Passage record (illustrative YAML)

```yaml
passage_id: passage:T1:S1:visit1
version: 1
trajectory_ref: {id: T1, version: 1}
section_ref: {id: S1, version: 1}
alignment_ref: {id: A1, version: 1}
source_samples: [T1-P0, T1-P1]
segment_parameter: 0.5
position: [1.0, 1.0]
section_position: [1.0]
position_unit: m
origin: derived
extraction:
  plugin: piecewise-linear-plane-intersection
  version: 0.1.0
  crossing_kind: proper
  visit_id: visit1
  direction: positive
qualification: not_evaluated
uncertainty:
  interpolation_error_bound: null
  bound_status: unknown
```

Field names are proposed logical contracts. They MUST be reconciled with the canonical SPEC-001 schema before implementation. Unknown uncertainty is not zero uncertainty.

## 13. Result status and error contract

Use separate operation status and per-section outcome. Proposed operation statuses are success, partial, invalid_input, unsupported, budget_exhausted and failed. Proposed passage outcomes are extracted, no_crossing, ambiguous, insufficient_evidence and unresolved. These are extraction statuses, not geometric membership or domain qualification statuses.

Diagnostics SHOULD identify the affected native references, coordinate interval, residual kind, tolerance and suggested next action. Errors MUST NOT be represented by an ordinary empty successful result. Retries MUST preserve source versions or explicitly declare a new request.

## 14. Residuals and uncertainty

| Residual family | Example | Candidate response |
|---|---|---|
| Coordinate | Clock offset or anchor mismatch | Recalibrate or realign |
| Correspondence | Nonunique projection | Add contextual anchors |
| Sampling | Excessive gap | Obtain additional observations |
| Interpolation | Deviation from withheld samples | Change interpolation or refine |
| Geometry | Near-parallel or coplanar segment | Robust predicate or alternative frame |
| Perspective | Encoding loses relevant state | Return to native CCC or switch view |
| Method | Repeated failures under a context | Propose alternative plugin |

Residuals MUST declare their semantics and units. A small geometric residual does not establish semantic equivalence. Error bounds may be propagated only under stated assumptions; uncalibrated scores MUST NOT be labeled probabilities.

## 15. Worked deterministic fixture

Consider a two-dimensional section x=1 with origin (1,0), normal (1,0), and local basis (0,1). Three trajectories have unequal sampling:

- T1: (0,0), (2,2). Crossing: (1,1), lambda=0.5.
- T2: (0,2), (0.5,2), (2,2). Crossing: (1,2), lambda=1/3 on the second segment.
- T3: (0,3), (2,3), (0,4). Crossings: (1,3) and (1,3.5), with opposite directions.
- T4: (0,5), (0.5,5). No crossing within observed support.
- T5: (1,6), (1,7). Coplanar interval, no unique passage without an additional policy.

With retain-all policy, T1–T3 yield four point passages with section coordinates 1,2,3,3.5. T4 yields no_crossing within observed support. T5 yields an unresolved interval under a point-only extraction contract. With positive-direction policy, T3 contributes only its first crossing. The choice of policy changes the construction input and MUST be recorded.

These are analytically derived expected results, not executed test results.

## 16. Incremental updates and dependency tracking

Alignment and extraction artifacts MUST reference immutable inputs. New samples MAY permit local recomputation when the coordinate policy and affected intervals remain stable. Normalized progress can change every earlier coordinate when total length changes; such an update may require global invalidation. A changed reference frame can invalidate section coordinates even when native samples are unchanged.

A candidate update SHOULD record affected correspondence intervals, passages, cross-sections, indexes and graph transitions. CDE publication MUST occur only after applicable qualification. Rollback restores artifact references; it does not reverse external actions. Concurrent updates MUST check the expected base version before publication.

## 17. Computational cost and execution policy

For a polyline with N segments, scanning one plane costs O(Nd) in d dimensions. A naive scan of K planes costs O(KNd). Sorted monotone coordinate sampling can use a two-pointer traversal in O(N+K) after coordinate construction, excluding output and dimensional arithmetic. Binary search is another option for independent queries. These bounds do not apply automatically to looping geometry or arbitrary alignment plugins.

Spatial indexes and interval indexes MAY reduce candidate searches. Their pruning MUST be conservative relative to the declared extraction model. Budgets SHOULD constrain candidate multiplicity, time and memory. Budget exhaustion MUST preserve uncertainty rather than silently dropping passages.

## 18. Two-Ways CCC and method learning

Forward computation asks which section passages are supported by a trajectory and a coordinate policy. Reverse computation asks which native intervals, observations or alignment conditions could support a desired section or resolve an ambiguity. Reverse results are candidates, not proof of causal feasibility.

An alignment method is itself a method object with capability boundaries, cost, evidence and failure history. Repeated residuals may motivate a new coordinate policy, perspective, anchor rule or extraction method. Candidate methods SHOULD be tested against independent fixtures before promotion. MVP method selection remains explicit and manually configured; autonomous learning is a later relay under SPEC-008.

## 19. Minimum conformance fixtures

| ID | Fixture | Expected behavior |
|---|---|---|
| A01 | Unequal sample counts | Correspondence independent of array index |
| A02 | Shared time, known linear segment | Correct interpolation and provenance |
| A03 | Excessive time gap | Insufficient evidence |
| A04 | Zero-length trajectory | Declared degenerate handling |
| A05 | Repeated event anchor | Ambiguity or contextual resolution |
| A06 | Nonmonotone mapping under monotone policy | Reject or unresolved |
| E01 | Proper crossing T1 | (1,1) |
| E02 | Unequal sampling T2 | (1,2) |
| E03 | Repeated crossing T3 | Two visits under retain-all |
| E04 | Direction filter T3 | One positive crossing |
| E05 | No crossing T4 | No crossing within observed support |
| E06 | Coplanar T5 | Interval or unresolved |
| E07 | Shared endpoint | Deduplicate same occurrence |
| E08 | Near-threshold predicate | Declared tolerance behavior |
| E09 | Zero tangent | Alternative frame or unresolved |
| E10 | Incompatible units | Reject unless explicit conversion |
| P01 | Interpolated passage | Derived origin, native references |
| P02 | Missing uncertainty bound | Unknown, not zero |
| V01 | Changed normalized length | Invalidate affected correspondence |
| V02 | Stale artifact reference | Reject or explicitly rebuild |
| B01 | Exhausted search budget | Partial/unresolved, not false absence |

Conformance requires recorded inputs, expected outputs, actual outputs and plugin versions. Numerical comparisons MUST use declared tolerances. These fixtures are proposed and have not been executed.

## 20. MVP and future relays

The MVP supports ordered two-dimensional Euclidean polylines, shared time or normalized progress, explicit plane sections, linear interpolation, retain-all and direction filtering, and traceable passage records. No LLM, distributed service, learned embedding or autonomous alignment discovery is required.

Future relays include event and logical alignment, multidimensional frames, uncertain observations, multi-perspective correspondence, active observation, learned alignment selection, and continuous swept-region qualification. Discrete section membership alone does not establish containment between sections.

## 21. Research navigation

- [SPEC-001 — Data Model](SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md)
- [SPEC-003 — Construction Plugin](SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [SPEC-005 — Qualification and Evidence](SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-007 — Evolution and Rollback](SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [SPEC-008 — Method Learning](SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EX-006 — Unaligned Trajectory Lab](../examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md)

Links to planned repository assets are intentional and require release-time verification.

## 22. Conclusion

Alignment establishes comparable coordinates; extraction establishes supported passages; construction establishes computable regions. Their separation allows each method to be independently qualified, replaced and evolved while preserving native evidence. Conventional interpolation, curve projection and plane intersection are inherited mathematical techniques, not claims of original mathematics. The proposed TCI contribution is their integration into an evidence-preserving, versioned, extensible structural intelligence contract. Implementation, comparative benchmarking and systematic related-work review remain open.
