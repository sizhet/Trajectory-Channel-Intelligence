# SPEC-005 — Qualification, Residual and Evidence Contract

**Project:** Trajectory Channel Intelligence (TCI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**Scope:** Shared evidence, qualification and residual contracts for trajectory channels, computation plugins, channel graphs and growing method intelligence.

## 1. Purpose

TCI organizes historical CCC trajectories into computable experience regions. Membership in such a region is a computational result, not automatically a valid domain decision. This specification defines the interfaces through which evidence supports claims, claims are independently qualified, and discrepancies become localized candidates for learning.

The key design principle is that evidence origin, computational membership, domain qualification, confidence and execution authorization are independent dimensions. No component may silently substitute one for another.

Normative terms MUST, SHOULD and MAY indicate requirements of this proposed contract, not claims about an implemented system.

## 2. Architectural position

![Residual-driven channel evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

```text
Native CCC / observation / method execution
    -> Evidence registration and provenance
    -> Claim and qualification request
    -> Forward computation + reverse constraint checks
    -> Qualification result and residual records
    -> Localization and diagnosis
    -> Candidate CDE delta or active observation
    -> Independent requalification
    -> Authorized publication or rejection
```

The evidence registry is shared by alignment, extraction, construction, indexing, graph transitions and method learning. It does not replace the domain database. The qualification service does not acquire execution authority merely by returning a positive result.

## 3. Claim identity and scope

A claim is a versioned proposition about a specified object in a specified context. Examples include point membership, passage correspondence, validity of a transition, and applicability of a method.

A claim MUST identify its subject and subject version, predicate, arguments, perspective, context, applicable time interval, constraint set and evaluation policy. A claim about one section MUST NOT be promoted to continuous trajectory containment without additional evidence. A claim about historical behavior MUST NOT be promoted to a causal or future-outcome claim without an appropriate model and qualification procedure.

```yaml
claim_id: claim:membership:001
subject_ref: section:S1@3
predicate: geometric_membership
arguments: {position: [0.3, 0.4]}
perspective_ref: perspective:euclidean-2d@1
context_ref: context:fixture@1
constraint_set_ref: constraints:geometry@1
policy_ref: policy:closed-boundary@1
```

References are illustrative logical identifiers, not a finalized UTN syntax.

## 4. Evidence record

Evidence is an addressable record supporting, contradicting or contextualizing a claim. Its origin is immutable; its interpretation and qualification can evolve through new records.

| Origin | Meaning |
|---|---|
| observed | Directly recorded observation, with source and acquisition context |
| derived | Computed from identified inputs by a specified transformation |
| generated | Hypothetical, synthetic or model-proposed content not itself an observation |

A derived interpolation is not a direct observation. A generated interior passage is not historical experience. A validated generated artifact retains its generated origin. Observed evidence can be inaccurate, stale or irrelevant.

```yaml
evidence_id: evidence:E17
version: 1
origin: derived
source_refs: [sample:T1:4@1, sample:T1:5@1]
transformation_ref: method:linear-interpolation@1
payload: {position: [0.3, 0.4], unit: m}
perspective_ref: perspective:euclidean-2d@1
context_ref: context:fixture@1
acquisition_time: null
recorded_at: null
uncertainty: {kind: not_estimated}
access_policy_ref: policy:fixture@1
integrity_digest: null
```

Null timestamps and digests in this fixture indicate unavailable metadata, not verified integrity. Production policy SHOULD require appropriate timestamps and integrity controls. Source references MUST resolve or be explicitly marked unavailable. Cyclic derivation dependencies MUST be rejected. Corrections create new versions or superseding records rather than silently rewriting evidence.

## 5. Evidence relationships and independence

Evidence links are claim-specific and typed: supports, contradicts, contextualizes, derived_from, supersedes, or duplicates. A link MUST identify the claim and the interpretation method. A single observation can support one claim and contradict another.

Multiple records derived from the same source are not automatically independent evidence. Qualification SHOULD track source groups, shared transformations, common subjects and temporal dependence. Counting interpolated points as independent historical trajectories is prohibited. Missing evidence is not evidence of absence unless a qualified observation process establishes sufficient coverage.

Conflicting evidence MUST remain accessible. A policy may resolve a conflict using documented reliability or relevance criteria, but MUST preserve the dissenting records and the reason for resolution.

## 6. Qualification request and result

Qualification evaluates a claim against a versioned policy and evidence snapshot. The result is scoped to that claim and is not an unrestricted truth assertion.

Required result states:

| State | Meaning |
|---|---|
| qualified | Required checks passed under the specified policy |
| rejected | A required condition was demonstrably violated |
| indeterminate | Available computation or evidence cannot resolve the claim |
| not_evaluated | No qualification was performed |

Staleness is a separate lifecycle property: current, stale, or unknown. A stale qualified result MUST NOT be used as current qualification without a valid reuse certificate or requalification. Operational failures such as timeout, malformed input and unavailable source are reported separately from claim rejection.

```text
qualify(claim, evidence_snapshot, policy, budget)
    -> QualificationResult
```

A result MUST include claim reference, policy version, evidence snapshot, status, reason codes, check outcomes, residual references and evaluator identity. It SHOULD include cost, timing and applicability limits. A qualification policy MUST specify mandatory checks, admissible evidence, freshness, numerical tolerance, conflict handling and abstention behavior.

## 7. Separation of judgment layers

| Layer | Typical result | Does not establish |
|---|---|---|
| Input validity | valid / invalid / unknown | geometric membership |
| Geometric membership | yes / no / indeterminate | domain suitability |
| Evidence qualification | qualified / rejected / indeterminate / not_evaluated | future success |
| Domain qualification | qualified / rejected / indeterminate / not_evaluated | authorization |
| Execution authorization | authorized / denied / not_evaluated | actual outcome |
| Outcome observation | observed result or missing | causal attribution by itself |

A caller MUST preserve these layers. For example, a point inside a historical market channel does not imply a profitable trade. A geological observation near a historical discovery trajectory does not establish a mineral deposit. An LLM-generated method trace similar to qualified traces does not establish logical correctness.

## 8. Evaluation result contract

The following logical record extends the geometric result from SPEC-003 without changing its membership semantics.

```yaml
evaluation_id: evaluation:001
claim_ref: claim:membership:001
section_ref: section:S1@3
plugin_ref: plugin:passage-union@1
input_validity: valid
geometric_membership: 'yes'
boundary_status: on_boundary
computation_status: completed
computation_path: native_geometry
evidence_qualification: not_evaluated
domain_qualification: not_evaluated
execution_authorization: not_evaluated
confidence: null
residual_refs: [residual:R1@1]
evidence_refs: [evidence:E17@1]
```

YAML yes/no strings are quoted to avoid parser-dependent Boolean conversion. A null confidence means no calibrated estimate is available. An index certificate may establish membership without producing a numeric margin; the residual field may then be absent with a reason code. A caller requesting an exact margin must invoke the appropriate geometry evaluator.

## 9. Residual definition and typing

A residual is a versioned, localized discrepancy between an observed, computed or expected property and a specified reference. It may be numeric, categorical, structural or evidential. Residuals MUST identify their comparator and context; an unexplained scalar is insufficient.

For a numeric property, one possible definition is r = observed - reference. For geometric membership, a plugin-specific margin may instead be used. These conventions are not interchangeable.

| Family | Example | Candidate response |
|---|---|---|
| geometry | point outside modeled region | inspect local coverage |
| alignment | incompatible event correspondence | revise alignment or abstain |
| sampling | gap too large for interpolation | request additional observation |
| numerical | tolerance interval straddles boundary | higher precision evaluation |
| index | certificate disagrees with native geometry | invalidate index and diagnose |
| evidence | contradictory or stale sources | evidence review |
| perspective | projected membership conflicts with native constraints | switch or refine perspective |
| domain | required rule fails despite membership | revise applicability constraints |
| transition | guard or connector fails | reject edge use and inspect graph |
| outcome | observed outcome differs from forecast | investigate model and context |
| method | qualified method fails within claimed scope | review capability boundary |
| resource | latency or memory exceeds budget | candidate granularity or method change |

This taxonomy is extensible. A residual can have multiple contributing causes. Classification is a diagnostic hypothesis, not a causal conclusion.

## 10. Geometric residual conventions

For Algorithm 11, with center C and extended radius R+s:

    margin_11(x) = ||x-C|| - (R+s)

For Algorithm 12, with balls centered at p_j of radii r_j:

    margin_12(x) = min_j (||x-p_j|| - r_j)

For Algorithm 13A, with closed convex hull H and extension s >= 0:

    margin_13(x) = dist(x,H) - s

Under exact arithmetic and the closed-region policy, nonpositive margins indicate membership. The union margin is not generally the exact signed distance to the union boundary. For s=0, the convex-hull margin is zero everywhere inside H, so it does not distinguish interior from boundary. Boundary classification requires a separate procedure where supported.

Margins across algorithms or perspectives MUST NOT be interpreted as comparable confidence scores without an independently qualified mapping. Empty or invalid geometry MUST produce an explicit build or evaluation status rather than an arbitrary numeric margin.

## 11. Numerical uncertainty and boundary decisions

For a certified margin interval [l,u] containing the true margin, a closed-region policy may return yes when u <= 0 and no when l > 0. Otherwise it MUST refine computation or return indeterminate. This rule assumes the margin is valid for the target geometry and that the interval bound is sound.

A numerical tolerance used to implement a predicate is distinct from an intentional geometric expansion parameter. A system MUST NOT silently enlarge the accepted region through a numerical tolerance. Coordinate uncertainty, alignment uncertainty and floating-point error SHOULD be recorded separately. When a query position represents an uncertain set rather than a point, robust membership requires a set-based predicate or a separately declared probabilistic model.

## 12. Residual record and localization

```yaml
residual_id: residual:R1
version: 1
family: geometry
kind: ball_union_margin
subject_ref: section:S1@3
claim_ref: claim:membership:001
perspective_ref: perspective:euclidean-2d@1
context_ref: context:fixture@1
comparator_ref: plugin:passage-union@1
value: 0.0
unit: m
sign_convention: nonpositive_inside
uncertainty: {kind: exact_fixture}
localization:
  channel_ref: channel:C1@3
  section_coordinate: 0.5
  block_ref: null
  passage_refs: [passage:P1@1]
evidence_refs: [evidence:E17@1]
diagnosis_status: unreviewed
candidate_delta_refs: []
```

A residual MUST be traceable to the smallest known affected object, while retaining parent context. Localization can include CCC node, passage, section, block, channel, graph edge, method, or calling path. Unknown localization MUST be explicit. Differential Trees can organize residuals across granularity levels, but parent aggregates MUST retain links to constituent residuals and their aggregation policy.

## 13. Confidence and scoring

Confidence is optional and MUST be typed. A calibrated probability of a specified event is different from a heuristic ranking score, evidence completeness, geometric margin or evaluator agreement.

A probability record MUST identify the target event, calibration dataset or procedure, applicability population, model version and known limitations. Scores without calibration MUST be labeled heuristic. No universal conversion from distance to probability is assumed.

For example, exp(-distance) is not automatically a probability of correctness. A weighted sum of heterogeneous residuals requires explicit normalization, weights, units and a qualified objective. Hard constraints MUST NOT be compensated by high soft scores unless the domain policy explicitly defines them as soft.

## 14. Two-Ways CCC qualification

Forward computation asks which claims or candidate outcomes follow from the supplied evidence and methods. Reverse computation asks which prerequisites, constraints or missing evidence are required to support a desired claim.

```text
forward(claim_context, evidence, method) -> candidate_claims
reverse(target_claim, constraints, method) -> candidate_requirements
qualify(candidate_claim, evidence, policy) -> result
```

Reverse requirements are proposals, not proof that the desired outcome is attainable. Boolean combinations of CCC predicates MAY be used, with explicit three-valued semantics: AND is false if any operand is false, true if all are true, and otherwise unknown; OR is true if any operand is true, false if all are false, and otherwise unknown. NOT preserves unknown. These logical values do not replace operational status or authorization.

## 15. Residual-driven evolution and CDE

![Growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

A residual may trigger observation, diagnosis, a local refinement, a candidate branch, a perspective switch, a method change, or no change. It MUST NOT directly mutate a published object.

```text
register residual against immutable base version
localize affected dependencies
propose zero or more candidate deltas
apply each delta to an isolated candidate state
qualify against hard constraints and independent fixtures
compare relevant accuracy, cost and complexity metrics
publish only through authorized version-checked commit
otherwise reject, defer or request evidence
```

Candidate qualification SHOULD use held-out sources or time windows where feasible. A candidate must not be accepted solely because it removes the residual used to construct it. Publication MUST check the current base version and invalidate affected dependent certificates. Rollback restores a versioned computational state; it does not undo external actions or erase evidence.

## 16. Active observation and method learning

Unresolved residuals can be treated as information requests. An observation proposal SHOULD specify the missing claim, expected discriminating evidence, cost, uncertainty, admissible methods and authorization requirements. An observation may be declined or deferred.

Method learning uses qualification histories to refine capability boundaries, select alternatives and propose new methods. Successful imitation is evidence of a particular execution, not proof of general transfer. LLM proposals MUST remain generated evidence until separately qualified; their textual plausibility is not an independent verifier.

## 17. Deterministic worked fixture

Let S be the union of closed disks centered at (-2,0) and (2,0), both with radius 0.5 m. Define a synthetic domain rule requiring y >= 0.2 m. Assume exact coordinates and an independently specified rule; no real-world inference is intended.

| Query | Union margin (m) | Membership | Domain rule |
|---|---:|---|---|
| (-2,0) | -0.5 | yes | rejected |
| (2,0.5) | 0 | yes | qualified |
| (0,0) | 1.5 | no | rejected |
| (0,1) | sqrt(5)-0.5 | no | qualified |

The last row qualifies the independent y-rule only, not the combined domain decision. If the combined policy requires both membership and the y-rule, only (2,0.5) qualifies. Authorization remains not_evaluated for every row.

For a separate uncertainty fixture, let a certified margin interval be [-0.01,0.02] m. The geometric result is indeterminate until refined. For an index fixture, a certified INSIDE block returning yes while exact geometry returns no indicates a suspected index or numerical defect; invalidate the certificate and investigate rather than expand the region.

## 18. Proposed service interfaces

```text
register_evidence(record) -> EvidenceRef | Error
link_evidence(claim_ref, evidence_ref, relation, interpretation) -> LinkRef
snapshot_evidence(scope, policy) -> SnapshotRef
qualify(claim, snapshot_ref, policy_ref, budget) -> QualificationResult
register_residual(record) -> ResidualRef | Error
localize_residual(residual_ref, dependency_snapshot) -> LocalizationResult
propose_observation(residual_ref, budget) -> CandidateObservation[]
propose_delta(residual_ref, base_version) -> CandidateDelta[]
requalify(candidate_ref, independent_snapshot, policy_ref) -> QualificationResult
```

Services SHOULD be deterministic for identical immutable inputs and deterministic evaluators. Stochastic methods MUST record seeds or other reproducibility metadata where available. Requests MUST validate types, versions, units and perspective compatibility. Access controls apply to evidence retrieval and publication separately. Logging MUST avoid exposing restricted evidence to unauthorized callers.

## 19. Minimum conformance fixtures

The following are proposed acceptance tests, not executed results.

| ID | Fixture | Expected behavior |
|---|---|---|
| Q01 | observed record with invalid payload | reject registration or quarantine explicitly |
| Q02 | derived record missing parent | unresolved provenance; no silent qualification |
| Q03 | cyclic derivation | reject dependency |
| Q04 | generated passage qualified | retain generated origin |
| Q05 | duplicate source records | do not count as independent evidence |
| Q06 | contradictory evidence | retain conflict and apply declared policy |
| Q07 | missing required evidence | indeterminate |
| Q08 | demonstrated mandatory violation | rejected |
| Q09 | no evaluation requested | not_evaluated |
| Q10 | evaluator timeout | operational failure; not automatic rejection |
| Q11 | stale policy version | require reuse proof or requalification |
| Q12 | incompatible perspective | reject input or explicit qualified transform |
| Q13 | incompatible units | reject input or explicit conversion |
| Q14 | closed boundary exact zero margin | yes |
| Q15 | interval [-0.01,0.02] | indeterminate or refine |
| Q16 | interval [-0.02,0] | yes under certified closed policy |
| Q17 | interval [0.01,0.02] | no |
| Q18 | index hit with no numeric margin | membership allowed; margin unavailable |
| Q19 | index/native contradiction | invalidate affected certificate and register residual |
| Q20 | geometric yes, domain violation | domain rejected; preserve geometric yes |
| Q21 | domain qualified, no authorization | do not execute |
| Q22 | uncalibrated score | label heuristic; no probability claim |
| Q23 | mixed residual units | no implicit scalar aggregation |
| Q24 | reverse proposal lacks prerequisites | do not qualify target |
| Q25 | candidate delta removes training residual only | insufficient independent qualification |
| Q26 | stale base version at publication | reject commit or rebase and requalify |
| Q27 | rollback | preserve evidence and external outcome history |
| Q28 | unauthorized evidence request | deny access without leaking restricted payload |

## 20. MVP acceptance and measurement

Phase I requires a local evidence registry, immutable references, explicit qualification states, typed geometric residuals, deterministic fixtures, and a native geometry fallback. A simple JSON or SQL implementation is sufficient. No LLM, learned confidence model or autonomous evolution is required.

Phase II introduces graph transition qualification, dependency invalidation, CDE candidate evaluation and controlled observation requests. Phase III investigates calibrated confidence, multi-perspective evidence aggregation, active imitation and learned method selection.

Measure false acceptance and false rejection against independent labels, abstention rate, coverage, provenance completeness, stale-certificate detection, qualification cost, and residual localization accuracy. Report denominators and uncertainty. For abstaining systems, report error conditional on decided cases together with coverage; do not hide failures by increasing abstention. Compare against static policies and direct native computation. No empirical advantage is claimed by this specification.

## 21. Research navigation and open relays

- [SPEC-001 — Data Model](SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md): identity, evidence and object versions.
- [SPEC-002 — Alignment and Extraction](SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md): correspondence and passage provenance.
- [SPEC-003 — Computation Plugins](SPEC-003-Cross-section-Computation-Plugin-Interface.md): membership and plugin margins.
- [SPEC-004 — Block Index](SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md): conservative certificates.
- [SPEC-006 — Channel Graph](SPEC-006-Channel-Graph-and-Switching-Interface.md): transition guards.
- [SPEC-007 — Evolution](SPEC-007-Incremental-Channel-Evolution-and-Rollback.md): versioned candidate deltas.
- [SPEC-008 — Method Learning](SPEC-008-Method-Selection-and-Learning-Interface.md): capability and method qualification.
- [TCI-008 — Residual-Driven Evolution](../papers/TCI-008-Residual-Driven-Channel-Evolution.md).
- [TCI-010 — Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md).

Open relays include evidence dependence modeling, formal certificate verification, calibration under distribution shift, active observation value, multi-perspective conflict resolution, and learning qualification methods without weakening independent oversight. Provenance systems, uncertainty quantification, runtime verification and software testing are established research areas; this specification proposes their integration into TCI, not their invention. A systematic related-work review and cross-specification schema audit remain pending.

## 22. Conclusion

Evidence makes a judgment traceable. Qualification makes its scope and conditions explicit. Residuals make discrepancies addressable and available for learning. CDE makes proposed structural changes reversible and subject to independent evaluation.

Together these contracts connect the lightweight cross-section computing primitives to channel graph intelligence and growing method intelligence without confusing geometric similarity, logical validity, domain success or execution authority. The v0.1.0 contract is a proposed foundation for implementation and independent engineering qualification.
