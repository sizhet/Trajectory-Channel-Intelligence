# TCI-008 — Residual-Driven Channel Evolution

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*  
Version: v0.1.0 | Specification-first research paper | Status: proposed, not experimentally validated

## Abstract

A trajectory channel is a computable organization of process experience, not necessarily a permanent description of a process. New observations, failed predictions, counterexamples, changing constraints and disagreements between perspectives can expose residuals in its representation or use. This paper proposes a residual-driven evolution architecture in which such residuals initiate localization, diagnosis, candidate structural deltas, qualification and reversible publication. Expansion is only one possible response; refinement, contraction, branching, merging, perspective replacement and method replacement are equally important alternatives. The architecture draws on Constrained Delta Evolution (CDE), differential organization and Two-Ways CCC, while separating observed evidence from generated hypotheses and geometric membership from domain qualification. A lightweight MVP is specified around passage-union channels, local updates, competing candidate versions and replay-based validation. The proposed benefits remain testable hypotheses rather than established performance results.

**Keywords:** trajectory channel, CCC, residual, CDE, branching intelligence, differential tree, method learning, reversible evolution.

## 1. Motivation: from static regions to growing experience

TCI-004 establishes an open family of cross-section construction and evaluation algorithms. TCI-005 adds adaptive indexing, TCI-006 introduces multiple granularities and perspectives, and TCI-007 extends membership evaluation into prospective selection and switching. None of these operations alone establishes how a channel should change when its assumptions fail.

A channel may reject a valid novel trajectory, accept an invalid trajectory, obscure a minority process regime or become obsolete after an environmental change. These cases cannot be solved uniformly by increasing its radius. A growing channel must retain the capacity to distinguish new experience from errors, new regimes from ordinary variation, and representational failures from genuine process changes.

The research question is whether residuals can become addressable intelligence objects that guide qualified structural evolution rather than indiscriminate accumulation.

![Residual-driven channel evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

*Figure 8. Proposed evolution loop: native evidence and outcomes produce localized residuals; competing deltas are qualified before publication, with lineage, rollback and method-learning feedback. The figure describes an architecture, not experimental results.*

## 2. Versioned channel state

Let a channel version be represented by

$$C_v=(E_v,A_v,P_v,S_v,I_v,K_v,M_v,L_v),$$

where $E_v$ is the evidence reference set, $A_v$ the alignment contract, $P_v$ the perspective and metric contract, $S_v$ the section family, $I_v$ its indexes, $K_v$ the domain constraints, $M_v$ the method configuration and $L_v$ the lineage record. The tuple is a proposed TCI representation, not a redefinition of CCC.

For a shared process coordinate $u$, the section $S_v(u)$ may be a ball, union of local influence regions, convex envelope or another plugin-defined region. Membership is evaluated only under the associated coordinate, metric and boundary convention.

A channel version must distinguish:

- native observations and their provenance;
- derived passages produced by alignment or interpolation;
- generated candidates and counterfactuals;
- independently qualified evidence and its applicable scope;
- model parameters, index certificates and decision policies.

Generated evidence does not become historical observation merely by being admitted to a model. A qualification record does not imply universal validity outside its stated context.

## 3. Residuals as structured intelligence objects

For an evaluated position $x$ at section $u$, a centroid-radius plugin can expose

$$r_g=\|x-c(u)\|-R(u)-s(u).$$

A passage-union plugin can expose

$$r_g=\min_j(\|x-p_j(u)\|-r_j).$$

For closed balls, nonpositive values indicate membership. The second expression is a membership margin, not necessarily the exact signed distance to the union boundary. Margins from different metrics or plugins are not automatically comparable.

Geometry is only one residual source. The following taxonomy is proposed:

| Residual family | Example | Candidate response |
|---|---|---|
| Geometric | Qualified observation outside region | Local expansion or branch |
| False acceptance | Independently invalid case inside region | Constraint revision or contraction |
| Alignment | Wrong stage or multiple ambiguous crossings | Re-align or defer |
| Index | Unresolved or stale block certificate | Refine or recertify |
| Numerical | Unstable boundary decision | Increase precision or change solver |
| Perspective | Projected match but native mismatch | Restore joint evidence or change perspective |
| Outcome | Predicted process result differs from observation | Revise transition or method model |
| Context | Previously valid rule fails in a new regime | Scope restriction or branch |
| Method | Repeated failures of construction or selection policy | Replace or learn method |

A residual record includes channel/version, section, native CCC references, expected and observed results, units, uncertainty, context, method version and qualification status. Missing evidence is not equivalent to a negative observation. Residual magnitude alone does not establish its cause.

## 4. Localize before changing

Residual localization should precede model modification. A differential organization can identify the smallest supported region of disagreement across process coordinate, spatial block, evidence group, context, perspective and method. These dimensions need not form a single nested tree; cross-references can connect independent trees.

A large geometric residual may be caused by a wrong alignment. A small geometric residual may conceal a decisive domain violation. Therefore, localization proceeds from cheap candidate tests toward native evidence and domain checks. The output is a set of competing diagnoses with evidence, not an automatically selected cause.

Repeated residuals from one trajectory or correlated source should not be counted as independent support. Evidence grouping, time windows and source reliability must be explicit.

## 5. Evolution operators

| Operator | Structural meaning | Qualification obligation |
|---|---|---|
| Refine | Increase computational resolution | Preserve membership semantics |
| Coarsen | Reduce resolution or index cost | Preserve required error bounds |
| Expand | Admit additional qualified region | Check new false acceptance |
| Contract | Remove unsupported or invalid region | Check loss of valid coverage |
| Repair | Correct alignment, evidence or model | Replay affected decisions |
| Split | Partition one channel into distinct regimes | Validate routing and coverage |
| Fork | Retain alternative hypotheses or contexts | Preserve parent and independent lineage |
| Merge | Combine compatible channels | Check joint constraints and hidden gaps |
| Replace perspective | Change representation or metric | Re-align and quantify information loss |
| Replace method | Change construction or evaluation algorithm | Rebuild and compare under common tests |
| Retire | Withdraw obsolete version from active use | Preserve historical auditability |

A split changes the active organization; a fork can coexist with its parent while evidence is incomplete. Neither operation implies that the child is superior. A merge is not justified by geometric overlap alone. A convex envelope of two channels can admit unsupported intermediate regions.

Computational refinement and semantic evolution are different: the former changes how a fixed predicate is evaluated, while the latter changes the predicate or its scope.

## 6. CDE: candidate deltas and reversible publication

A candidate delta $D$ transforms a base version into a proposed version $C'=D(C_v)$. Its record contains the base version, operation, affected sections and dependencies, evidence references, preconditions, proposed modifications, validation plan and restoration information.

The CDE-inspired workflow is:

1. Observe and preserve the residual.
2. Localize affected structural objects and dependencies.
3. Propose multiple deltas, including no change and defer.
4. Apply each delta to an isolated candidate state.
5. Qualify candidates against constraints, replay data and held-out evidence.
6. Publish an accepted version atomically with compatible indexes.
7. Monitor subsequent outcomes and retain rollback capability.

Rollback may restore an immutable parent snapshot rather than compute an algebraic inverse. It cannot undo external actions already executed. Such actions require separate domain-specific compensation or recovery policies.

A stale candidate must be rebased and requalified if its base version has changed. A query must never combine section geometry from one version with an index certificate from another.

## 7. Qualification and competing hypotheses

Hard constraints are checked before soft objectives. For a candidate $C'$, a possible evaluation vector is

$$J(C')=(FAR,FRR,L_{outcome},Cost,Complexity,Drift),$$

where FAR and FRR are false acceptance and rejection rates against independently labeled cases, and the remaining terms measure outcome loss, computational cost, structural complexity and change relative to the parent. Denominators, uncertainty and missing labels must be reported. An undefined rate is not zero.

A weighted scalar objective may be used only when the policy explicitly defines normalization, weights and trade-offs. Otherwise retain a Pareto set of candidates. A candidate is eligible only if required hard constraints pass and the validation evidence meets the declared policy. If evidence is insufficient, defer publication or retain an isolated hypothesis.

Qualification should use separate proposal and evaluation data, grouped by trajectory or source and, for changing processes, by time. Repeated candidate selection on the same holdout can overfit it; reserve a final independent test.

## 8. Residual-driven branching intelligence

Branching becomes useful when a single channel cannot adequately represent distinct qualified regimes. Candidate triggers include persistent context-dependent residuals, disconnected evidence groups, incompatible constraints, repeated transition failures and systematic perspective disagreements.

A branch is a new scoped intelligence object, not simply a larger region. Its record should specify the parent, distinguishing context, evidence, routing predicate, shared and independent sections, and maturity status. Routing can return multiple candidates or unknown when context is ambiguous.

A branch may share immutable parent sections until a local change is required. This copy-on-write approach is an implementation option, not a requirement. The branch must not inherit qualification claims for modified regions without checking their applicability.

Branch proliferation is itself a residual. Minimum support, independent validation, complexity budgets and retirement policies can limit fragmentation. Rare but consequential cases should not be discarded solely because their frequency is low.

## 9. Worked synthetic example

Consider one two-dimensional section with historical passages $(0,0)$ and $(1,0)$, each with influence radius $0.6$. The initial model is their closed-ball union. A new independently qualified passage at $(3,0)$ has margin $2-0.6=1.4$ and lies outside the channel.

Suppose the new observation belongs to context B while the old passages belong to context A. An independently labeled invalid probe at $(2,0)$ is available for this illustrative test.

| Candidate | Construction | New passage | Invalid probe |
|---|---|---|---|
| No change | Original union | Reject | Reject |
| Global envelope | Centroid of all three points, radius to farthest | Accept | Accept |
| Local union | Add radius-0.6 ball at $(3,0)$ | Accept | Reject |
| Context fork | Preserve A; create B with new ball | Accept in B | Reject in A and B |

The global centroid is $(4/3,0)$ and radius $5/3$, so the invalid probe is inside. In the local union, the probe is distance 1 from the nearest centers and remains outside. The fork additionally preserves context-specific interpretation. If context A and B are not reliably distinguishable, the fork's routing benefit remains unqualified.

This example demonstrates why a residual does not uniquely determine an evolution operator. It is an arithmetic illustration, not evidence that branching outperforms local union in real systems. One observation is insufficient to establish a mature branch.

## 10. Incremental section and index maintenance

For passage-union channels, an added or removed influence region affects only sections and blocks whose certificates or candidate lists depend on it, provided alignment and metric remain unchanged. A dependency index can identify these blocks. Recompute conservative interior/exterior certificates and retain unresolved blocks for local evaluation as described in TCI-005.

Removal is not the inverse of adding a Boolean coverage flag: a block may still be covered by other passages. Maintain source references or recompute from remaining regions. A change to centroid, metric, alignment or global convex hull may have nonlocal effects and require a full rebuild. Local update efficiency is conditional, not guaranteed.

For continuous channel qualification, changing a section may also affect interpolation or swept regions between neighboring sections. Section-level acceptance does not certify the entire trajectory.

## 11. Two-Ways CCC and prospective evolution

Forward organization starts from observed residuals and proposes plausible modifications. Reverse organization starts from desired qualification outcomes or constraints and asks what structural conditions, evidence or methods would be needed to achieve them. Matching these two organizations can narrow the candidate set.

Reverse proposals are not proof of causal reachability. For a process channel, candidate changes must preserve feasible state transitions, resources, domain guards and evidence. A newly admitted region cannot by itself authorize a transition.

Active observation can reduce uncertainty by requesting a discriminating measurement, simulation or controlled test. The choice of observation is a method-learning opportunity. Such probes must respect domain safety and authorization constraints.

## 12. Channel graph consequences

A channel graph contains scoped channel versions and directed transition records. Evolution may invalidate incident edges, alter routing conditions or introduce candidate connectors. An edge referencing an obsolete version must be requalified or disabled before active use.

A graph update should publish channel and edge changes as a consistent snapshot. Preserve old graph versions for replay. A geometrically merged channel need not imply merged transition capabilities. Likewise, a fork does not automatically inherit all parent edges.

TCI-009 develops this graph-level organization further.

## 13. From experience growth to method growth

Two learning levels should remain distinct:

- Experience learning modifies evidence, sections, indexes and channel organization under an existing method.
- Method learning modifies the rules that diagnose residuals, propose deltas, select algorithms, choose granularity and qualify changes.

An evolution episode can become a reusable method-learning asset: initial context, residual, candidate diagnoses, rejected and accepted deltas, qualification results, costs and later outcomes. Negative examples are especially useful for identifying method boundaries.

A method proposal from an LLM or another channel may be admitted as a candidate, not as a validated rule. Imitation, transfer and counterexample-driven refinement can be organized using the MET, DGML-IFL, IBMT and GRMI research directions. Transfer requires independent qualification in the receiving context.

The MVP uses explicit human-configured policies. Autonomous growth of those policies is a later research objective.

## 14. Proposed implementation contract

```text
observe(channel_version, evaluation, outcome) -> ResidualRecord
localize(residual, evidence, dependencies) -> DiagnosisCandidates
propose(base_version, diagnoses, policy) -> DeltaCandidates
apply_isolated(base_version, delta) -> CandidateVersion
qualify(candidate, validation_suite, policy) -> QualificationReport
publish(candidate, report, expected_base_version) -> VersionRef
restore(version_ref, authorization) -> ActiveVersionRef
```

Illustrative record (not a finalized schema):

```yaml
residual_id: RES-008-001
base_version: channel-A@1
section: u-04
family: geometric
margin: 1.4
metric: euclidean-demo
native_evidence_refs: [obs-B-01]
context: B
qualification: independently_labeled_demo
candidate_delta:
  operation: fork
  status: proposed
  affected_sections: [u-04]
  preserve_parent: true
  validation_suite: synthetic-regime-suite
  rollback_strategy: restore_parent_snapshot
```

All operations must preserve provenance, distinguish unknown from reject, and enforce version consistency. Publication authorization and qualification are separate concerns. See SPEC-007 for the planned detailed interface.

## 15. MVP and validation roadmap

Phase I implements one fixed alignment and metric, passage-union construction, conservative block indexing, residual logging, isolated candidate deltas and snapshot rollback. Phase II adds context branching, contraction, merge proposals and graph dependency checks. Phase III investigates learned diagnosis and evolution policies across domains.

Compare at least four baselines: static channel, unconditional expansion, periodic full rebuild, and residual-driven candidate evolution. Add an oracle regime partition only as a diagnostic upper reference when synthetic ground truth is available.

Use synthetic stationary, drifting, multimodal and noisy regimes with known labels. Separate train/proposal, validation and final test trajectories. Measure false acceptance/rejection, update and query latency, memory, number of branches, coverage of rare valid regimes, rollback correctness and graph consistency. Report results by regime and over time, not just aggregate averages.

Required invariant tests include rejected delta leaves active state unchanged; restored snapshot reproduces prior decisions; stale certificates cannot be used; generated candidates never become observations; missing labels cannot count as successful qualification; and branch routing can abstain.

## 16. Testable hypotheses

| ID | Hypothesis | Falsification condition |
|---|---|---|
| H-08A | Qualified local updates reduce update cost relative to full rebuild | No improvement under matched correctness and workload |
| H-08B | Residual-driven branching preserves valid regime coverage with fewer false acceptances than unconditional expansion | No advantage on held-out regime tests at matched coverage |
| H-08C | Diagnosis across perspectives reduces inappropriate geometric updates | No reduction in wrong-operator selections on labeled residuals |
| H-08D | Versioned deltas improve reproducibility of evolution episodes | Replay or rollback fails declared invariants |
| H-08E | Recorded evolution episodes improve subsequent method selection | No independent gain over a fixed policy under matched resources |

These are paper-local hypotheses supporting the repository-level research program. They are not empirical findings.

## 17. Contribution boundaries and open relay

Adaptive spatial indexes, online learning, change-point detection, mixture models, clustering, concept drift, persistent data structures and versioned transactions provide established foundations. TCI does not claim invention of these techniques. Its proposed contribution is their organization around CCC-based channel objects, residual diagnosis, reversible candidate deltas, domain qualification and reusable method-learning episodes.

Open research includes causal discrimination of residual sources, reliable branch routing under sparse evidence, cross-perspective delta translation, continuous-time guarantees, safe active observation, and learning when not to evolve. Systematic literature comparison and implementation benchmarks remain necessary.

## 18. Research navigation

- [TCI-004: Open Cross-section Computation Algorithms](TCI-004-Open-Cross-section-Computation-Algorithms.md)
- [TCI-005: Variable-size Block Index and Hybrid Qualification](TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md)
- [TCI-006: Multi-Granularity and Multi-Perspective Channels](TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md)
- [TCI-007: Channel Localization, Selection and Switching](TCI-007-Channel-Localization-Selection-and-Switching.md)
- [TCI-009: Trajectory Channel Graph Intelligence](TCI-009-Trajectory-Channel-Graph-Intelligence.md)
- [TCI-010: Channel-Based Growing Method Intelligence](TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [SPEC-007: Incremental Channel Evolution and Rollback](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [EX-008: Residual-Driven Channel Branching Lab](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md)
- [EXT-002: Residual-Driven Channel Branching Intelligence](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Related SI research repositories: [CDE](https://github.com/sizhet/Constrained-Delta-Evolution), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence). Repository links and future local targets should be checked during release preparation.

## 19. Conclusion

A residual is not an instruction to expand a channel. It is evidence that the relationship among experience, representation, computation and outcome deserves investigation. By organizing residuals into localized, qualified and reversible structural changes, TCI proposes a bridge from static cross-section computation to growing process intelligence. The deeper research opportunity is to learn the methods that decide when to refine, repair, branch, merge, replace or preserve a channel. The first engineering objective is a small, reproducible evolution loop; broader autonomous method intelligence remains an open relay.
