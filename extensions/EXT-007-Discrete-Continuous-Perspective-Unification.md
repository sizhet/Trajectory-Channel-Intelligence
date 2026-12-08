# EXT-007 — Discrete–Continuous Perspective Unification

**Trajectory Channel Intelligence (TCI) · Research Extension · v0.1.0**  
**Status:** Specification-first research proposal; open engineering relay.  
**Companion:** [TCI-011 — Discrete–Continuous Hybrid Structural Computation](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md)

## Abstract

Discrete and continuous computation are often organized around different mathematical objects, representations, algorithms, and engineering practices. This extension investigates whether, for suitable classes of problems, they can be organized as complementary and transformable perspectives of shared structural objects. Trajectory Channel Intelligence provides a bottom-up example: discrete historical CCC occurrences support continuous experience regions; continuous regions support discrete spatial indexes; local continuous qualification resolves uncertain discrete blocks; and observed residuals trigger discrete structural evolution. The proposed contribution is not a universal equivalence between discrete and continuous mathematics, but a framework in which representation, transformation, granularity, and hybrid computation become explicit objects of method learning. The extension connects this hypothesis to differential trees, Two-Ways CCC, constrained delta evolution, language-mediated intelligence, and cross-domain process systems. It defines analytical fixtures, capability boundaries, falsifiable hypotheses, and an incremental validation roadmap. No new empirical benchmark or neural training result is claimed.

## 1. Motivation and research boundary

Discrete mathematics offers addressable objects, combinatorial relations, logical constraints, and explicit transitions. Continuous mathematics offers metric relationships, interpolation, optimization, differential behavior, and regional approximation. Neither is inherently superior. Their suitability depends on the problem, available evidence, required precision, and computational budget.

Existing numerical analysis, finite-element methods, computational geometry, adaptive meshes, hybrid dynamical systems, digital control, and graph signal processing already connect these traditions. TCI does not claim to originate hybrid computation. Its research question is whether the choice and transformation of perspectives can themselves become reusable, qualifiable, incrementally evolving intelligence assets.

A perspective is a task-dependent representation of a structural object, not an assertion that all representations preserve all properties. Some objects admit no useful continuous representation; others cannot be finitely discretized without loss. A failed transformation is a legitimate research result.

![Discrete–Continuous Perspective Unification](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

*Figure 14. Proposed organization of discrete and continuous perspectives, their transformations, qualification, and method evolution.*

## 2. Shared structural identity and perspective-specific semantics

Let O denote a versioned structural object with native evidence E, identity I, context K, and constraints C. A perspective P defines a representation R_P(O), its semantics, and supported operations. For a discrete perspective D and continuous perspective U, write:

```text
O = (I, E, K, C, version)
R_D(O) = discrete representation under D
R_U(O) = continuous representation under U
```

Shared identity means that both representations refer to the same declared object and evidence scope. It does not mean that they are interchangeable. A discrete event may have a continuous timestamp, a spatial position, and categorical attributes. Its logical identity cannot in general be recovered from position alone.

Every transformation must declare source and target perspectives, preserved properties, discarded information, assumptions, uncertainty, and validity scope. Native evidence remains independently addressable. Derived representations must not silently replace their source.

## 3. TCI as a bottom-up hybrid computation fixture

A trajectory is an ordered sequence of CCC occurrences, each carrying a position in a declared metric perspective and other structural attributes. Multiple aligned trajectories provide passages at a common section coordinate. Their native sampling is discrete; the candidate cross-section may be continuous.

The TCI computation cycle is:

1. Organize discrete native occurrences and their provenance.
2. Align trajectories and extract passages at a common coordinate.
3. Construct a continuous region using a declared plugin.
4. Organize that region using a discrete variable-size block index.
5. Resolve uncertain blocks using the native geometric evaluator.
6. Record discrete decisions, evidence, and continuous or categorical residuals.
7. Qualify candidate structural deltas and publish a new version when justified.

The cycle does not require all stages to use the same metric or granularity. Alignment, extraction, construction, indexing, and qualification remain distinct method families. See [TCI-003](../papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md) and [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md).

## 4. Continuous construction from discrete evidence

For passages p_j in Euclidean space, three initial construction methods illustrate different assumptions:

- Algorithm 11: centroid C, maximum passage distance R, and extension s define a ball of radius R+s.
- Algorithm 12: a union of local influence balls B(p_j,r_j) preserves local structure and may preserve disconnected regions or holes.
- Algorithm 13A: a convex hull of passages, optionally extended by a Minkowski ball, assumes convex interpolation is appropriate. Algorithm 13B approximates this region through derived interior passages and a passage-union plugin, with explicit approximation bounds.

These constructions are alternative hypotheses about an experience region, not additional observed evidence. Interpolation is derived evidence; hypothetical synthesis is generated evidence. Qualification is independent of origin. A region can accept a position geometrically while domain constraints reject the corresponding action.

### Analytical fixture A: representation-dependent acceptance

Take passages (-2,0) and (2,0), with radius or extension 0.5. The centroid ball has radius 2.5; the passage union consists of two radius-0.5 disks; the extended convex hull is a capsule around the line segment.

| Query | Centroid ball | Passage union | Extended hull |
|---|---|---|---|
| (0,0) | Yes | No | Yes |
| (0,1) | Yes | No | No |
| (-2,0.5) | Yes | Yes | Yes |
| (3,0) | No | No | No |

The table follows analytically from the definitions. It does not establish which method is correct for a professional domain. Independent labels and evidence determine suitability. A gap may represent a genuine exclusion, insufficient observation, or a valid but unobserved corridor.

## 5. Discrete organization of continuous regions

Let S be a closed candidate region and B a closed block enclosure. Conservative block certificates are:

```text
INSIDE:     B is a subset of S
OUTSIDE:    B and S have empty intersection
UNRESOLVED: neither certificate has been established
```

An unresolved block is not a negative result. A missing hash entry is not a proof of exclusion. Boundary points require consistent inclusion semantics and numerical tolerances.

For an axis-aligned block and a ball, minimum and maximum squared distances from the ball center to the block give sufficient exact-arithmetic tests. For a union, one ball covering the block suffices for INSIDE; all balls being disjoint suffices for OUTSIDE. Other inside blocks may remain unresolved under this conservative test.

A quadtree or octree provides adaptive granularity. Tree descent costs depend on depth; a direct finest-cell directory can provide expected constant-time hash lookup after address computation, at potentially substantial memory cost. Variable-size indexing does not by itself guarantee a single lookup.

See [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md) and [EX-005](../examples/EX-005-Variable-size-Block-Index-Lab.md) for the computational contract and reference experiment.

## 6. Differential trees as a granularity relay

A differential tree can organize local differences and the granularity at which they should be represented. In a geometric setting, refinement may be triggered by a boundary intersection, approximation uncertainty, or excessive local query cost. In a logical setting, refinement may be triggered by contradictory labels, missing guards, or a method failure.

These triggers are not equivalent. Geometric refinement reduces spatial discretization error; semantic refinement introduces distinctions in context or representation. More spatial cells cannot resolve a contradiction between two contexts that share identical coordinates.

The proposed relay is bidirectional: continuous residuals can trigger discrete refinement, while discrete organization determines where continuous evaluation is necessary. Coarsening is equally important when finer distinctions provide no independently demonstrated benefit.

Adaptive mesh and tree-based indexing are established baselines. The research extension is to test whether similar granularity-control interfaces can support geometric, logical, semantic, and method-experience objects without erasing their distinct semantics.

## 7. Four transformation families

| Family | Example | Required qualification |
|---|---|---|
| Discrete to continuous | Passage set to influence region | Coverage assumptions, metric validity, interpolation error |
| Continuous to discrete | Region to certified blocks | Soundness, resolution, boundary handling |
| Same-kind transformation | Reindexing a graph or changing continuous coordinates | Identity, invariants, correspondence |
| Hybrid to hybrid | Replace alignment and index jointly | Dependency closure, end-to-end qualification |

A transformation may be partial, many-to-one, stochastic, or non-invertible. Its reverse may require new evidence rather than a mathematical inverse. Transformations must support unsupported and indeterminate outcomes.

For a declared property f and transformation T, an error contract may bound the discrepancy between f evaluated before and after transformation, where the comparison is meaningful. For categorical or logical properties, a preservation predicate may be more appropriate than a scalar norm. Unknown error bounds must remain unknown.

## 8. Analytical fixture B: discretization and loss

Consider the interval S=[0,1] and a grid with spacing h=0.25. Nearest-grid-point quantization maps both 0.10 and 0.12 to 0. The coordinate error is bounded by h/2 for interior nearest-grid quantization, but the original coordinate is not uniquely recoverable.

If a domain predicate distinguishes x<0.11 from x>=0.11, the two points have different labels despite identical quantized representations. No classifier using only the quantized coordinate can recover both labels correctly. Refinement, native-coordinate fallback, or an additional attribute is necessary.

This simple counterexample demonstrates why metric approximation guarantees cannot automatically be interpreted as logical preservation guarantees. The same principle applies to embedding collisions, projection loss, and context aggregation.

## 9. Two-Ways CCC and active perspective preparation

Forward computation asks which representations and methods are feasible given available evidence and resources. Reverse computation asks which evidence, resolution, or transformation properties are required to satisfy a target claim.

For example, a target coordinate error tolerance epsilon=0.03 requires h<=0.06 under the nearest-grid assumptions of Section 8. This is a necessary design condition for that error guarantee, not proof of domain qualification. A discontinuous decision boundary may still require exact evaluation.

Reverse CCC can also identify missing context, unobserved trajectory passages, or a required transition guard. Active observation can then seek evidence, while active preparation can propose a new perspective or method. Neither proposal authorizes external action or establishes the required condition automatically.

Boolean combinations of CCC claims can express joint constraints across perspectives. Marginal acceptance in each projection does not generally imply joint acceptance. Unknown claims must not be coerced into false or true merely to complete a Boolean expression.

## 10. Perspective switching as a method-learning object

A candidate transformation method should expose a stable identity, version, source and target types, configuration, applicability conditions, evidence references, loss contract, resource limits, and lineage. A method-selection policy compares qualified alternatives under a declared objective and hard constraints.

The policy may select a discrete search, continuous optimization, hybrid evaluation, or abstention. It may also decide when to refine, coarsen, request evidence, or change the representation itself. This is a proposed form of Discrete–Continuous Perspective Switching Intelligence.

Three learning levels are distinguished:

- Experience learning: improve a region, index, or representation using qualified evidence.
- Method learning: improve the choice of transformations and hybrid computation methods.
- Meta-method learning: improve the policy by which transformation methods are discovered and qualified.

The MVP uses manually registered methods and fixed selection policies. Autonomous method evolution is a later research objective, not an assumed capability.

## 11. Residual localization and reversible evolution

Residuals should be localized before proposing structural change. Relevant families include sampling, alignment, interpolation, quantization, embedding distortion, index inconsistency, context conflict, numerical error, domain qualification, and method cost.

A geometric residual may justify local refinement. A context conflict may require a new perspective or branch. A numerical error may require a more robust evaluator. A resource residual may justify coarsening or a different index. No residual alone proves the need for branching.

CDE stages candidate deltas against a pinned base snapshot, requalifies affected dependencies, and publishes only independently qualified changes. Rollback restores a qualified structural configuration in a new version; it does not undo external actions or erase evidence. See [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md).

## 12. LLM encoding and logical trajectories

LLMs provide an important existing example of interaction between discrete token sequences and continuous numerical representations. Tokenization, embedding, contextual transformations, and token generation involve different representational forms. This observation motivates, but does not prove, the hypothesis that implicit logical trajectory channels develop within LLMs.

A hidden-state trajectory is not automatically a semantic trajectory. Euclidean proximity need not imply logical equivalence, and a generated chain of thought need not faithfully describe internal computation. Metric choice, alignment, projection distortion, and causal relevance require separate investigation.

An explicit SI representation may organize candidate logical paths, constraints, and counterexamples extracted from language. It may return qualified examples or structural guidance to an LLM through context or training. External structural organization does not automatically change model parameters.

The proposed experiments in [EXT-005](EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) and [EXT-006](EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md) distinguish behavioral, representational, and causal evidence. This extension adds representation and transformation choices as controlled experimental variables.

## 13. Cross-domain engineering relays

**Market Informetrics (MI-SESI).** Discrete market events and continuous price or feature trajectories can be organized under distinct perspectives. Normalization, time alignment, regime labels, and subject intervention may change the meaning of a region. Historical membership is not a trading recommendation or proof of future performance. Evaluation should use chronological splits and account for transaction costs and regime change.

**AI Geometrics.** Discrete observations, samples, and historical events may support continuous spatial hypotheses. A derived corridor is not proof of mineralization. Native observations, uncertainty, geological constraints, and active observation remain essential. Spatially separated validation can reduce leakage from neighboring samples.

**Method learning and professional software.** Discrete calling paths and continuous cost or confidence representations may support method selection. A high similarity score cannot replace hard applicability conditions. Existing solvers can be encapsulated without replacing their validated domain logic.

These are proposed research relays, not implemented application results. The common objective is to reuse structural contracts while retaining domain-specific semantics and independent qualification.

## 14. Candidate transformation record

The following illustrative YAML is a proposed extension of the existing method and evidence contracts; it is not a new normative schema.

```yaml
transformation_id: TCI-TRANS-BLOCK-001
version: 0.1.0
source_perspective: euclidean_region_2d
target_perspective: certified_dyadic_blocks
source_object_ref: section-demo@v1
method_ref: block-certification@v1
configuration:
  max_depth: 6
  boundary_policy: native_fallback
preservation:
  claim: membership_decision
  scope: certified_blocks_and_native_fallback
  assumptions:
    - consistent_closed_region_semantics
    - sound_block_certificates
    - valid_numeric_evaluation
loss:
  native_geometry_recoverable_from_index: false
  approximation_bound: null
  bound_status: not_established
qualification:
  status: not_evaluated
  evidence_refs: []
resource_limits:
  max_directory_entries: 4096
lineage:
  parent_method_ref: null
```

A resource limit is not evidence that the implementation satisfies it. Qualification must bind the actual configuration, evidence, and evaluator version. The native region remains available for unresolved queries.

## 15. Validation design and baselines

Compare exact native evaluation, fixed-grid approximation, adaptive indexing with exact fallback, and a learned perspective-selection policy. Use identical source evidence, query sets, inclusion semantics, and independent reference labels. Separate geometric agreement from domain accuracy. Report false acceptance and rejection, unresolved rate, construction and query cost, memory, update cost, and representation loss. Undefined rates must remain undefined rather than being reported as zero.

Use both boundary-heavy and interior/exterior-heavy workloads; vary dimensionality, sampling density, noise, context conflicts, and distribution shift. Split by independent trajectory, time, or domain as appropriate. Report worst-case and typical costs, not just favorable averages. Include the cost of transformation, qualification, and fallback in any efficiency claim.

For method learning, compare fixed policies, simple heuristic selection, flat experience retrieval, and channel-organized selection with matched evidence and compute. For LLM experiments, match training resources and control extra relational information, serialization, and token counts. No empirical results are supplied by this extension.

## 16. Falsifiable research hypotheses

| ID | Hypothesis | Failure condition |
|---|---|---|
| H-EXT7-A | Explicit shared-object perspective contracts reduce integration errors relative to ad hoc conversions. | No reproducible improvement after accounting for contract overhead. |
| H-EXT7-B | Conservative adaptive indexing with fallback improves the cost–accuracy tradeoff relative to fixed-grid and native baselines. | No improvement on preregistered workloads, or unsound certificates. |
| H-EXT7-C | Residual-localized perspective switching improves qualification under context conflicts and representation loss. | Equivalent or worse performance than fixed or simple heuristic policies. |
| H-EXT7-D | Method-channel organization improves transformation selection on held-out problem families. | Gains disappear under matched evidence, budget, and retrieval baselines. |
| H-EXT7-E | Controlled structural supervision improves logical path generalization beyond flat multi-trajectory supervision. | Gains disappear under content and resource controls, or fail independent replication. |

Preregister practical effect thresholds, primary metrics, workloads, and uncertainty reporting before evaluation. H-EXT7-E supports at most a behavioral claim unless separate internal and causal evidence is established. These local hypotheses elaborate the repository-level H-10 and related H-03, H-04, and H-09.

## 17. Bottom-up validation roadmap

**Phase I — Exact and conservative hybrid primitives.** Reuse the three cross-section plugins, alignment interface, and variable-size block index. Verify boundary cases, missing evidence, numerical behavior, and exact fallback against an independent oracle.

**Phase II — Perspective contracts and controlled switching.** Introduce explicit source/target semantics, loss records, context distinctions, and manual selection policies. Compare fixed and adaptive granularity under matched workloads.

**Phase III — Residual-driven method evolution.** Record transformation episodes, compare candidate deltas, qualify changes, and test rollback. Evaluate flat versus channel-organized method experience retrieval before enabling autonomous policy changes.

**Phase IV — Cross-domain and LLM relays.** Reuse the contracts in MI-SESI and AI Geometrics adapters; investigate logical channel supervision and internal representations with controlled experiments. Proceed only when earlier contracts and evidence are adequate.

## 18. Open residuals, related work, and conclusion

Open questions include how to choose meaningful metrics for logical objects; how to certify lossy transformations; how to preserve joint constraints across projections; how to control granularity across heterogeneous perspectives; how to learn switching policies without overfitting; how to detect non-identifiable representations; and how to compare hybrid architectures fairly when their costs differ.

Relevant established research families include numerical analysis, finite-element and adaptive mesh methods, computational geometry, abstract interpretation, hybrid systems, graph signal processing, representation learning, and automated algorithm selection. A systematic literature review and novelty assessment remain open; see [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md). The proposed unification is an organizational and method-learning hypothesis, not a replacement for these disciplines.

Related TCI assets: [TCI-006](../papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md), [TCI-010](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md), [TCI-011](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md), [EXT-003](EXT-003-Cross-section-and-Channel-Method-Learning.md), and [EX-009](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md).

Related SI research programs include [Metric Space CCC Words Encoding and Applications](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications), [Comparative Intelligence of CCC Encoding and Word Encoding](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding), [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), and [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization). These links identify research connections, not independent empirical confirmation.

The central proposition can be summarized in four statements:

> Discrete computation makes experience addressable and organizable.  
> Continuous computation makes suitable aspects of experience measurable, generalizable, and optimizable.  
> Structural intelligence can organize their qualified cooperation.  
> Method learning may improve when, where, and at what granularity their perspectives should be transformed.

The research objective is not to eliminate the distinction between discrete and continuous computation. It is to make that distinction, and the qualified transformations across it, a productive object of growing intelligence.

---

**Evidence status:** Analytical fixtures only; no new benchmark, software implementation, neural training, or causal experiment was performed for this extension. Figure reference and repository-relative links follow the planned TCI v0.1.0 structure and require repository-level verification before release.
