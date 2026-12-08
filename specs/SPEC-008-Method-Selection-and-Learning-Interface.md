# SPEC-008 — Method Selection and Learning Interface

**Project:** Trajectory Channel Intelligence (TCI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and validation pending.

## 1. Purpose and scope

This specification defines a bounded, extensible interface for selecting, executing, qualifying, transferring and evolving methods used by TCI. It connects the data model of SPEC-001, alignment and extraction of SPEC-002, cross-section plugins of SPEC-003, block indexing of SPEC-004, qualification and evidence of SPEC-005, graph computation of SPEC-006, and constrained evolution of SPEC-007.

The objective is not merely to choose a fast algorithm. It is to organize reusable knowledge of when a method works, why it fails, how it can be adapted, and how its capability boundaries can be independently tested. The initial implementation SHALL support manually registered methods and deterministic selection policies. Autonomous generation is an optional research extension.

The keywords SHALL, SHOULD and MAY describe proposed conformance requirements, recommendations and optional capabilities respectively. They do not assert that a conforming implementation exists.

![Channel-based growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

## 2. Three learning levels

| Level | Learning object | Typical candidate change |
|---|---|---|
| Experience learning | Domain CCC, passages, channels and graph edges | Add a qualified passage or fork a channel |
| Method learning | Methods, configurations, applicability conditions and method channels | Select a different construction plugin or revise a capability boundary |
| Meta-method learning | Methods for discovering, comparing and qualifying methods | Change the counterexample acquisition or selection strategy |

A change at one level SHALL NOT implicitly authorize a change at another. A successful domain outcome does not establish general method validity; a successful method update does not establish the validity of its learning policy. Each level requires its own evidence and qualification scope.

## 3. Method as a versioned structural object

A method is an addressable computational capability with an explicit contract, rather than only a callable function. Its logical representation is

$$M=(I,V,F,T,C,P,E,K,L),$$

where $I$ is identity, $V$ version, $F$ family, $T$ input/output contract, $C$ configuration space, $P$ applicability predicates, $E$ evidence references, $K$ resource and side-effect contract, and $L$ lineage. Implementation identity and method identity are distinct: different implementations may realize the same method contract, but equivalence must be qualified.

The registry SHALL resolve immutable version references. An unversioned alias MAY assist discovery but SHALL be resolved before evaluation. A changed implementation, metric, configuration or capability predicate SHALL invalidate dependent qualifications unless a documented reuse rule establishes validity.

## 4. Method families and registry

| Family | Initial examples | Relevant contract |
|---|---|---|
| Alignment | Time, progress, reference curve | SPEC-002 |
| Extraction | Interpolation, section intersection | SPEC-002 |
| Construction/evaluation | Algorithms 11, 12, 13A, 13B | SPEC-003 |
| Index organization | Tree descent, level-key lookup, direct directory | SPEC-004 |
| Qualification | Evidence checks, domain predicates | SPEC-005 |
| Graph search | Bounded forward/reverse search | SPEC-006 |
| Evolution | Refine, split, fork, merge, no change | SPEC-007 |
| Method orchestration | Filter, rank, probe, compare | This specification |

The registry SHALL distinguish registration, availability, qualification and authorization. Registration is not qualification. A plugin MAY implement multiple families only if each interface and its semantic obligations are declared separately. Registry entries SHOULD use UTN-compatible identifiers where an applicable naming convention is available; this document does not define a new UTN standard.

```yaml
method_ref: method:tci:cross-section:passage-union@0.1.0
family: cross_section
implementation_ref: impl:local:passage-union@0.1.0
contract_ref: spec:003@0.1.0
configuration_schema_ref: schema:passage-union-config@0.1.0
capability_boundary_ref: boundary:union-2d@1
qualification_refs: []
side_effect_class: pure_computation
availability: registered
lineage_refs: []
```

Identifiers and YAML fields are illustrative logical records, not a normative serialization schema. Empty qualification references indicate no recorded qualification, not a failed test.

## 5. Capability boundaries

A capability boundary describes a scoped claim about applicability. It SHOULD distinguish hard preconditions, empirical support, known counterexamples, unknown regions and resource limits. It is not necessarily a Euclidean region. It may be a Boolean predicate, a typed constraint set, a channel in a metric perspective, or a combination of these.

For method $m$, configuration $c$ and context $z$, define applicability $A(m,c,z)$ in {yes, no, indeterminate}. A yes result means the declared applicability checks pass; it does not guarantee a correct output. A no result excludes the candidate under that contract. Indeterminate requires additional evidence or a policy-permitted isolated probe.

```yaml
boundary_ref: boundary:union-2d@1
method_ref: method:tci:cross-section:passage-union@0.1.0
hard_preconditions:
  - finite_positions
  - euclidean_metric
  - nonnegative_radii
  - common_section_coordinate
empirical_claims:
  - claim: preserves_separated_local_regions_under_declared_radii
    qualification_status: not_evaluated
known_counterexample_refs: []
unknown_conditions:
  - sparse_sampling_of_connected_regions
  - unqualified_radius_transfer
resource_limits:
  max_passages: null
```

Null limits mean unspecified, not unlimited permission. Capability claims SHALL identify their context, evidence and version. Evidence of failure SHOULD narrow or differentiate a claim rather than globally blacklist a method without justification.

## 6. Method localization and Two-Ways CCC

Forward CCC starts from available inputs, context and capabilities and retrieves candidate methods and configurations. Reverse CCC starts from a target output or qualification claim and identifies required methods, inputs, evidence and prerequisites. Reverse localization is requirement inference, not necessarily inversion of an algorithm.

Localization MAY use registry filters, native CCC predicates, metric retrieval, differential trees, method channels or graph search. Metric similarity is a retrieval hint, not proof of applicability. A second phase SHALL check native contracts and constraints before a candidate can be selected for qualified use.

For Boolean combinations of capability predicates, the MVP SHOULD use explicit three-valued logic: conjunction is no if any operand is no, yes if all are yes, and indeterminate otherwise; disjunction is yes if any operand is yes, no if all are no, and indeterminate otherwise. Negation preserves indeterminate. More elaborate evidence aggregation requires a declared policy.

## 7. Selection request and candidate record

```yaml
request_id: request:example-001
snapshot_ref: snapshot:demo@1
family: cross_section
input_refs: [passage-set:demo@1]
context_ref: context:demo@1
goal_ref: goal:membership@1
hard_constraint_refs: [constraint:finite-input@1]
objective_policy_ref: policy:accuracy-first@1
budget:
  max_candidates: 3
  max_probes: 3
  max_wall_time_ms: 1000
mode: isolated_evaluation
```

A candidate SHALL bind a method version, configuration, applicable input contract, context, qualification status, estimated cost and evidence references. Estimates SHALL be distinguished from measurements. The budget is a limit, not an entitlement to consume resources; a timeout SHALL produce an explicit incomplete result.

## 8. Selection policy

Selection first filters hard constraints and then compares eligible candidates. For a candidate $m$, an illustrative objective vector is

$$J(m)=(FAR,FRR,L_{outcome},T_{query},T_{build},M_{memory},T_{update},C_{complexity}).$$

FAR and FRR require independently labeled evaluation data and nonzero denominators. Missing values SHALL remain missing. Costs with different units SHALL NOT be added without an explicit normalization and weighting policy. A lexicographic or Pareto policy MAY avoid arbitrary scalarization. Hard safety, authorization and domain constraints SHALL NOT be traded against lower computational cost.

Selection returns selected, rejected or deferred, with reasons and alternatives. A selected candidate is not necessarily globally optimal. Search completeness, budget exhaustion and uncertainty SHALL be reported. Ties SHOULD be resolved deterministically under the same snapshot and policy.

```text
select(request):
    candidates = localize(request)
    eligible = []
    for candidate in bounded(candidates, request.budget):
        applicability = check_contract(candidate, request)
        if applicability == NO: record_rejection(candidate); continue
        if applicability == INDETERMINATE:
            record_missing_requirements(candidate); continue
        if not qualification_covers(candidate, request):
            record_probe_candidate(candidate); continue
        eligible.append(candidate)
    if not eligible: return DEFERRED with requirements
    return rank(eligible, request.objective_policy) with explanation
```

The isolated evaluation mode MAY select unqualified candidates for testing, but SHALL label them as experimental and prohibit their promotion to qualified use without independent validation.

## 9. Execution and switching

A method execution SHALL bind the selected version, configuration, input snapshot and resource budget. Pure computational plugins SHOULD be deterministic where practical. Stochastic methods SHALL record seeds and relevant environment information where reproducibility requires them.

Method switching differs from channel switching and perspective switching. A method switch changes the computational capability used; a channel switch changes the process family; a perspective switch changes the representation. A compound switch SHALL explicitly identify all three changes and their dependencies.

A switch SHALL validate input/output compatibility, required state migration, units, evidence, and qualification. Cached indexes and residual conventions SHALL NOT be silently reused across incompatible methods. A failed switch SHALL leave the published snapshot unchanged. An execution result is not an execution authorization for a subsequent external action.

## 10. Method trajectories and channels

A method trajectory is an ordered sequence of method-related CCC occurrences, such as problem formulation, localization, selection, execution, qualification, repair and outcome. Each occurrence references the method and context versions, input/output evidence, and observed or proposed status.

A method channel organizes multiple such trajectories under a declared perspective and alignment. It may express a family of successful solution paths, alternative branches, or a capability boundary. It SHALL preserve counterexamples and native evidence rather than representing only successful paths. Generated paths SHALL retain their origin labels even after qualification.

A method channel graph uses typed edges as in SPEC-006. Similarity and overlap support discovery; only independently qualified transition edges support a feasible method composition. The same recursive organization MAY be applied to meta-methods under explicit depth and resource bounds.

## 11. Method residual contract

| Residual family | Example | Candidate response |
|---|---|---|
| Applicability | Preconditions pass but method fails | Differentiate capability boundary |
| Accuracy | False acceptance or rejection | Change configuration or plugin |
| Alignment | Correspondence breaks under sampling variation | Switch alignment method |
| Numerical | Unstable boundary result | Refine precision or defer |
| Resource | Query latency exceeds budget | Change index or granularity |
| Composition | Output incompatible with next method | Repair interface or switch path |
| Transfer | Source method fails in target domain | Adapt or reject transfer |
| Learning | Candidate update improves training but harms holdout | Reject delta, revise learning policy |

Residual records SHALL reference the relevant SPEC-005 claim and evidence, method/configuration versions, context, expected and observed results, units where applicable, and uncertainty. A residual is a trigger for localization and competing diagnoses, not an automatic update instruction. A geometric residual is not a calibrated confidence score.

## 12. Active imitation and controlled transfer

Active imitation obtains candidate methods or method trajectories from an authorized teacher, expert, existing software, or LLM. The teacher output SHALL be treated as a proposal, not independent proof of correctness. Transfer SHALL identify source and target contracts, semantic mappings, changed assumptions, resource differences, and target-specific tests.

The minimum loop is: observe source method; extract reusable structure; map to target context; propose configuration or method delta; execute in isolation; qualify on target evidence; retain, reject or defer. Source success SHALL NOT substitute for target qualification. Intellectual property, data access and execution permissions remain independent requirements.

For LLM-assisted proposals, record model identity when available, prompt/context references, output provenance and validation results. External method registry updates do not imply changes to LLM parameters. Active logical channel distillation is a separate experimental relay described in EXT-006.

## 13. Candidate learning operators

The MVP SHOULD support the following explicit operators: revise configuration; revise applicability predicate; add counterexample; add evidence; replace method; fork method context; compose qualified methods; refine or coarsen perspective; revise selection policy; retire method; no change. New executable code generation is optional and requires isolation, security review and independent testing.

Each operator SHALL specify its base snapshot, read/write sets, preconditions, expected effect, dependencies and validation plan. Method learning uses the same constrained delta lifecycle as SPEC-007. A candidate may remain deferred if evidence is insufficient. No change is a legitimate outcome.

## 14. Independent qualification and publication

A candidate method delta SHALL be evaluated against a fixed baseline under comparable inputs, budgets and policies. Evaluation SHOULD include trigger cases, independent holdout cases, known counterexamples, boundary cases, and regression tests for previously qualified behavior. Where trajectories share subjects or time windows, split evaluation by source or time to reduce leakage.

The policy SHALL specify hard acceptance conditions and tolerable regressions before evaluation. Improvements on the triggering residual alone are insufficient. Qualification records SHALL include the scope of the result and the evidence used. Reusing the same data to tune and validate a candidate SHALL NOT be presented as independent evidence.

Publication SHALL use the atomic snapshot mechanism of SPEC-007. Stale candidates require rebase and requalification. Rollback creates a new version restoring a qualified prior structure under current constraints; it preserves failure evidence and does not undo external effects.

## 15. Proposed service interface

```text
register_method(descriptor) -> RegistrationResult
localize_methods(request, snapshot) -> CandidateSet
check_applicability(candidate, context) -> ApplicabilityResult
select_method(request, snapshot) -> SelectionResult
execute_method(selection, inputs, budget) -> ExecutionResult
qualify_method(claim, evidence, policy) -> QualificationResult
record_method_trajectory(trace) -> TrajectoryRef
localize_method_residual(residual, snapshot) -> DiagnosisSet
propose_method_delta(diagnosis, policy, budget) -> DeltaSet
apply_isolated(delta, snapshot) -> CandidateSnapshot
qualify_delta(candidate, baseline, policy) -> QualificationResult
publish_delta(candidate, qualification, expected_base) -> PublicationResult
restore_method(target_snapshot, current_context, policy) -> PublicationResult
```

All result types SHALL expose status, version references, evidence references, diagnostics and budget consumption where applicable. Service errors SHALL be distinguishable from negative qualification. Operations that mutate persistent state SHALL require explicit authorization. Implementations MAY combine services internally while preserving the observable contracts.

## 16. Bounded learning loop

```text
learn(snapshot, residual, policy, budget):
    diagnoses = localize_method_residual(residual, snapshot)
    for delta in bounded(propose_method_delta(diagnoses, policy, budget)):
        candidate = apply_isolated(delta, snapshot)
        result = qualify_delta(candidate, snapshot, policy)
        record_trace(delta, result)
        if result.passes_all_required_checks:
            return publish_delta(candidate, result, snapshot.version)
    return NO_CHANGE or DEFERRED with reasons
```

The loop SHALL terminate on budget exhaustion, lack of eligible candidates, policy stop condition or successful publication. Meta-method recursion SHALL have a maximum depth and a non-self-modifying qualification policy for the MVP. Learning policies MAY evolve in later phases, but their changes require a separately authorized validation process.

## 17. Deterministic worked fixture

Use the SPEC-003 construction fixture with observed passage centers (-2,0) and (2,0), local radii 0.5 and envelope extension 0.5. The independent synthetic target is defined as two closed disks of radius 0.5. This target is a test assumption, not a conclusion from the observed centers.

| Query | Target | Algorithm 11 | Algorithm 12 | Algorithm 13A |
|---|---|---|---|---|
| (-2,0) | Yes | Yes | Yes | Yes |
| (2,0.5) | Yes | Yes | Yes | Yes |
| (0,0) | No | Yes | No | Yes |
| (0,1) | No | Yes | No | No |
| (3,0) | No | No | No | No |
| (2.5,0) | Yes | Yes | Yes | Yes |

The centroid envelope has center (0,0) and radius 2.5. The convex alternative is the segment joining the centers extended by a radius of 0.5. Expected false acceptance counts are 2, 0 and 1 respectively, out of three negative queries. Expected false rejection counts are zero out of three positive queries for all methods.

Under an accuracy-first policy on this fixture, Algorithm 12 ranks first. This is not evidence of universal superiority. The fixture deliberately favors the local union target. A second independently specified connected convex target would favor Algorithm 13A over the union on interior gap points. Algorithm 11 may remain useful for conservative coarse candidate retrieval followed by exact qualification. No runtime comparison is implied.

A proposed learning delta may record a scoped rule: when independent evidence supports separated local regions and local radii are qualified, consider passage union before global convex construction. The rule remains a candidate until validated on separate geometries and contexts. The six fixture queries are not an independent holdout if used to derive the rule.

## 18. Method selection trace and audit record

```yaml
trace_id: trace:fixture-001
snapshot_ref: snapshot:demo@1
request_ref: request:example-001
candidate_method_refs:
  - method:tci:cross-section:centroid-radius@0.1.0
  - method:tci:cross-section:passage-union@0.1.0
  - method:tci:cross-section:convex-hull@0.1.0
selection_status: experimental
selected_method_ref: method:tci:cross-section:passage-union@0.1.0
reason: lowest_expected_false_acceptance_on_fixture
qualification_status: not_evaluated
execution_authorization: not_evaluated
measurement_origin: analytically_derived_fixture_expectation
residual_refs: []
candidate_delta_refs: []
```

Trace records SHALL preserve unsuccessful candidates and reasons for exclusion. Sensitive inputs SHOULD be referenced rather than duplicated. Access controls and retention policies apply to traces and evidence. Audit completeness does not imply unrestricted access.

## 19. Minimum conformance fixtures

The following are proposed tests, not executed results.

| ID | Test | Expected behavior |
|---|---|---|
| ML-01 | Register without evidence | Registered, not qualified |
| ML-02 | Resolve mutable alias | Pin immutable version |
| ML-03 | Unknown method version | Explicit error |
| ML-04 | Wrong input dimension | Reject applicability |
| ML-05 | Missing required context | Indeterminate |
| ML-06 | Similar but incompatible method | Exclude after native checks |
| ML-07 | Unknown hard constraint | Defer qualified selection |
| ML-08 | All candidates rejected | Return reasons, no selection |
| ML-09 | Equal objective values | Deterministic tie handling |
| ML-10 | Missing measured latency | Do not invent value |
| ML-11 | Hard constraint versus low cost | Hard constraint prevails |
| ML-12 | Zero negative labels | FAR undefined |
| ML-13 | Fixture in Section 17 | Expected counts 2/0/1 |
| ML-14 | Experimental unqualified method | Isolated execution only |
| ML-15 | Incompatible residual convention | Reject direct comparison |
| ML-16 | Switch with stale index | Invalidate or rebuild index |
| ML-17 | Failed method switch | Published snapshot unchanged |
| ML-18 | Teacher proposal without evidence | Candidate only |
| ML-19 | Source success, target failure | Reject target transfer |
| ML-20 | Generated path later qualified | Preserve generated origin |
| ML-21 | Trigger case improves, holdout regresses | Apply declared rejection policy |
| ML-22 | Training and validation overlap | Flag non-independent evidence |
| ML-23 | Stale delta base | Rebase and requalify |
| ML-24 | Publication interrupted | No partial visible snapshot |
| ML-25 | Restore obsolete method | Requalify current context |
| ML-26 | Budget exhausted | Terminate with incomplete status |
| ML-27 | Meta-method recursion limit | Stop at declared depth |
| ML-28 | No beneficial delta | Preserve current method |
| ML-29 | External action without authorization | Do not execute |
| ML-30 | Method trace includes failed attempt | Preserve evidence and lineage |

## 20. MVP implementation and validation roadmap

**Phase I — Manual method registry.** Implement the three baseline construction methods, explicit configurations, deterministic selection, trace records and isolated comparison. Run the fixtures and compare against direct geometry. No LLM, graph database or autonomous code generation is required.

**Phase II — Residual-driven learning.** Introduce scoped capability predicates, independent holdout tests, candidate configuration and method deltas, atomic publication and rollback. Compare fixed selection, simple rule-based selection and residual-driven selection using the same budgets.

**Phase III — Method channels and transfer.** Organize traces into method channels and graphs; test active imitation and cross-domain transfer between MI-SESI and AI Geometrics using domain-specific qualification. Investigate LLM proposals and meta-method learning only after the earlier contracts are stable.

Report accuracy, abstention rate, selection overhead, execution cost, update cost, transfer success, regression frequency, and qualification coverage. Include unsuccessful experiments and resource budgets. Compare total lifecycle cost, not only query speed. For cross-domain experiments, report shared core code separately from domain adapter and validation effort.

## 21. Research hypotheses and boundaries

- H-ML1: Scoped capability boundaries improve method selection over a fixed plugin on heterogeneous independently labeled tasks.
- H-ML2: Residual localization reduces unnecessary method changes compared with unconditional replacement.
- H-ML3: Method channel organization provides additional transfer value beyond a registry of isolated successful traces under matched budgets.
- H-ML4: Independent counterexample qualification reduces regressions during method evolution.
- H-ML5: Bounded meta-method selection improves lifecycle cost or reliability relative to a fixed learning policy.

These are falsifiable research hypotheses, not established performance claims. Algorithm selection, automated machine learning, case-based reasoning, planning, program synthesis, meta-learning and continual learning are established research areas. TCI proposes a particular integration of CCC-based method representation, channels, Two-Ways CCC, evidence qualification and CDE; a systematic related-work and novelty assessment remains open.

## 22. Research navigation and conclusion

- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [SPEC-003 — Cross-section Computation Plugin Interface](SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-006 — Channel Graph and Switching Interface](SPEC-006-Channel-Graph-and-Switching-Interface.md)
- [SPEC-007 — Incremental Channel Evolution and Rollback](SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [EXT-003 — Cross-section and Channel Method Learning](../extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md)
- [EXT-006 — Active Trajectory Channel Distillation and Validation](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md)
- [EX-009 — Cross-Domain Method Selection Lab](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

TCI treats methods as structural objects whose applicability, composition, failure and evolution can be explicitly organized. The immediate engineering objective is a small, auditable method selection loop; the longer-term research objective is growing intelligence that learns how to construct, select, transfer and evolve methods. The proposed interfaces require implementation, cross-specification schema reconciliation and independent experimental qualification before claims of conformance or generality can be made.
