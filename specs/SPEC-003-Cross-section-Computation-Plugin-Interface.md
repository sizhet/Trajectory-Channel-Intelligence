# SPEC-003 — Cross-section Computation Plugin Interface

**Research program:** Trajectory Channel Intelligence (TCI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and qualification pending  
**Dependencies:** [SPEC-001](SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md), [SPEC-002](SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md)

## 1. Purpose and scope

This specification defines an open family of cross-section computation plugins. A plugin constructs a computable cross-section from aligned passages and evaluates a query position against that cross-section. Construction and evaluation are paired because a membership result must be interpreted under the same geometric model, metric, parameters and version that produced the section.

The initial family preserves the original algorithm numbering: Algorithm 11 (centroid-radius), Algorithm 12 (observed passage union), Algorithm 13 (convex cross-section), and Algorithm 14+ (open extension family). These are baseline methods, not a ranking of intelligence or performance.

![Three cross-section construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

*Figure 4. Alternative construction methods operating on aligned passage evidence. Their regions and qualification boundaries need not coincide.*

The specification addresses geometric membership, not domain correctness, causal validity, continuous trajectory containment or authorization to execute an action.

## 2. Architectural separation

The pipeline is:

```text
Native CCC trajectories
  -> alignment plugin (SPEC-002)
  -> extraction plugin (SPEC-002)
  -> passage set + provenance + section coordinate
  -> cross-section computation plugin (SPEC-003)
  -> immutable geometric artifact
  -> optional index (SPEC-004)
  -> membership evaluation
  -> domain/evidence qualification (SPEC-005)
  -> residual and candidate evolution (SPEC-007)
```

The cross-section plugin MUST NOT silently align unrelated trajectories, infer missing passage evidence, or change the coordinate perspective. The caller selects a section and compatible perspective before construction. The optional index is derived from the geometric artifact; it is not the source of geometric truth.

Normative words MUST, SHOULD and MAY describe proposed conformance requirements, recommendations and optional capabilities respectively. They do not imply an existing certified implementation.

## 3. Common input contract

Let the section coordinate be `u`, with a section-local coordinate frame of dimension `d >= 1`. Let `P = {p_1, ..., p_m}` be a finite collection of eligible passage positions in that frame. For the initial Euclidean plugins, each position is a finite real vector and all positions share dimension, units, metric and frame version.

Each passage reference MUST resolve to its source record, including trajectory identity, extraction method, origin, qualification status and uncertainty when available. A passage can be observed, derived or generated; qualification does not change its origin. A construction policy MUST explicitly state which origins and qualification states are eligible. The conservative MVP policy admits qualified observed passages and qualified derived passages with traceable extraction provenance; generated passages require explicit opt-in.

A passage set is a collection of records, not merely a matrix. Duplicate positions from independent trajectories may be distinct evidence. Duplicate record identifiers MUST be rejected or deduplicated under a declared policy. Geometric deduplication MUST NOT erase provenance or silently change centroid weighting.

The input MUST include the section definition reference, alignment artifact reference, perspective reference, metric reference, passage references, construction parameters and policy version. Empty eligible sets return `insufficient_evidence`; they do not imply a universally empty or universally valid domain.

## 4. Plugin descriptor

A plugin registers a stable type/name identifier, implementation version and configuration schema version. The following YAML is illustrative, not a formal UTN schema:

```yaml
plugin_id: tci.cross_section.centroid_radius
algorithm_id: '11'
plugin_version: 0.1.0
configuration_schema_version: 0.1.0
supported_metrics: [euclidean]
supported_dimensions: [1, 2, 3]
capabilities:
  build: true
  evaluate: true
  update: false
  certify_block: true
  residual: true
  deterministic: true
residual_kind: centroid_radius_margin
boundary_policy: closed
```

Capabilities MUST describe actual supported operations. A plugin that cannot certify blocks MUST NOT claim that capability. Support for arbitrary dimensions, non-Euclidean metrics, weighted evidence, incremental updates or exact signed distance is optional and must be declared independently.

## 5. Required interfaces

The following language-neutral signatures define the logical contract. Names and serialization are provisional pending integration with SPEC-001.

```text
build(passages, configuration) -> BuildResult
evaluate(cross_section, position) -> EvaluationResult
```

`configuration` contains the section and perspective references, policy, metric, algorithm parameters and numerical policy. `position` includes coordinates and the matching frame/perspective reference. An implementation may pass these as structured records rather than positional arguments.

Optional operations:

```text
update(cross_section, qualified_delta) -> BuildResult
certify_block(cross_section, block) -> BlockCertificate
explain(cross_section, position) -> Explanation
```

An unsupported update MUST return `unsupported_operation` or be handled by an explicit rebuild orchestrator. It MUST NOT mutate the original artifact in place. `explain` may identify active geometric constraints and supporting passage references; it does not establish causal explanation.

## 6. Construction and evaluation results

A successful build produces a versioned immutable artifact with algorithm identifier, plugin version, section coordinate, frame, metric, parameters, source references, eligibility policy, numerical policy, representation payload and dependency fingerprint. Build statuses include `success`, `insufficient_evidence`, `invalid_input`, `unsupported_configuration` and `numerical_failure`.

Evaluation distinguishes operation status from membership. On successful, determinate evaluation, membership is `yes` or `no`. An unresolved numerical boundary, incompatible frame or unavailable artifact MUST NOT be converted to `no`.

```yaml
operation_status: success
geometric_membership: 'yes'
section_ref: section-017@3
cross_section_ref: region-017@5
plugin_id: tci.cross_section.passage_union
plugin_version: 0.1.0
boundary_status: on_boundary
residual:
  kind: ball_union_margin
  value: 0.0
  unit: m
  sign_convention: nonpositive_inside
domain_qualification: not_evaluated
execution_authorization: not_evaluated
```

The fields above are a proposed logical representation. SPEC-005 governs the complete qualification and residual contract. An indeterminate result carries a reason and no asserted Boolean membership. Missing evidence, computation failure and geometric exclusion are different outcomes.

## 7. Algorithm 11 — Centroid-Radius Cross-section

For a nonempty set of eligible Euclidean passages, define:

$$C = \frac{1}{m}\sum_{j=1}^{m}p_j,\qquad R = \max_j\|p_j-C\|_2.$$

For a finite extension parameter `s >= 0`, construct the closed ball

$$S_{11}=\{x:\|x-C\|_2\le R+s\}.$$

The membership evaluator returns yes exactly when the inequality holds under the declared numerical policy. The residual is

$$\Delta_{11}(x)=\|x-C\|_2-(R+s).$$

For this ball the expression is a signed radial margin, with nonpositive values inside. Construction takes O(md) arithmetic work; evaluation takes O(d). The stored geometry needs O(d) space, excluding evidence references.

```text
build_11(P, s):
    validate(P, s)
    C = stable_mean(P)
    R = max(norm(p - C) for p in P)
    return Ball(C, R + s)

evaluate_11(ball, x):
    margin = norm(x - ball.center) - ball.radius
    return classify(margin, numerical_policy)
```

The region contains every eligible input position in exact arithmetic. It may also include large unsupported areas, especially for separated clusters or outliers. It is useful as a low-cost coarse localization envelope, not automatically as a final qualification model. The arithmetic mean is not the center of a minimum enclosing ball in general. A weighted centroid or robust estimator is a distinct configured variant and requires independent qualification.

Incremental insertion changes the centroid and potentially every distance to it. Updating only the previous maximum radius is generally incorrect. An MVP may rebuild; a later incremental algorithm must establish equivalence or a declared conservative approximation.

## 8. Algorithm 12 — Observed Passage Union Cross-section

Assign each eligible passage a finite nonnegative radius `r_j` under a declared influence policy. Construct

$$S_{12}=\bigcup_{j=1}^{m} B(p_j,r_j),\quad B(p,r)=\{x:\|x-p\|_2\le r\}.$$

Membership is the Boolean OR of local continuous predicates:

$$x\in S_{12}\iff\bigvee_j(\|x-p_j\|_2\le r_j).$$

A useful residual is

$$\Delta_{12}(x)=\min_j(\|x-p_j\|_2-r_j).$$

Its sign characterizes membership in exact arithmetic. It is not generally the exact signed distance to the boundary of the union for interior points in overlapping balls. The evaluator MUST identify the residual kind rather than report an unspecified distance.

```text
build_12(P, radius_policy):
    validate(P)
    balls = [(p.position, radius_policy(p), p.ref) for p in P]
    validate_radii(balls)
    return BallUnion(balls)

evaluate_12(union, x):
    margin = min(norm(x - b.center) - b.radius for b in union.balls)
    return classify(margin, numerical_policy)
```

With constant-cost radius assignment, construction and direct evaluation take O(md) arithmetic work; geometry storage is O(md). Early exit is permitted for Boolean-only evaluation after a certified yes, but not when an exact minimum margin is requested.

The method can represent disconnected, nonconvex and multiply connected regions, depending on passage distribution and radii. It does not guarantee recovery of the true historical or feasible region. Radius selection is a method object: fixed radius, context-dependent radius, uncertainty-aware radius or locally learned radius can be independently registered. Measurement uncertainty must not be silently treated as permission to expand a feasible region.

Insertion can add a ball locally; removal and radius revision require dependency-aware index repair. A new passage must pass the eligibility policy before publication. Local expansion is not evidence that every newly covered point is valid.

## 9. Algorithm 13 — Convex Cross-section

Define the convex hull

$$H=\mathrm{conv}(P)=\left\{\sum_j\lambda_j p_j:\lambda_j\ge0,\ \sum_j\lambda_j=1\right\}.$$

$$H=\mathrm{conv}(P)=\left\{\sum_j\lambda_j p_j:\lambda_j\ge0,\ \sum_j\lambda_j=1\right\}.$$

$$H=\operatorname{conv}(P)=\left\{\sum_j\lambda_j p_j:\lambda_j\ge0,\ \sum_j\lambda_j=1\right\}.$$

The exact reference region with optional Euclidean extension `s >= 0` is

$$S_{13}=H\oplus B(0,s)=\{x:\mathrm{dist}(x,H)\le s\}.$$

$$S_{13}=H\oplus B(0,s)=\{x:\operatorname{dist}(x,H)\le s\}.$$

This region contains the eligible input positions and every convex combination of them. Convexity is a modeling assumption, not an observed fact. A forbidden gap between historical clusters may be filled by the hull.

Two implementation variants are proposed:

### 9.1 Direct hull variant (13A)

Construct a hull representation, then evaluate point containment or distance to the hull. In two dimensions, a conventional sorting-based hull algorithm takes O(m log m) time, and a straightforward scan of hull edges takes O(h) per query for a full-dimensional polygon with h vertices. Degenerate hulls (point or line segment) MUST use their correct lower-dimensional geometry. Higher-dimensional complexity depends on the hull representation and dimension; no universal bound is claimed here.

For `s > 0`, use actual Euclidean distance to the hull, not merely independently shifted supporting half-spaces, which can produce a different corner geometry. The margin `dist(x,H)-s` has the required membership sign but is not a general signed boundary distance. For `s = 0`, interior points also have zero margin; boundary status requires a separate containment/boundary test.

### 9.2 Generated-passage variant (13B)

Generate a finite set `Q` of points within H, including the original eligible positions, and reuse Algorithm 12 with declared radii. Generated interpolation points MUST retain derived or generated provenance under the common origin policy, and MUST NOT be counted as additional independent historical observations.

```text
H = convex_hull(P)
Q = interior_cover(H, resolution, budget)
S_approx = union(ball(q, r) for q in Q)
```

Sampling only hull edges is insufficient to guarantee interior coverage. A finite point set is not the convex hull. If Q is an epsilon-net of H (every point of H lies within epsilon of some q), and all q belong to H, then for a common radius r >= epsilon:

$$H\subseteq S_{approx}\subseteq H\oplus B(0,r).$$

For r = s and s >= epsilon, the approximation is an inner approximation of the extended hull and contains H, but may miss parts of the extended boundary. More generally, the Hausdorff distance between `S_approx` and `H ⊕ B(0,r)` is at most epsilon for a certified epsilon-net. Without such a coverage certificate, report approximation status as unverified. The two variants MUST have distinguishable representation identifiers and must not silently substitute for each other.

Construction cost depends on the number of generated points and requested coverage. A generation budget MUST prevent unbounded refinement. Convex hull approximation is a candidate engineering reuse of Algorithm 12 and SPEC-004, not a claim of superior performance.

## 10. Algorithm 14+ — Open plugin family

Possible future plugins include ellipsoids, anisotropic local regions, nonconvex polygonal models, density level sets, learned implicit regions and domain-specific predicates. These are research candidates, not required MVP features.

A new plugin MUST declare its representation, metric, boundary semantics, eligibility rules, numerical policy, supported residuals, failure behavior and qualification fixtures. A probability score or density estimate is not a Boolean membership predicate until a threshold and interpretation are specified. A non-Euclidean plugin cannot inherit Euclidean block certification without a valid proof or conservative bound.

Plugin identity must remain stable across artifact versions. Semantic changes require versioning and requalification. The registry SHOULD permit multiple methods for the same section, supporting comparison without overwriting evidence or prior results.

## 11. Numerical and boundary contract

The mathematical baseline uses closed regions. Exact equality at the boundary is yes. Floating-point implementation MUST declare how rounding, tolerance and uncertainty are handled. A numerical tolerance is not the geometric extension parameter s and must not silently change the modeled region.

One conservative implementation uses an error interval `[lo, hi]` enclosing the true membership margin. If `hi <= 0`, return yes; if `lo > 0`, return no; otherwise return indeterminate and optionally refine. A heuristic tolerance band without a justified error bound is a declared approximation, not a certificate. NaN, infinity, negative radii, inconsistent dimensions and unknown coordinate frames must be rejected.

Distance computation SHOULD use stable norms and consistent units. Boundary status is separate from membership and may be `interior`, `boundary`, `exterior`, `unresolved` or `not_evaluated`. A zero residual does not universally imply a boundary, as illustrated by the unextended convex hull.

## 12. Index integration and conservative block certification

SPEC-004 defines the Variable-size Block Index. A plugin may provide conservative block certificates with three states: fully inside, fully outside, unresolved. Only certified states may bypass direct evaluation. The index MUST bind to the exact geometry artifact and numerical policy versions.

For an axis-aligned closed block `[a,b]` and ball center p, the squared minimum distance to the block is the sum of squared coordinate distances from p to the intervals `[a_i,b_i]`. The squared maximum distance is the sum of `max((p_i-a_i)^2,(p_i-b_i)^2)`.

For a ball of radius r, a block is fully inside if the maximum distance is at most r, and fully outside if the minimum distance is greater than r. For a union, one ball covering the entire block is sufficient for an inside certificate; all balls disjoint from the block is sufficient for an outside certificate. These tests are conservative but incomplete: several balls may jointly cover a block without any one ball covering it.

Unresolved blocks may be subdivided or evaluated directly. A hash lookup can provide fast access to a known block address, but arbitrary variable-size indexing does not guarantee a single lookup or constant total query cost. Address resolution, memory, boundary checks and update costs must be measured separately.

## 13. Evidence and qualification boundaries

Construction is a geometric operation conditioned on evidence and configuration. It does not validate the underlying domain. A point may be geometrically inside yet violate a rule, resource constraint, temporal condition or subject-specific requirement. A point outside may represent a valid novel experience or an alignment error.

Evaluation results SHOULD carry the geometry artifact reference and, when requested, supporting passage or constraint references. Nearest passages are not necessarily causal explanations. Generated hull points do not increase independent sample count. Confidence, if supplied, requires its own interpretation and calibration; it cannot be inferred from the sign or magnitude of a residual alone.

Section-wise yes results do not certify containment between sections. A separate continuous segment or swept-region qualification is required for that claim.

## 14. Versioned update and CDE integration

The update path follows SPEC-007:

```text
observe residual -> localize source -> propose delta
 -> construct isolated candidate artifact
 -> repair/rebuild dependent index
 -> qualify candidate against independent fixtures
 -> publish new version or reject/defer
```

Candidate operations include adding/removing passages, changing radii, switching construction method, splitting a section or replacing a perspective. The published artifact remains immutable. A failed candidate must not corrupt the previous geometry or index. Publication requires consistent dependencies and an explicit policy decision. Rollback restores a prior computational snapshot; it does not undo external actions.

## 15. Deterministic worked fixture

Consider two eligible passage positions `(-2,0)` and `(2,0)` in a two-dimensional Euclidean section. Set `s=0.5` for Algorithms 11 and 13A, and both radii to `0.5` for Algorithm 12. Algorithm 11 produces a disk centered at the origin with radius 2.5. Algorithm 12 produces two disjoint disks. Algorithm 13A produces a capsule around the segment joining the passages.

| Query | 11 margin | 12 margin | 13A margin | 11 | 12 | 13A |
|---|---:|---:|---:|---|---|---|
| (-2,0) | -0.5 | -0.5 | -0.5 | yes | yes | yes |
| (2,0.5) | sqrt(4.25)-2.5 | 0 | 0 | yes | yes | yes |
| (0,0) | -2.5 | 1.5 | -0.5 | yes | no | yes |
| (0,1) | -1.5 | sqrt(5)-0.5 | 0.5 | yes | no | no |
| (3,0) | 0.5 | 0.5 | 0.5 | no | no | no |
| (2.5,0) | 0 | 0 | 0 | yes | yes | yes |

These are analytic expectations under exact arithmetic. If the intended domain consists of two separated local regions, the union matches that synthetic target. If the domain permits the connecting corridor, the convex model may be appropriate. The data alone do not decide which interpretation is correct. Independent labels or constraints are required.

## 16. Minimum conformance fixtures

The following fixtures define proposed tests, not executed results.

| ID | Test | Expected behavior |
|---|---|---|
| C01 | Empty eligible set | insufficient_evidence |
| C02 | Mixed coordinate frames | reject incompatible input |
| C03 | NaN or infinite coordinate | invalid_input |
| C04 | Negative extension or radius | invalid_input |
| C05 | Single passage, zero radius | only its position is inside in exact arithmetic |
| C06 | Duplicate record ID | reject or explicitly deduplicate |
| C07 | Distinct records at identical position | preserve independent provenance |
| C08 | Algorithm 11 input containment | every eligible input inside |
| C09 | Algorithm 11 fixture above | match analytic results |
| C10 | Algorithm 12 separated clusters | reject unsupported midpoint |
| C11 | Algorithm 12 overlapping balls | Boolean OR, not intersection |
| C12 | Algorithm 12 boundary | closed-region yes under exact arithmetic |
| C13 | Algorithm 13 collinear inputs | valid segment hull |
| C14 | Algorithm 13 single point | valid point hull |
| C15 | Algorithm 13 convex combination | inside direct hull |
| C16 | Algorithm 13 extension | Euclidean capsule for segment fixture |
| C17 | Algorithm 13B edge-only sampling | no unsupported interior coverage claim |
| C18 | Generated passage provenance | preserve origin and source dependencies |
| C19 | Uncertain numerical boundary | indeterminate or certified refinement |
| C20 | Index version mismatch | reject stale index or use direct evaluation |
| C21 | Union block certificate | no false certified inside/outside |
| C22 | Unsupported update | explicit status or declared rebuild |
| C23 | Failed candidate update | published artifact unchanged |
| C24 | Geometric yes, domain constraint fails | separate domain rejection |
| C25 | Same input and deterministic configuration | equivalent geometry and membership |
| C26 | Residual request with early exit | compute requested residual or report unavailable |

Property-based tests SHOULD cover translations, rotations and uniform unit scaling with correspondingly transformed radii, as appropriate for Euclidean methods. Numerical tests must include extreme scales and near-boundary cases. Deterministic equivalence does not require byte-identical serialization unless canonical serialization is explicitly promised.

## 17. Performance and method comparison

Measure build latency, query latency distributions, geometry memory, index memory, update cost, unresolved fraction and fallback cost separately. Compare direct evaluation against indexed evaluation on identical geometry. Report dimensionality, passage count, query distribution, hardware, numerical policy and cache state.

False acceptance and false rejection require independently specified domain labels. Report denominators and indeterminate rates rather than treating unresolved queries as negative examples. Separate geometric approximation error from domain model error and alignment error. Use held-out trajectories or source/time groups to reduce leakage from correlated passages.

The baseline comparison includes Algorithm 11, Algorithm 12 direct, Algorithm 12 indexed, Algorithm 13A and optionally Algorithm 13B. Compare 13B against 13A for geometric approximation as well as against independent domain labels. No universal performance or accuracy advantage is assumed.

## 18. Growing method intelligence

Each plugin is a method asset with an explicit capability boundary. The method registry may organize observations of successful and failed uses into Method Trajectories and Method Channels. Residuals can suggest alternative radius policies, convexity tests, granularity changes, method switching or active observation.

Two-Ways CCC may support forward evaluation of candidate methods and reverse localization of methods satisfying desired cost, coverage or qualification constraints. Reverse search proposes candidates; it does not prove that a method will satisfy the constraints on unseen data.

The MVP uses manual method registration and selection. Later learning must distinguish the evidence used to select a method from independent evidence used to qualify it. Automated proposal, active imitation and CDE publication remain bounded by validation budgets and explicit policies.

## 19. MVP acceptance boundary

The first implementation SHOULD support finite 2D Euclidean positions, a common section frame, closed-region semantics, fixed radii, Algorithm 11, Algorithm 12 direct evaluation and Algorithm 13A including degenerate hulls. Algorithm 13B is optional until coverage and approximation contracts are implemented. Index acceleration is an independent integration milestone. The first release does not require LLMs, autonomous plugin generation, high-dimensional hulls or distributed computation.

Acceptance requires passing the applicable fixtures, documenting unsupported optional capabilities, reproducing the deterministic example and preserving evidence and version references. Performance claims require measured results. The logical interfaces in this document are not yet a validated machine-readable schema.

## 20. Research navigation and contribution boundary

- [TCI-004 — Open Cross-section Computation Algorithms](../papers/TCI-004-Open-Cross-section-Computation-Algorithms.md)
- [TCI-005 — Variable-size Block Index and Hybrid Qualification](../papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md)
- [SPEC-004 — Variable-size Block Index and Boundary Evaluation](SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-007 — Incremental Channel Evolution and Rollback](SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [SPEC-008 — Method Selection and Learning Interface](SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EX-001](../examples/EX-001-Centroid-Radius-Channel-Lab.md), [EX-002](../examples/EX-002-Observed-Passage-Union-Lab.md), [EX-003](../examples/EX-003-Convex-Channel-Construction-Lab.md)

Centroids, Euclidean balls, Boolean unions, convex hulls, spatial indexing and interpolation are established mathematical and computational techniques. The proposed TCI contribution is their organization into an evidence-preserving, versioned, open method family with common construction/evaluation semantics, optional hybrid indexing and a path toward qualified method evolution. A systematic related-work review, implementation and independent experiments remain open.

## 21. Conclusion

A cross-section computation plugin is a small but reusable intelligence asset: it converts aligned experience into a computable region and provides a consistent membership operation. The open family allows different geometric assumptions to coexist, be compared, and evolve without redefining the underlying CCC evidence. This is the engineering foundation for trajectory channel localization, qualification and growing method intelligence.
