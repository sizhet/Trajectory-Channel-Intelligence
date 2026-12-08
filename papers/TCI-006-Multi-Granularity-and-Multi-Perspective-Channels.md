# TCI-006 — Multi-Granularity and Multi-Perspective Channels

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Version:** v0.1.0  
**Status:** Specification-first research proposal; implementation and empirical validation pending  
**Series:** Trajectory Channel Intelligence — Core Paper 006

## Abstract

A trajectory channel is not necessarily a unique geometric region associated with a collection of historical trajectories. The same CCC-based process evidence can support multiple channels under different coordinate systems, metrics, alignment rules, contextual partitions, construction methods and computational resolutions. This paper proposes an evidence-preserving organization of multi-granularity and multi-perspective channels. It distinguishes refinement of an existing geometric evaluator from changes to the underlying experience model, and distinguishes alternative representations from alternative domain hypotheses. A shared identity and lineage layer connects these representations without requiring their numerical coordinates or membership predicates to be equivalent. Conservative coarse-to-fine localization, native evidence retrieval, qualified multi-perspective aggregation and residual-driven perspective evolution are developed as reusable architectural patterns. The proposed framework provides a bridge between cross-section computation, channel selection, discrete–continuous hybrid computation and growing method intelligence. Its advantages over simpler single-perspective baselines remain subject to independent validation.

**Keywords:** CCC, trajectory channel, perspective, granularity, differential tree, multi-view localization, qualification, residual, method learning, discrete–continuous computation

![Multi-granularity and multi-perspective channels](../figures/Fig-006-Multi-Granularity-and-Multi-Perspective-Channels.png)

*Figure 006. Shared native CCC evidence supports multiple perspective-specific channel constructions and multiple computational resolutions. Coarse localization, local refinement, evidence retrieval and qualified aggregation form a feedback loop. Conceptual architecture, not empirical evidence.*

## 1. Motivation and research question

TCI-002 establishes the CCC-based representation of trajectories and channels. TCI-003 introduces alignment and extraction, TCI-004 defines the open cross-section construction family, and TCI-005 introduces adaptive spatial indexing. These components allow a system to construct and evaluate a channel under a declared set of assumptions.

A practical process decision system rarely has only one meaningful set of assumptions. A manufacturing process may be represented by time, production progress, temperature, energy consumption or event sequence. A market trajectory may be organized by elapsed time, normalized price change or event context. A logical trajectory may be organized by proof obligations, intermediate states or method roles. The same process can look similar under one perspective and different under another.

The central research question is how to organize these views without losing their common evidence, confusing their semantics or paying the cost of evaluating every view at its finest resolution.

TCI proposes that a channel family should be an addressable structural object, with its perspectives, resolutions, evidence relationships and evaluation methods explicitly represented. This is a proposal for intelligence organization, not a claim that all domains possess a common natural metric.

## 2. Shared native evidence and perspective-specific channels

Let $E_v$ denote a versioned collection of native CCC records and trajectory relations. A perspective $\pi$ defines a partial projection $\phi_\pi$ from native records into a declared representation space $X_\pi$. A separate alignment method $A_\pi$ assigns process coordinates or extracts passages at requested coordinates. Neither projection nor alignment is assumed to be total, invertible or lossless.

For a section coordinate $u$, define

$$P_{\pi,u}=A_\pi(E_v,u),$$

where the extraction result includes projected positions, native references, derivation metadata and unresolved cases. A construction plugin $F_\pi$ builds

$$S_{\pi,u}=F_\pi(P_{\pi,u};\theta_\pi).$$

Here $\theta_\pi$ contains the versioned construction parameters and assumptions. A channel instance is a family of such sections together with transition constraints, evidence links and applicable domain conditions.

The same $E_v$ can support many channel instances. Conversely, two channels may share only part of their evidence. A common family identifier expresses a declared organizational relationship; it does not prove that all member channels represent the same admissible process set.

### 2.1 Perspective contract

| Component | Responsibility |
|---|---|
| Projection | Select and transform native CCC attributes |
| Space and metric | Declare coordinate semantics, units, normalization and distance |
| Alignment | Define the meaning of common process coordinates |
| Evidence scope | Specify included subjects, contexts, time windows and exclusions |
| Construction | Select plugin and influence/generalization parameters |
| Qualification | Declare the intended judgment and domain constraints |
| Lineage | Preserve native references, derivations and versions |
| Capability boundary | Identify missing coordinates, unsupported cases and known distortions |

A perspective may be discrete, continuous or hybrid. Euclidean cross-section plugins require an appropriate Euclidean projection; logical or categorical views may instead use rule predicates or other specialized evaluators under the same organizational contract.

## 3. Granularity is not a single scalar

Granularity describes which distinctions are represented and which computations are performed. Different granularity dimensions should be independently addressable.

| Dimension | Coarse example | Fine example |
|---|---|---|
| Process coordinate | Broad process phase | Local event or sampled interval |
| CCC expression | Aggregate state | Individual attributes and evidence |
| Spatial index | Large certified block | Small block or exact local evaluator |
| Channel organization | Combined experience family | Context-specific or multi-center branch |
| Method expression | Named procedure | Explicit steps and transition conditions |
| Numerical evaluation | Conservative enclosure | Higher-precision computation |

Refinement along one dimension does not imply refinement along another. A finely indexed region can still be a poor model. A highly detailed CCC can still be projected into a coarse representation. A dense set of sections can still be incorrectly aligned.

### 3.1 Computational versus semantic refinement

Computational refinement preserves the target predicate. For example, splitting an unresolved block into smaller blocks and invoking the same exact evaluator changes cost and certification coverage, not the intended region.

Semantic refinement changes the modeled predicate: splitting a mixed-context channel, changing an influence radius, or introducing a new constraint can change which positions are accepted. Such a change requires a new model version or a distinct channel instance and independent qualification.

This distinction prevents a system from treating a changed decision as merely a more precise calculation of the old decision.

## 4. Conservative multi-resolution evaluation

For a fixed section region $S$, suppose a method provides certified inner and outer approximations $L_g$ and $U_g$ at resolution $g$:

$$L_g\subseteq S\subseteq U_g.$$

Then a candidate in $L_g$ is geometrically inside; a candidate outside $U_g$ is geometrically outside; other candidates remain unresolved. If successive refinements preserve these bounds, the unresolved region can shrink without changing the target predicate.

Nestedness is desirable but must be established by the algorithm. Independently constructed coarse and fine models are not automatically nested. A coarse centroid-radius model and a fine passage-union model may have different semantics; the former can serve as a rejection filter for the latter only if containment is established for the actual parameters.

For a union of balls with centers $p_j$ and radii $r_j$, a certified global enclosure is a ball centered at any declared $C$ with radius

$$R_{out}=\max_j(\|p_j-C\|+r_j).$$

The triangle inequality establishes containment. A radius based only on the farthest center, without accounting for local influence radii, need not enclose the union.

The Variable-size Block Index of TCI-005 supplies a complementary local certification mechanism. Certified interior and exterior blocks can return geometric decisions; unresolved blocks invoke refinement or the native evaluator. Resource exhaustion must return an unresolved status rather than an invented Yes or No.

## 5. Differential organization of channel families

A differential tree can organize distinctions that matter to a declared task. Its nodes may reference coarse channel summaries, context partitions, spatial blocks or method alternatives. These roles should not be conflated: a spatial subdivision is not necessarily a semantic branch, and a semantic branch need not correspond to a spatial subdivision.

A proposed tree node records its role, parent, scope, evidence references, refinement predicate, model version and cost estimates. Children may be mutually exclusive partitions, overlapping alternatives or computational refinements; the relationship type must be explicit.

A tree is not mandatory for every perspective. A graph or shared index may be preferable when multiple views reuse the same evidence or when contexts overlap. The differential tree is an organizational method, not an assertion that all distinctions are naturally hierarchical.

## 6. Multi-perspective localization and qualification

A two-phase localization procedure separates inexpensive candidate retrieval from higher-cost qualification.

1. Select a perspective suitable for candidate retrieval and declare its capability boundary.
2. Retrieve candidate channel and section identifiers using a coarse index or structural predicate.
3. Refine unresolved computational blocks when useful.
4. Retrieve native CCC evidence and evaluate required domain constraints.
5. Invoke complementary perspectives when the task requires them or when residuals justify the cost.
6. Return a structured decision, evidence references, disagreement information and unresolved conditions.

Candidate retrieval is not final qualification. If a coarse retrieval method lacks a recall guarantee, its omissions must be measured; a fallback search may be necessary. An approximate nearest-neighbor result, for example, cannot certify that no other eligible channel exists.

The forward direction uses the candidate state to retrieve compatible channels. The reverse direction starts from a desired channel or outcome and retrieves candidate conditions and methods. This is a proposed TCI application of Two-Ways CCC; reverse retrieval does not establish causal sufficiency or actual transition feasibility.

## 7. Multi-perspective aggregation

A perspective-specific result should preserve at least the geometry status, domain qualification status, evidence state, residual definition, version and applicability status. A missing or inapplicable view is not a negative vote.

| Aggregation policy | Intended semantics | Boundary |
|---|---|---|
| AND | All required constraints must hold | Unresolved required view prevents acceptance |
| OR | At least one independently sufficient alternative holds | A positive geometric view alone may not be sufficient |
| Sequential gate | Cheap necessary condition precedes expensive evaluation | Rejection requires a valid necessary-condition certificate |
| Weighted scoring | Rank candidates under calibrated task-specific utility | Score is not proof of admissibility |
| Evidence escalation | Disagreement triggers native evidence retrieval | May remain unresolved |

For required predicates, a three-valued logic is appropriate: AND is false if any required predicate is false, true if all are true, and unresolved otherwise. OR is true if any independently sufficient predicate is true, false if all are false, and unresolved otherwise. Applicability must be determined before aggregation.

A voting policy may be useful for soft evidence but correlated perspectives must not be counted as independent confirmations. Multiple views derived from the same historical record may share the same error. Confidence requires separate calibration; distances from different spaces are not directly comparable.

## 8. Worked synthetic example: two process perspectives

Consider three historical process passages at a common, independently aligned stage. Each native record contains two normalized measurements, $a$ and $b$.

| Passage | a | b | Context |
|---|---:|---:|---|
| P1 | 0 | 0 | K |
| P2 | 2 | 2 | K |
| P3 | 4 | 4 | K |

Use a passage-union plugin with radius 0.6 in each declared space. Perspective A retains only $a$; perspective B retains only $b$; perspective AB retains the joint pair under Euclidean distance. The marginal sections are both $[-0.6,0.6]\cup[1.4,2.6]\cup[3.4,4.6]$.

| Candidate | A | B | AB | Interpretation |
|---|---|---|---|---|
| (2.3, 2.2) | Yes | Yes | Yes | Joint distance to P2 is approximately 0.361 |
| (0.2, 4.1) | Yes | Yes | No | Marginal matches refer to different passages |
| (2.5, 2.5) | Yes | Yes | No | Joint distance to P2 is approximately 0.707 |
| (3, 3) | No | No | No | Outside all three modeled regions |

The second candidate illustrates a structural failure of independent marginal acceptance: projection discards the relationship between attributes. The third illustrates a difference in region geometry even when the same source passage supports both marginal matches.

If the joint region is the target model, its projections are necessary conditions for joint membership in this example. Marginal filters can therefore reject some candidates safely, but cannot establish joint acceptance. In general this relationship must be proved or validated for the chosen models rather than assumed.

All judgments above concern synthetic geometric regions, not process safety or domain validity. No empirical performance claim is made.

## 9. Perspective disagreement as an intelligence residual

Disagreement is useful information when its source can be identified. It is not automatically evidence that one perspective is wrong.

| Residual category | Example | Candidate response |
|---|---|---|
| Index residual | Excessive unresolved blocks | Refine or replace index |
| Numerical residual | Near-boundary rounding sensitivity | Increase precision or use certified bounds |
| Alignment residual | Same index denotes different process phases | Re-align or change stage definition |
| Projection residual | Marginal acceptance hides joint incompatibility | Retrieve native attributes or add joint view |
| Model residual | Qualified new experience lies outside channel | Reassess radius, context or branch |
| Domain residual | Geometric membership conflicts with a rule | Apply domain constraints and investigate |
| Resource residual | Fine evaluation exceeds budget | Change evaluation schedule or return unresolved |

Residuals should retain units, source, sign convention, evaluator version and task meaning. A vector of residuals is often more informative than a scalar average. Cross-perspective comparison requires a justified common utility or calibration.

## 10. Perspective lifecycle and incremental evolution

A proposed lifecycle distinguishes candidate, qualified, active, suspended and retired perspectives. These labels describe task-specific governance, not universal maturity. A candidate perspective can be tested in shadow mode without influencing production decisions. Qualification records the evaluation scope and evidence; activation records the policy that authorizes use.

New observations may trigger a local index update, a model change, a new perspective, or no change at all. The decision should depend on residual diagnosis rather than automatic expansion. Candidate deltas are evaluated against retained positive and negative examples, resource budgets and domain invariants before promotion.

CDE-style reversible changes can retain parent versions and rollback references. A change in normalization, metric or alignment can invalidate derived regions and indexes even when native evidence is unchanged. A dependency registry should identify affected objects and prevent stale certificates from being used with a new geometry version.

Retiring a perspective should not erase the historical decisions made under it. Reproducibility requires the old model, policy and evidence snapshot or a sufficient immutable reference to them.

## 11. Discrete–continuous perspective transformation

TCI treats discrete and continuous representations as potentially complementary views of shared structural objects. Discrete passages can generate continuous influence regions; continuous regions can be indexed by discrete blocks; unresolved blocks can return to continuous computation; the resulting evidence and residuals can be organized as discrete CCC records.

The transformations are not generally inverses. Interpolation introduces assumptions; discretization introduces resolution limits; projection may discard constraints. A transformation contract should declare preserved invariants, lost distinctions, approximation bounds where available, and a route back to native evidence.

The selection of a transformation and its resolution can itself become a method-learning object. This proposition is developed further in TCI-011 and EXT-007. It is not a general mathematical equivalence theorem between discrete and continuous mathematics.

## 12. Proposed data and interface contract

The following illustrative YAML describes a family and two of its member views. Field names are proposed TCI-level contracts, not an exhaustive CCC ontology or an implemented schema.

```yaml
channel_family_id: CF-006
native_evidence_version: E-17
perspectives:
  - id: PI-A
    version: 1
    projection: [a]
    metric: euclidean
    normalization_ref: N-01
    alignment_ref: ALIGN-STAGE-01
    construction: passage_union
    radius: 0.6
    role: necessary_filter
    containment_certificate_ref: CERT-A-AB-01
  - id: PI-AB
    version: 1
    projection: [a, b]
    metric: euclidean
    normalization_ref: N-01
    alignment_ref: ALIGN-STAGE-01
    construction: passage_union
    radius: 0.6
    role: target_geometry
    index_ref: VBI-AB-01
qualification_policy_ref: QP-01
```

The certificate reference is illustrative and must be backed by an actual proof or validated contract before use. A result should reference the evaluated perspective and version, section coordinate, model and index versions, geometry status, domain status, evidence and residuals. Unknown or unsupported cases should be explicit.

A family-level orchestration interface can be layered over the TCI-004 plugin contract without changing its build/evaluate/update operations:

```text
localize(family, candidate, retrieval_policy) -> CandidateSet
qualify(candidate_set, candidate, qualification_policy) -> FamilyEvaluation
propose_refinement(family, evaluation, budget) -> CandidateDelta
```

These operations are proposed orchestration interfaces; SPEC-003 and SPEC-005 retain responsibility for the underlying evaluator and qualification contracts.

## 13. Method selection and learning

Perspective selection can initially be a fixed, inspectable policy. Later, a method learner may propose which view to invoke, at what granularity, in what order, and under which conditions to stop or escalate.

A method candidate should record its applicability, expected cost, evidence, known failure cases and version. A possible objective is to minimize expected evaluation cost subject to explicit error and coverage constraints. Hard domain constraints must remain gates rather than being traded away for speed by a weighted score.

Counterexamples provide a learning signal: a missed candidate, an incorrect coarse rejection, a marginal-only acceptance or a costly unresolved query can reveal a deficiency in the current method. The system should distinguish learning a better index from learning a better channel model or a better perspective selection policy.

This extends the DGML-IFL, MET, IBMT and GRMI research directions at the architectural level. No automatic method-learning capability is assumed in the initial implementation.

## 14. Cross-domain applications and boundaries

| Domain | Possible perspectives | Qualification boundary |
|---|---|---|
| MI-SESI | Time, normalized price, event context | Historical similarity does not establish predictive or causal validity |
| AI Geometrics | Spatial position, geological attributes, event history | Geological evidence and sampling bias remain material |
| Manufacturing | Process phase, temperature, quality state | Engineering tolerances and safety constraints require independent checks |
| Logical reasoning | Proof stage, symbolic state, semantic embedding | Metric proximity does not establish logical validity |
| Software engineering | Calling path, dependency graph, execution trace | Tests and specifications determine functional correctness |

Cross-domain reuse should concern interfaces, evidence organization and computational primitives. Domain-specific semantics and validation remain with qualified domain methods. The same numerical threshold or projection need not transfer across domains.

## 15. MVP implementation and validation roadmap

The minimal experiment should use two-dimensional synthetic passages with a known target region, one-dimensional marginal filters, a joint evaluator and a fixed-grain or adaptive block index. It should include non-convex regions, disconnected clusters, correlated attributes, missing coordinates and boundary cases.

Compare direct evaluation, indexed single-perspective evaluation, certified coarse-to-fine evaluation and a multi-perspective policy. Hold the target predicate fixed when testing computational acceleration; change it only in a separately labeled model-quality experiment.

Measure false acceptance, false rejection, unresolved rate, retrieval recall, evaluation latency distributions, construction cost, memory, native evidence retrieval cost and update cost. Report accuracy against an independent oracle and include boundary tolerances. For model-quality experiments, use held-out domain labels rather than the model's own membership predicate as ground truth.

Use identical query sets and hardware for performance comparisons. Separate cold construction from warm query costs. Record dataset seeds, versions and parameters. For learned selection policies, separate training and test contexts and avoid leakage through shared trajectories.

### Testable hypotheses

| ID | Hypothesis | Falsification criterion |
|---|---|---|
| H6-01 | Certified coarse filters reduce repeated evaluation cost for some workloads | No net cost benefit after construction and fallback costs |
| H6-02 | Joint or complementary views reduce selected projection-induced errors | No improvement over a matched single-view baseline on held-out cases |
| H6-03 | Adaptive granularity improves the cost-resolution tradeoff | Uniform resolution matches or exceeds the adaptive method under matched budgets |
| H6-04 | Residual diagnosis improves refinement decisions | Undifferentiated refinement performs equally well or better on prespecified metrics |
| H6-05 | Learned perspective scheduling improves resource use | Fixed policies match or outperform it under the same correctness and coverage constraints |

These hypotheses are conditional and unvalidated. Negative results should be retained as research residuals rather than excluded from the record.

## 16. Related methods and contribution boundary

Multi-resolution spatial indexing, hierarchical representations, multi-view learning, sensor fusion, abstract interpretation, adaptive numerical computation and coarse-to-fine search all provide relevant established ideas. TCI does not claim these mathematical or computational mechanisms as new inventions.

The proposed contribution is their evidence-preserving organization around CCC-based trajectory channels, explicit perspective contracts, separation of computational and semantic refinement, and integration with residual-driven method learning. A systematic literature review and novelty assessment remain future work; this paper does not establish priority or superiority over existing systems.

## 17. Open research relays

Important open questions include how to discover useful perspectives without overfitting, how to qualify transformations between heterogeneous spaces, how to manage correlated evidence, how to detect projection folding, how to allocate granularity under changing budgets, and how to learn reusable perspective selection methods across domains.

Logical trajectory channels introduce additional questions: whether logical stages can be aligned reliably, whether hidden-state metrics preserve method distinctions, and whether active distillation can improve channel generalization. These remain hypotheses, developed in EXT-005 and EXT-006, not assumptions of the geometric MVP.

## 18. Research navigation

- [TCI-002 — CCC-Based Trajectory and Channel Representation](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)
- [TCI-003 — Trajectory Alignment and Cross-section Extraction](TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md)
- [TCI-004 — Open Cross-section Computation Algorithms](TCI-004-Open-Cross-section-Computation-Algorithms.md)
- [TCI-005 — Variable-size Block Index and Hybrid Qualification](TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md)
- [TCI-007 — Channel Localization, Selection and Switching](TCI-007-Channel-Localization-Selection-and-Switching.md)
- [TCI-010 — Channel-Based Growing Method Intelligence](TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [TCI-011 — Discrete–Continuous Hybrid Structural Computation](TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [EXT-007 — Discrete–Continuous Perspective Unification](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Forward references identify planned repository assets.

## 19. Conclusion

A trajectory channel should not be confined to one fixed representation or one computational resolution. Shared native evidence can support multiple qualified views, while conservative refinement can allocate computation to the distinctions that matter. The central requirement is to preserve the meaning, provenance and capability boundary of each view.

The proposed TCI architecture separates representation, alignment, construction, indexing, qualification and perspective orchestration. It treats disagreement and unresolved computation as potential sources of method learning rather than forcing premature consensus. Its long-term research direction is not merely to construct more channels, but to learn when and how to construct, select, transform and refine them.

The initial engineering objective remains modest: demonstrate evidence-preserving multi-perspective evaluation and conservative coarse-to-fine computation on reproducible examples before extending the framework to growing method intelligence and AI-native process decision systems.
