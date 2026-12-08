# TCI-005 — Variable-size Block Index and Hybrid Qualification

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Version:** v0.1.0  
**Status:** Specification-first research paper; proposed architecture and validation plan  
**Scope:** Adaptive spatial indexing, in-situ geometric qualification, and discrete–continuous hybrid computation

## Abstract

Trajectory channel cross-sections can be represented as continuous geometric regions constructed from discrete historical passages. Repeated membership queries against these regions may become expensive as evidence accumulates. This paper proposes a Variable-size Block Index (VBI) that organizes a cross-section into adaptively sized spatial blocks, distinguishing certified interior blocks, certified exterior blocks, and unresolved boundary blocks. Interior and exterior blocks support direct geometric decisions; unresolved blocks invoke local refinement or the original cross-section evaluator. The index is a derived computational perspective rather than a replacement for the underlying CCC objects, evidence, or geometric model. A versioned addressing contract, conservative classification rules, and residual-driven refinement enable the integration of discrete lookup and continuous computation without silently changing membership semantics. The paper develops a minimal implementation design, worked examples, complexity boundaries, incremental update rules, and a falsifiable validation roadmap. Its broader research proposition is that the selection and transformation of discrete and continuous perspectives can itself become an object of growing method intelligence.

**Keywords:** trajectory channel, CCC, variable-size block index, differential tree, spatial hashing, hybrid qualification, residual, adaptive granularity, method learning

![Variable-size Block Index and Boundary Qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

*Figure 005. Proposed hybrid qualification architecture: discrete passages generate continuous regions; adaptive blocks certify local membership where possible; unresolved blocks return to in-situ continuous evaluation. Conceptual illustration, not benchmark evidence.*

## 1. Motivation and research question

TCI-004 defines an open family of cross-section construction and evaluation methods. The centroid-radius method provides a simple global envelope; observed passage union provides a local, potentially non-convex region; convex construction provides a different generalization of historical passages. Their computational costs and semantic assumptions differ.

For a passage union with thousands of local influence regions, a naive evaluator may inspect many regions for every query. Yet much of the cross-section can often be classified in advance. A point deep inside a certified region does not require the same computation as a point near a complicated boundary. The research question is whether this distinction can be organized into a reusable, adaptive and evidence-preserving computational primitive.

The proposed architecture separates construction cost from repeated evaluation cost. It does not assume that indexing is always beneficial: a small passage set or a cheap centroid-radius evaluator may be faster without an index. The choice is a method-selection problem.

## 2. Structural objects and mathematical contract

Let a qualified passage set at channel coordinate $u$ be $P_u=\{p_1,\ldots,p_m\}$ in a declared Euclidean section coordinate system of dimension $d$. Each passage references its source CCC, alignment method, provenance and qualification status. Let the construction plugin define a region $S_u\subseteq\mathbb R^d$ and its membership predicate

$$M_u(x)=\mathbf 1[x\in S_u].$$

For the passage-union plugin, $S_u=\bigcup_j B(p_j,r_j)$, where each radius is a configured or independently qualified influence parameter. Observing a passage does not establish that every point in its influence ball is historically observed or domain-valid.

The index is bound to a section identifier, geometry version, coordinate frame, metric, tolerance policy and plugin version. It must not silently mix positions from different sections or perspectives. A block is an axis-aligned box in the declared coordinate system; alternative partitions may be added through plugins.

A bounded root domain $D$ is required for the minimal index. A query outside $D$ is not automatically outside $S_u$ unless a certified enclosure establishes $S_u\subseteq D$. Otherwise the original evaluator is required.

## 3. The three-state block contract

For a block $Q$, the following labels describe certificates, not estimates:

| Label | Required invariant | Query action |
|---|---|---|
| INTERIOR | $Q\subseteq S_u$ | Geometric Yes |
| EXTERIOR | $Q\cap S_u=\varnothing$ | Geometric No |
| UNRESOLVED | Neither certificate established | Refine or evaluate original predicate |

UNRESOLVED includes genuine boundary intersections and blocks for which the chosen certification algorithm is insufficient. It does not assert that a geometric boundary actually crosses the block. A block jointly covered by multiple balls may remain unresolved if the classifier only recognizes single-ball coverage.

For closed geometric regions, boundary points are included unless the plugin explicitly defines a different policy. Partition ownership and geometric inclusion are separate: half-open cells can provide unique addresses while certificates are conservatively computed on their closures.

### 3.1 Qualification layers

A geometric Yes is not necessarily a domain Yes. A channel may represent feasible historical behavior without establishing safety, causal validity, legality, or future success. Other CCC components can carry constraints that require separate evaluation.

The proposed result separates `geometry_status`, `domain_status`, `evidence_status`, and `execution_status`. A missing or failed evaluator returns UNKNOWN or ERROR, not a fabricated No. Confidence is optional and must have an independent interpretation and calibration.

## 4. Conservative certification for passage unions

Let $Q=\prod_{k=1}^d[a_k,b_k]$. For a passage center $p$, define squared minimum and maximum distances to the closed box:

$$d_{\min}^2(p,Q)=\sum_k(\max(a_k-p_k,0,p_k-b_k))^2,$$

$$d_{\max}^2(p,Q)=\sum_k\max((a_k-p_k)^2,(b_k-p_k)^2).$$

For closed Euclidean balls, a sufficient interior certificate is the existence of a ball satisfying $d_{\max}^2(p_j,Q)\le r_j^2$. An exterior certificate holds when every ball satisfies $d_{\min}^2(p_j,Q)>r_j^2$. Otherwise the block is unresolved.

The exterior test is exact for disjointness from a finite union of closed balls in exact arithmetic. The interior test is sufficient but not necessary. More expensive union-coverage tests may improve certification but are not required for correctness.

The centroid-radius plugin is the single-ball special case. For a convex polytope represented by halfspaces $a_i^Tx\le b_i$, maximizing each linear expression over the box gives an interior certificate; a single separating halfspace gives a sufficient exterior certificate. Failure to find such a halfspace does not prove intersection. A stronger feasibility solver can be supplied by the plugin. For expanded convex regions, the evaluator must respect the actual Minkowski-sum semantics rather than assume that independently shifting every facet gives an exact rounded offset.

### 4.1 Numerical reliability

Floating-point implementations must use conservative error bounds, interval arithmetic, or a declared uncertainty margin with a reliable fallback. A tolerance band must not be treated as an exact membership certificate. If an inequality cannot be certified, retain UNRESOLVED. A final evaluator that is itself numerically uncertain should expose that uncertainty.

## 5. Variable-size blocks and differential organization

A uniform grid applies the same resolution everywhere. VBI instead allocates large blocks where membership is easy to certify and smaller blocks where local distinctions matter. A quadtree in two dimensions or octree in three dimensions is a straightforward implementation. In higher dimensions, binary axis splits may avoid creating $2^d$ children at each refinement.

The tree is a discrete organizational perspective over continuous geometry. Each node records bounds, certificate, children, evidence references and version. The refinement policy can consider geometric ambiguity, query frequency, error tolerance, resource budget and domain residuals. Query frequency may determine where to spend resources, but it cannot override certificate semantics.

A differential tree in the broader SI sense may additionally organize semantic distinctions, alternative metrics and method failures. The geometric partition tree is a concrete implementation instance, not a complete definition of the general SI differential tree.

### 5.1 Construction pseudocode

```text
build_node(box, candidate_regions, depth, budget):
    candidates = conservatively_filter(candidate_regions, box)
    certificate = certify(box, candidates)
    if certificate is INTERIOR or EXTERIOR:
        return leaf(box, certificate)
    if depth_limit or size_limit or budget_exhausted:
        return leaf(box, UNRESOLVED, candidates)
    children = partition(box)
    return branch(box, build_each(children, candidates))
```

Candidate filtering must never discard a region that could intersect the block. A leaf's candidate list may accelerate the fallback only if it is complete for that leaf. Empty candidate sets certify exterior for the passage-union plugin, but not for arbitrary plugins without an equivalent contract.

## 6. Addressing and the Hashmap proposition

The original VBI engineering intuition is to convert a position into a block address and obtain a Yes/No decision through a Hashmap. This is particularly attractive when the address can be computed directly.

For a uniform grid with origin $o$ and cell width $h$, a key is $k_i=\lfloor(x_i-o_i)/h\rfloor$. A hash table can provide expected constant-time lookup in the number of stored keys under standard hashing assumptions; coordinate conversion still costs $O(d)$. Worst-case lookup, memory use and cache behavior depend on implementation.

Variable-size blocks require an additional location mechanism. A key may encode `(section_id, version, level, cell_coordinates)`, but the correct level is not generally known before locating the leaf. The following alternatives are legitimate:

| Address strategy | Lookup characteristics | Trade-off |
|---|---|---|
| Tree traversal | Up to depth $L$ | Compact adaptive representation |
| Level-key Hashmap | Up to $L+1$ level probes | Simple versioned keys |
| Fine-grid directory to adaptive leaf | Direct directory lookup plus leaf access | Potentially large directory |
| Cached local leaf | Constant work on cache hit | Requires locality and version checks |

A single Hashmap lookup is therefore a conditional optimization, not a general complexity guarantee for variable-size blocks. A fine-grid directory can trade memory for direct addressing. Morton codes or other spatial keys can improve locality, but do not alone solve adaptive leaf discovery.

## 7. Hybrid query execution

```text
query(section, x, context):
    verify_frame_and_version(section, x)
    leaf = locate_leaf(section.index, x)
    if leaf is absent or stale:
        geometry = section.plugin.evaluate(section.geometry, x)
    else if leaf.certificate == INTERIOR:
        geometry = YES
    else if leaf.certificate == EXTERIOR:
        geometry = NO
    else:
        geometry = section.plugin.evaluate_local(x, leaf.candidates)
    return qualify_other_CCC_constraints(geometry, context)
```

If local evaluation is unsupported, call the full original evaluator. The index is an accelerator and should not redefine the target predicate. The MVP may use a fixed maximum depth and no query-time refinement; later versions may refine hot unresolved leaves under a controlled budget.

### 7.1 Soundness proposition

Assume the partition locator returns a block containing the query, all certificates are valid for the active geometry version, and fallback evaluation returns the original membership predicate. Then the hybrid geometric result equals the original predicate wherever that predicate is decidable by the evaluator. The argument follows by cases on the three block labels. This is a conditional correctness argument, not evidence that a particular implementation satisfies its assumptions.

## 8. Worked numerical example

Consider two closed balls in a two-dimensional section: $p_1=(0,0)$, $p_2=(3,0)$, both with radius 2. Use the root domain $[-2,6]\times[-4,4]$, which encloses the union. Example blocks are:

| Block | Minimum/maximum distance evidence | Certificate |
|---|---|---|
| $[0,1]\times[0,1]$ | Maximum squared distance to $p_1$ is 2 | INTERIOR |
| $[0,1]\times[3,4]$ | Minimum squared distances are 9 and 13 | EXTERIOR |
| $[1,2]\times[1,2]$ | Both balls intersect; neither covers the entire block | UNRESOLVED |

For the unresolved block, query $(1.5,1)$ has squared distance 3.25 to either center and is inside. Query $(1.5,1.8)$ has squared distance 5.49 to either center and is outside. The same block therefore requires distinct continuous decisions.

A second example illustrates conservative uncertainty: $[1,2]\times[-0.5,0.5]$ is covered by the union, since every point has horizontal distance at most 1.5 from one center and squared distance at most 2.5. Neither individual ball covers the entire box: its farthest squared distance is 4.25. The simple classifier leaves it unresolved, correctly sacrificing acceleration rather than correctness.

These blocks are illustrative local boxes, not a claim that they are all leaves of one particular quadtree. All values are synthetic and analytically derived.

## 9. Residual semantics and granularity control

For passage union, the scalar $\rho(x)=\min_j(\|x-p_j\|-r_j)$ provides a membership-compatible residual: nonpositive values indicate membership under exact arithmetic. It is not generally the signed distance to the union boundary inside overlapping balls. Different plugins may expose different residual semantics and units; comparisons require an explicit normalization or qualification contract.

Distinguish four residual sources:

- **Index residual:** unresolved certification, excessive depth or costly fallback.
- **Numerical residual:** uncertainty in arithmetic, projection or approximation.
- **Model residual:** discrepancy between geometric membership and qualified new experience.
- **Perspective residual:** disagreement between different coordinate systems, metrics or methods.

Only the first is directly addressed by finer spatial blocks. Refining the index cannot correct a wrong channel model. Model residuals may instead trigger radius adjustment, new passage qualification, contraction or branching. Perspective residuals may require returning to original CCC evidence.

## 10. Incremental evolution and version consistency

For a pure addition of a ball, existing interior certificates remain valid because the region grows monotonically. Exterior and unresolved blocks intersecting the new ball require reconsideration. For a pure removal, existing exterior certificates remain valid; interior certificates may become invalid if they depended on removed coverage. Changes to alignment, metric, tolerance or coordinate frame may invalidate the entire index.

A proposed update transaction is:

1. Qualify the candidate delta independently of the index.
2. Create a new immutable geometry version.
3. Determine conservatively affected blocks and dependencies.
4. Rebuild or recertify affected blocks; share unaffected certified structure when valid.
5. Atomically publish the geometry and matching index version.
6. Retain lineage and a rollback reference.

If affected-region discovery is uncertain, rebuild or use the original evaluator. Queries must never use certificates from a mismatched geometry version. Index-only refinement can create a new index revision without changing the underlying geometry version.

Sibling blocks can be coarsened when the parent can be certified or when complete child certificates establish the parent invariant. An unresolved parent may also replace its children to save memory, provided fallback semantics are preserved. Coarsening is not evidence that historical experience has been removed.

## 11. Proposed data and plugin contract

```yaml
section_id: section-u-025
geometry_version: 3
index_revision: 2
coordinate_frame: section-local-2d
metric: euclidean
construction_plugin: passage-union
root_bounds: [[-2, 6], [-4, 4]]
partition: quadtree
max_depth: 8
boundary_policy: closed
certificate_policy: conservative
leaf_example:
  key: [2, 1, 0]
  status: UNRESOLVED
  candidate_region_refs: [ball-001, ball-002]
  evidence_refs: [passage-001, passage-002]
```

The leaf key is illustrative; its bounds are derived from the root, partition and level. A production schema must specify integer coordinate conventions, overflow handling and canonical serialization.

```text
build_index(cross_section, index_config) -> IndexSnapshot
locate(index_snapshot, position) -> LeafRef | OutOfDomain
certify(block, geometry, policy) -> Certificate
query(cross_section, index_snapshot, position, context) -> EvaluationResult
update_index(old_snapshot, new_geometry, qualified_delta) -> IndexSnapshot
```

Certificates should record their type, applicable geometry version, proof method and optional supporting references. The index may omit expensive residual calculation for direct decisions; an absent residual must be represented as absent, not zero. SPEC-004 and SPEC-005 are intended to formalize these interfaces.

## 12. Computational cost and resource boundaries

Let $m$ be the number of balls, $N$ the number of visited tree nodes, $L$ maximum depth and $k$ the number of candidates in a queried unresolved leaf. A naive union evaluator costs $O(md)$ per query. A naive index builder that checks all balls at every node costs $O(Nmd)$; conservative candidate propagation may reduce actual work. Tree lookup costs up to $O(Ld)$ for conventional coordinate-based child selection, followed by $O(kd)$ local evaluation when required. Memory includes tree nodes and candidate references, which can dominate if heavily duplicated.

For a full regular $d$-dimensional subdivision, the number of cells at depth $L$ can grow as $2^{dL}$. Adaptive partitioning does not eliminate this worst case. High-dimensional metric spaces may require alternative indices, sparse projections or direct evaluation. Projection must be qualified for distortion and cannot certify original-space membership without suitable bounds.

For $q$ repeated queries, indexing is beneficial in total time only when build and maintenance costs plus indexed query costs are below direct evaluation costs. With mean query costs $t_d$ and $t_i$, build cost $B$ and maintenance cost $U$, a simple break-even condition is $q(t_d-t_i)>B+U$, assuming $t_d>t_i$. This is a planning model, not a measured speedup.

## 13. Discrete–continuous hybrid structural computation

The VBI pipeline illustrates a recurring transformation:

```text
Discrete CCC passages
  -> continuous influence regions
  -> Boolean region composition
  -> discrete adaptive block organization
  -> continuous in-situ boundary evaluation
  -> discrete qualification and residual records
  -> qualified structural evolution
```

The discrete and continuous representations share an underlying structural identity but are not automatically equivalent. The region construction generalizes observations; the block index approximates the organization of the region while preserving decisions through conservative certificates and fallback. Each transformation has its own information-loss and uncertainty boundary.

The same design principle may apply to semantic or logical channels only where an appropriate metric, coordinate system and qualification predicate exist. Geometric proximity alone cannot establish logical equivalence. TCI-011 and EXT-007 investigate the broader perspective-unification hypothesis.

## 14. Growing method intelligence

The system may eventually learn which construction plugin, partition strategy, depth budget, candidate filter and addressing method to use. The method object should include applicability conditions, version, resource requirements, validation evidence and failure cases.

A proposed loop is: observe workload and residuals; generate candidate methods; compare against direct evaluation and resource baselines; qualify the candidate; adopt, branch or reject it; retain rollback capability. A faster method that introduces unqualified membership errors must not be promoted merely because its latency is lower.

For the MVP, method selection is manual and configurations are fixed. Automated method generation, multi-perspective switching and learned refinement policies are research relays, not implemented capabilities.

## 15. MVP implementation and validation roadmap

The minimal implementation should support two-dimensional passage unions, closed balls, a bounded quadtree, conservative three-state certificates, direct tree lookup and exact-predicate fallback subject to numerical reliability. A uniform-grid Hashmap is a useful comparative implementation. Incremental updates can initially rebuild the entire index while preserving version semantics.

| Test family | Required observations |
|---|---|
| Interior/exterior certificates | No incorrect certified decisions against independent reference |
| Boundary and tangency | Correct closed-set behavior or explicit numerical uncertainty |
| Non-convex and disconnected regions | Preserve gaps and holes represented by the source model |
| Joint coverage | Conservative unresolved classification remains correct |
| Empty and degenerate data | Explicit empty-region or invalid-construction policy |
| Address boundaries | Unique cell ownership and correct root-edge handling |
| Version changes | No stale certificate reuse |
| Resource stress | Build time, memory, depth, fallback rate and query latency |
| Workload variation | Break-even behavior under uniform, clustered and boundary-heavy queries |

Use analytic cases, randomized property tests, and an independent brute-force membership evaluator. Sample near boundaries deliberately; uniform random testing alone may miss important errors. Record false acceptance and rejection separately from UNKNOWN. Compare cold and warm queries, construction amortization, p50/p95/p99 latency, candidate-list sizes and memory. Use identical geometry and query sets across index baselines. No benchmark results are asserted in this paper.

### 15.1 Falsifiable hypotheses

- H-VBI-01: Conservative certification with fallback preserves membership semantics relative to the declared reference evaluator.
- H-VBI-02: For some spatially heterogeneous workloads, adaptive partitioning reduces memory at comparable query cost relative to a uniform grid.
- H-VBI-03: For sufficiently repeated queries over complex passage unions, indexing reduces amortized computation cost relative to direct evaluation.
- H-VBI-04: Local recertification can reduce update cost relative to rebuilding without introducing stale decisions.
- H-VBI-05: Residual- and workload-aware method selection can improve the resource/accuracy trade-off relative to fixed policies.

The first hypothesis is supported by a conditional mathematical argument; implementation conformance remains to be tested. The others are empirical and may fail for particular distributions, dimensions or budgets.

## 16. Related methods and contribution boundaries

Uniform grids, spatial hashing, quadtrees, octrees, bounding-volume hierarchies, adaptive mesh refinement and interval-based geometric certification are established techniques. TCI does not claim their invention. Relevant foundational references for later review include H. Samet, *Foundations of Multidimensional and Metric Data Structures* (2006), and M. de Berg et al., *Computational Geometry: Algorithms and Applications*, third edition (2008). These are background references, not a systematic literature review or evidence of TCI performance.

The proposed contribution is the organization of these capabilities around versioned CCC-based trajectory channels, an open construction/evaluation contract, evidence-preserving hybrid qualification, and a pathway from index residuals to growing method intelligence. Novelty relative to existing adaptive spatial systems requires further comparative research.

## 17. Open research relays

Future work includes higher-dimensional indexing, anisotropic influence regions, adaptive metric selection, multi-perspective certificates, concurrent updates, compact directories for adaptive leaf lookup, and cross-domain workload transfer. Continuous trajectory qualification between sampled sections requires additional swept-region or segment constraints; individual cross-section membership is insufficient.

An important cross-domain relay is to test whether MI-SESI and AI Geometrics can share the same index and qualification interfaces while retaining their distinct domain constraints. Another is to investigate whether internal LLM state trajectories admit meaningful section coordinates and reliable metrics before applying TCC-style indexing. Neither application is assumed validated.

## 18. Repository navigation

- [TCI-002 — CCC-Based Trajectory and Channel Representation](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)
- [TCI-003 — Trajectory Alignment and Cross-section Extraction](TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md)
- [TCI-004 — Open Cross-section Computation Algorithms](TCI-004-Open-Cross-section-Computation-Algorithms.md)
- [TCI-006 — Multi-Granularity and Multi-Perspective Channels](TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md)
- [SPEC-004 — Variable-size Block Index and Boundary Evaluation](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [EX-005 — Variable-size Block Index Lab](../examples/EX-005-Variable-size-Block-Index-Lab.md)
- [EXT-007 — Discrete–Continuous Perspective Unification](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to planned repository assets are intentional and may remain unresolved until those assets are generated.

## 19. Conclusion

Variable-size Block Indexing offers a concrete way to combine discrete addressing with continuous geometric qualification. Its central principle is to certify what can be decided cheaply and return unresolved distinctions to the appropriate original computation. This preserves the distinction between evidence, geometry, index representation and domain qualification.

The proposed architecture is deliberately modest at its engineering core: adaptive blocks, conservative certificates, versioned lookup and local fallback. Its broader research opportunity is to make granularity, representation transformation and computational method selection explicit objects of learning. In TCI, the index is therefore both a potential acceleration primitive and a laboratory for discrete–continuous hybrid structural intelligence.
