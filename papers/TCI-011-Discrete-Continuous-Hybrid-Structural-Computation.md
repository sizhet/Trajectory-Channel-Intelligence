# TCI-011 — Discrete–Continuous Hybrid Structural Computation

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

Version: v0.1.0 | Status: Specification-first research proposal

## Abstract

Trajectory Channel Intelligence provides a concrete setting in which discrete structural organization and continuous metric computation cooperate over shared experience objects. Historical CCC trajectories are discrete records; alignment and interpolation introduce continuous models; cross-section construction produces metric regions; variable-size block indexing converts those regions into addressable discrete structures; and unresolved boundary queries return to continuous local computation. Residuals from these operations can initiate discrete structural revisions and method changes. This paper specifies the contracts, invariants, error boundaries and validation procedures of this hybrid computation cycle. It further proposes that the selection, composition and transformation of computational perspectives can become objects of growing method intelligence. The proposal does not assert mathematical equivalence between discrete and continuous representations, nor claim that existing hybrid computation techniques are novel.

## 1. Motivation and research question

Discrete structures are particularly useful for identity, addressing, symbolic constraints, provenance, graph traversal and reversible revision. Continuous models are useful for interpolation, distance, optimization and local geometric evaluation. Neither set of capabilities subsumes the other in general.

The research question is whether a shared CCC-based structural substrate can make the choice between these capabilities explicit, measurable and learnable. TCI treats a computational perspective as a versioned interpretation of an object for a particular purpose, rather than as a replacement for the object itself.

The engineering focus of this paper complements the broader research hypothesis in [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 2. Shared structural identity

Let a trajectory be an ordered sequence of CCC records

$$T=(c_0,c_1,\ldots,c_n),\qquad c_i=(p_i,a_i).$$

Here $p_i$ denotes a position in a declared metric perspective, while $a_i$ denotes the remaining structural content, including references to context, constraints and evidence. This notation is a TCI interface abstraction, not a redefinition of CCC.

A perspective $P$ specifies a mapping $\phi_P$, coordinate system, metric, units, domain of validity, resolution, evidence references and version. Multiple perspectives may refer to the same native CCC identity. A projected point alone is not a sufficient substitute for the native record.

A transformation must preserve source references even when its numerical representation is lossy. Inverse retrieval of evidence is distinct from mathematical inversion of the mapping.

## 3. The hybrid computation cycle

![Discrete–continuous perspective unification](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

*Figure 14. Shared CCC evidence supports discrete and continuous computational perspectives. Transformations, local qualification and residual-driven revision form a bounded hybrid computation cycle.*

The canonical TCI cycle is:

1. Retrieve discrete native CCC trajectories.
2. Align trajectories under a declared channel coordinate.
3. Extract observed or derived passages using appropriate continuous or symbolic methods.
4. Construct a continuous cross-section region.
5. Compile the region into a discrete variable-size block index.
6. Address the query block and use its certified classification where possible.
7. Invoke continuous in-situ evaluation when the block is unresolved.
8. Apply native CCC constraints and evidence qualification.
9. Record residuals and propose reversible structural or method changes.

The cycle is not a mandatory execution sequence for every query. A purely symbolic task may omit geometric computation; a small geometric problem may not justify indexing.

## 4. Discrete-to-continuous transformation

For aligned samples $(u_i,p_i)$, a piecewise-linear model on a valid interval is

$$\hat p(u)=(1-\alpha)p_i+\alpha p_{i+1},\quad \alpha=\frac{u-u_i}{u_{i+1}-u_i}.$$

The construction requires strictly increasing local coordinates and compatible endpoint semantics. Discontinuities, missing intervals and categorical changes must be represented explicitly rather than interpolated automatically.

Interpolation is a model assumption. If a physical trajectory is twice differentiable on an interval and its second derivative has norm bounded by $M$, the linear interpolation error is bounded by $Mh^2/8$, where $h$ is the interval length. Without such a bound, sample density alone does not certify accuracy.

For passage positions $p_j$ and nonnegative radii $r_j$, a continuous section may be defined by

$$S=\bigcup_j B(p_j,r_j).$$

This is a Boolean union of continuous sets. It demonstrates that discrete logical composition and continuous geometry can cooperate without being identified with one another.

Centroid-radius and convex-hull models provide alternative constructions, as described in [TCI-004](TCI-004-Open-Cross-section-Computation-Algorithms.md). Each model has its own assumptions and qualification boundary. Generated interior points must not be relabeled as historical observations.

## 5. Continuous-to-discrete transformation

A block index partitions a declared finite search domain into cells. Each cell is associated with a region version and a conservative certificate:

- INTERIOR: the entire cell is contained in the modeled region.
- EXTERIOR: the entire cell is disjoint from the modeled region.
- UNRESOLVED: neither assertion has been certified.

For a closed axis-aligned cell $Q=[l,h]$ and ball $B(p,r)$, define

$$d_{min}^2=\sum_k\max(l_k-p_k,0,p_k-h_k)^2,$$

$$d_{max}^2=\sum_k\max(|l_k-p_k|,|h_k-p_k|)^2.$$

For a union of balls, one ball satisfying $d_{max}\le r$ is sufficient for an INTERIOR certificate. Every ball satisfying $d_{min}>r$ is sufficient for an EXTERIOR certificate. Other cases may require stronger union-coverage tests or subdivision. The interior test is sufficient, not necessary.

Closed-cell certificates are compatible with a deterministic half-open addressing convention if each addressed cell is contained in its certified closure. Numerical comparisons require conservative rounding or error margins.

The resulting index is an acceleration structure, not an independent source of geometric truth. See [TCI-005](TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md).

## 6. Hybrid qualification and correctness

For an exact modeled region $S$, define $g(x)=1$ if $x\in S$ and zero otherwise. Suppose every direct block certificate is sound, every query is routed to the correct cell and model version, and the unresolved evaluator computes $g$ correctly. Then the hybrid evaluator agrees with $g$ on its supported domain: interior and exterior certificates establish the answer directly, and the remaining case delegates to the reference evaluator.

This conditional correctness statement does not establish that $S$ describes the true domain of valid behavior. Model qualification and geometric computation are separate obligations.

A result should therefore distinguish geometric membership, domain qualification, evidence status and numerical uncertainty. A failed lookup is not automatically a geometric No. Missing evidence may require an Unknown or Deferred status at the orchestration layer, even when the geometric plugin provides a Boolean result.

## 7. Worked synthetic example

Consider two observed passage positions $(0,0)$ and $(4,0)$ with radius one. The modeled region is their union. Let $Q_1=[-0.5,0.5]^2$, $Q_2=[1.5,2.5]\times[-0.5,0.5]$, and $Q_3=[0.5,1.5]\times[-0.5,0.5]$.

For $Q_1$, the farthest distance to the first center is $\sqrt{0.5}<1$, certifying INTERIOR. For $Q_2$, the minimum distance to either center is 1.5, certifying EXTERIOR. For $Q_3$, the first ball intersects the cell but does not contain it; the cell is UNRESOLVED under the stated tests.

| Query | Addressed cell | Evaluation | Geometric result |
|---|---|---|---|
| (0.2, 0.1) | Q1 | Direct certificate | Yes |
| (2, 0) | Q2 | Direct certificate | No |
| (0.8, 0) | Q3 | Local distance 0.8 | Yes |
| (1.2, 0) | Q3 | Local distance 1.2 | No |

The cells shown are selected examples, not a complete partition. The test illustrates the exact hybrid decision contract under ideal arithmetic. It is not a benchmark or evidence of real-world domain validity.

## 8. Differential trees and granularity relay

A differential tree organizes local differences and their resolution requirements. In a geometric implementation it may use quadtree, octree or other adaptive partitioning structures. TCI does not claim those established structures as new algorithms.

Refinement may be triggered by unresolved-query frequency, numerical uncertainty, local boundary complexity or a resource-aware error criterion. Coarsening requires a sound parent certificate or an explicitly accepted increase in unresolved evaluations.

Computational refinement preserves the intended region semantics. Semantic refinement changes the modeled object, for example by splitting a channel according to context. It requires independent qualification and a new semantic version. Confusing these operations can cause an index optimization to silently change the meaning of a decision.

Granularity relay can also operate across trajectory sampling, event abstraction, CCC expression and method decomposition. These are distinct axes and need not share a single numerical resolution parameter.

## 9. Error and residual organization

| Residual | Example | Candidate response |
|---|---|---|
| Sampling | Missing crossing between observations | Acquire evidence or revise sampling |
| Alignment | Different event phases treated as equal | Change alignment method |
| Interpolation | Model deviates from measured path | Refine or replace interpolant |
| Projection | Distinct native states collapse together | Retrieve native evidence or add perspective |
| Index | Too many unresolved cells | Refine partition or change index |
| Numerical | Boundary comparison is uncertain | Increase precision or use certified arithmetic |
| Model | Valid passage outside region | Diagnose, repair, expand or branch |
| Domain | Geometric Yes violates a rule | Enforce native constraint |
| Method | Repeated inappropriate perspective choice | Revise selection policy |

These residuals have different units and semantics. They must not be added as though they were interchangeable distances. Normalization and aggregation require declared purposes and independent validation.

For a passage union, $\min_j(\|x-p_j\|-r_j)$ provides a useful membership residual. Its sign determines membership in the closed union, but its magnitude is not generally the exact signed distance to the union boundary.

## 10. Perspective transformation contracts

A transformation is itself a method object with declared input and output types, preconditions, resource cost, loss model and evidence links. Four families are relevant:

| Family | Examples |
|---|---|
| Discrete to continuous | Interpolation, metric embedding, region construction |
| Continuous to discrete | Quantization, certified indexing, event extraction |
| Same-kind transformation | Graph abstraction, coordinate change, metric replacement |
| Hybrid to hybrid | Recompilation of a channel and its index under a new perspective |

A transformation may be non-injective, partial or stochastic. A round trip need not reproduce its original representation. Round-trip tests should specify the invariants that must survive, rather than assuming universal reversibility.

```yaml
transformation_id: section-index-compile
version: 0.1.0
source_type: continuous_section
target_type: discrete_block_index
source_version: section-v3
perspective_id: spatial-2d
preconditions:
  - declared_metric_and_units
  - bounded_index_domain
preserves:
  - native_evidence_references
  - region_membership_semantics
loss_policy: unresolved_cells_delegate_to_source
qualification_status: candidate
```

## 11. Two-Ways CCC and complementary constraints

Forward organization maps native evidence to a candidate metric model and its index. Reverse organization starts from a desired decision or unexplained residual and asks which source evidence, constraints, resolution or transformation could support it.

Reverse organization is not necessarily a numerical inverse. It can return multiple candidate explanations or none. For example, an unexpected geometric acceptance may originate from projection folding, an overly broad region model or an omitted domain rule. Native evidence retrieval and counterexample testing distinguish these alternatives.

Discrete rules may constrain continuous optimization, while continuous residuals may suggest new discrete rules. Logical truth must remain distinct from statistical confidence and metric proximity.

## 12. Hybrid process and channel graph computation

Channel graph nodes reference qualified experience regions; transition edges carry methods, guards and evidence. Continuous local evaluation can establish geometric feasibility of a candidate connector, while discrete graph search organizes candidate sequences of transitions.

A graph path is not automatically an executable trajectory. State continuity, resources, temporal ordering and domain constraints must be qualified across the entire path. Edge costs may depend on state and history, so ordinary shortest-path assumptions cannot be applied indiscriminately.

This cooperation extends to Method Channel Graphs: discrete method identities and calling paths can be compared using continuous metrics, while symbolic capability boundaries and independent tests constrain the interpretation of those metrics.

## 13. Growing transformation and method intelligence

A method selector can observe context $z$, candidate method $m$, outcome $o$ and resource cost $c$. It can propose a policy minimizing an estimated task loss subject to mandatory constraints:

$$m^*(z)\in\arg\min_{m\in M_{qualified}(z)} \widehat L(m,z).$$

The estimated loss may include latency, memory and validated decision error. Mandatory safety or correctness constraints must not be traded away by a weighted score. If no candidate is qualified, the system should defer or invoke an approved fallback.

The learning target is not merely a preferred algorithm. It includes when to construct an index, when to refine it, when to switch metric perspectives, when to retrieve native evidence, and when a representation is unsuitable altogether.

Following CDE, candidate policy revisions are evaluated against a frozen baseline, replay data and independent counterexamples. Publication requires explicit qualification; rollback restores the prior active version without erasing the history of the rejected candidate. See [TCI-008](TCI-008-Residual-Driven-Channel-Evolution.md) and [TCI-010](TCI-010-Channel-Based-Growing-Method-Intelligence.md).

## 14. Proposed execution interface

```python
def qualify(query, snapshot, budget):
    p = select_qualified_perspective(query, snapshot)
    if p is None:
        return deferred('no qualified perspective')
    x = transform(query, p)
    if not x.valid:
        return deferred('transformation unavailable')
    cell = lookup(x.position, snapshot.index_for(p))
    if cell and cell.certificate_valid(snapshot):
        geometric = cell.certified_membership()
    else:
        geometric = None
    if geometric is None:
        geometric = evaluate_region(x, snapshot, budget)
    if geometric is None:
        return deferred('unresolved geometry')
    result = qualify_native_constraints(query, geometric, snapshot)
    record_evidence_and_residuals(result)
    return result
```

This pseudocode is an interface sketch, not executable implementation. The budget must cover all stages, and a stale or unresolved certificate must never be interpreted as a direct Boolean answer. A query outside the index domain must fall back to a valid source evaluator or be deferred.

## 15. Cross-domain interpretation

In physical trajectories, continuous coordinates and dynamics coexist with discrete observations, operating modes and events. In Market Informetrics, numerical time-series channels coexist with event sequences, regime identifiers and domain constraints; geometric similarity does not establish predictive value or profitability. In AI Geometrics, spatial models coexist with heterogeneous historical evidence, survey events and geological interpretations; an inferred region does not establish the existence of a deposit.

In language and method intelligence, token sequences and calling paths are discrete while neural representations and many similarity measures are continuous. The hypothesis that LLMs acquire implicit logical trajectory channels is explored in EXT-005 and EXT-006. The existence of discrete tokens and continuous activations alone does not establish that hypothesis.

Across these domains, the proposed commonality is an organizational contract, not a universal metric or interchangeable professional algorithm.

## 16. MVP validation and baselines

The first implementation should use two-dimensional passage unions, deterministic synthetic trajectories, a fixed metric, a fixed-grid baseline and an adaptive block index. Compare direct exact evaluation, fixed-grid hybrid evaluation and adaptive hybrid evaluation using identical regions and query sets.

Test boundary points, disconnected regions, tangencies, missing cells, stale versions, degenerate inputs and out-of-domain queries. Report disagreements with the reference evaluator, unresolved fraction, latency distributions, construction time, memory, update cost and amortization over query volume. Use separate domain-labeled tests to measure false acceptance and false rejection of the region model itself.

A second phase should compare fixed perspective selection against a context-dependent policy under matched resource budgets. Hold out entire trajectory families or contexts to prevent leakage. A third phase may test cross-domain reuse and controlled method learning.

No experimental results are asserted in this release.

## 17. Testable hypotheses

| ID | Hypothesis | Falsification condition |
|---|---|---|
| TCI-011-H1 | Sound certificates and local fallback preserve reference membership | Any unexplained membership disagreement under the stated contract |
| TCI-011-H2 | Adaptive indexing improves the cost trade-off for heterogeneous boundaries | No improvement over tuned fixed-grid and direct baselines in the declared workload |
| TCI-011-H3 | Native evidence retrieval reduces projection-induced false acceptance | No reduction on held-out projection-conflict cases at matched coverage |
| TCI-011-H4 | Residual-specific responses outperform indiscriminate refinement | No improvement in error/resource trade-off under controlled residual mixtures |
| TCI-011-H5 | Learned transformation selection improves held-out task performance | No reliable improvement over fixed or hand-tuned selection at matched budgets |

These are local hypotheses supporting the broader TCI research program, particularly its hypothesis on learnable discrete–continuous transformations. Acceptance criteria, datasets and uncertainty estimates should be preregistered before experiments.

## 18. Related work and contribution boundaries

Numerical analysis, computational geometry, adaptive mesh refinement, hybrid dynamical systems, digital control, symbolic-numeric computation and graph-based planning already connect discrete and continuous mathematics. Relevant baseline families include quadtrees and octrees, spatial hashing, interval arithmetic, certified geometric predicates and hybrid automata. Their existence is not evidence for the proposed method-learning mechanism, but they are essential comparison points.

The proposed TCI contribution is their organization around shared CCC identities, explicit perspective contracts, local qualification, provenance-preserving transformations, residual diagnosis and reversible method evolution. A systematic literature review and novelty assessment remain outstanding; see [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

## 19. Open research relays

Open problems include high-dimensional index scalability, certified error propagation through composed transformations, learned metrics with structural guarantees, selection under nonstationarity, cross-perspective evidence alignment and the cost of validating learned transformation policies. Another question is whether a method-learning system can discover useful new transformations rather than merely select registered ones.

These are research openings, not prerequisites for the initial geometric MVP. The broader discrete–continuous perspective hypothesis is retained in [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 20. Conclusion

Discrete organization makes experience addressable, traceable and revisable. Continuous computation makes selected aspects of experience measurable, interpolable and optimizable. Shared structural identity allows these perspectives to cooperate while retaining their different semantics and error boundaries.

TCI proposes that this cooperation should itself become an explicit object of method learning. The immediate engineering task is to validate the hybrid cross-section computation contract; the longer-term research task is to learn when, where and at what granularity transformations should occur.

## Research navigation

- [TCI-002 — CCC-Based Trajectory and Channel Representation](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)
- [TCI-003 — Trajectory Alignment and Cross-section Extraction](TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md)
- [TCI-006 — Multi-Granularity and Multi-Perspective Channels](TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md)
- [SPEC-004 — Variable-size Block Index and Boundary Evaluation](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [EX-005 — Variable-size Block Index Lab](../examples/EX-005-Variable-size-Block-Index-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- Next: [TCI-012 — Cross-Domain Applications and AI-Native Architecture](TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md)
