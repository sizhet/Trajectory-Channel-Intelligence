# TCI-004 — Open Cross-section Computation Algorithms

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

Version: v0.1.0 | Status: Specification-first research proposal

## Abstract

This paper develops the minimal geometric computing kernel of Trajectory Channel Intelligence (TCI). Given aligned passages extracted from a bundle of CCC-based trajectories, a cross-section plugin constructs a region and evaluates whether a candidate position belongs to it. Three baseline algorithms are specified: centroid-radius construction, observed passage union, and convex channel construction. An open fourth family accommodates alternative algorithms, indexing strategies and incremental evolution. The central architectural proposition is to preserve construction and evaluation as a coherent, versioned method while separating alignment, evidence qualification and domain decisions. Discrete observations, continuous regions and discrete spatial indexes are complementary computational perspectives. The proposed algorithms are mathematically grounded baselines; their comparative engineering performance and broader intelligence claims remain to be tested.

**Keywords:** trajectory channel, CCC, cross-section computation, passage union, convex hull, spatial indexing, structural intelligence, method learning.

## 1. Research question and scope

A trajectory is an ordered sequence of CCC objects, each potentially carrying a position component alongside identity, context, constraints and evidence. A bundle collects trajectories under a declared grouping criterion. A channel is a computational representation of the admissible or hypothesized region associated with that bundle under a specified perspective. Historical presence alone does not establish admissibility.

The original problem asks whether a candidate position at a given channel section belongs to the constructed cross-section. Two operations must cooperate: construction of the section from historical passages, and evaluation of a candidate against that section. Their joint encapsulation prevents an evaluator from silently applying a different metric, margin or boundary convention from the builder.

Alignment and extraction are upstream operations (TCI-003). The present paper assumes a qualified coordinate contract, not identical sample indices. Downstream selection, switching and domain authorization are outside the geometric kernel.

![Three cross-section construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

*Figure 4. Three baseline constructions over a common set of passage points: centroid-radius enclosure, local passage union, and convex enclosure. The generated regions are model hypotheses, not additional historical observations.*

## 2. Mathematical and evidence contract

Let $u$ denote a shared channel coordinate and $P_u=(p_1,\ldots,p_m)$ a finite collection of eligible passage positions in a section coordinate space $E_u\subseteq\mathbb R^d$. The coordinate frame, units, metric, alignment version and section identifier must be declared. For a geometric hyperplane section, use intrinsic coordinates or a consistent ambient-space representation. For a logical-stage section, a Euclidean encoding is an optional hypothesis, not a prerequisite for logical validity.

The MVP uses Euclidean distance. Weighted metrics require a declared positive-definite metric matrix or a validated coordinate transformation. Changing the metric changes the region and invalidates dependent indexes.

A builder returns a representation of $S_u\subseteq E_u$. Its geometric predicate is

$$Q_u(x)=\mathbf 1[x\in S_u].$$

Closed boundaries are included by default. A numerical tolerance must be recorded separately from a modeling margin. Invalid inputs, absent evidence and unresolved numerical uncertainty must not be silently converted to geometric No. The API may return UNKNOWN or INVALID before a Boolean predicate is available.

Passage provenance distinguishes observed samples, derived intersections/interpolations, and generated candidates. Qualification is an independent state: any provenance class may be accepted, rejected or pending for a particular use. Generated candidates must not be counted as independent historical observations.

## 3. Algorithm 11 — Centroid-Radius Cross-section

### 3.1 Construction

For nonempty $P_u$, define

$$c=\frac1m\sum_{j=1}^m p_j,\qquad R=\max_j\|p_j-c\|_2.$$

With a nonnegative extension margin $s$, construct

$$S_{11}=\{x:\|x-c\|_2\le R+s\}.$$

This is a centroid-centered enclosing ball, not necessarily the minimum enclosing ball. In two dimensions it is a disk, not merely its circumference. Every input passage is contained, subject to numerical accuracy. The margin is a model parameter, not evidence of safety.

### 3.2 Evaluation

Compute $\delta_{11}(x)=\|x-c\|_2-(R+s)$. A nonpositive value gives Yes; a positive value gives No. This residual is the signed radial distance to the spherical boundary (for a nondegenerate ball). It is not a probability.

```text
build(P, s):
    require nonempty finite P and finite s >= 0
    c = mean(P)
    R = max(distance(p, c) for p in P)
    return {c, R, s, evidence_refs, metric_version}

evaluate(model, x):
    delta = distance(x, model.c) - (model.R + model.s)
    return geometric_result(delta <= 0, delta)
```

### 3.3 Cost and limitations

Construction takes O(md) arithmetic operations and evaluation O(d). The geometric model requires O(d) storage, excluding provenance. A running sum supports centroid updates, but moving the centroid can change the farthest point; exact radius updates may require revisiting the passages. A stale radius must not be presented as exact.

The method is useful as a low-cost outer localization bound. It can fill unsupported gaps, erase disconnected structure and be sensitive to outliers or uneven sampling. A single passage yields radius zero before margin extension. Robust alternatives (quantile radius, trimmed centers, clustering) require different coverage contracts and should be separate plugins.

## 4. Algorithm 12 — Observed Passage Union

### 4.1 Construction

Associate each eligible passage with a nonnegative local influence radius $r_j$:

$$B_j=\{x:\|x-p_j\|_2\le r_j\},\qquad S_{12}=\bigcup_{j=1}^m B_j.$$

The Boolean OR combines continuous local regions. The simplest configuration uses a common radius; later methods may derive radii from sampling resolution, measurement uncertainty or independently qualified domain constraints. Radius selection is a method-learning target, not a license to expand regions without evidence.

Unlike a global ball, this representation can retain disconnected components, concavities and gaps. Whether it actually preserves a meaningful gap depends on the observations and radii. A local ball is a generalization from a passage, not a record that all its positions were traversed.

### 4.2 Evaluation

$$Q_{12}(x)=\bigvee_j[\|x-p_j\|_2\le r_j],\qquad \delta_{12}(x)=\min_j(\|x-p_j\|_2-r_j).$$

The sign of the residual determines membership. Outside the union it equals the distance to the union; inside overlapping balls its magnitude need not equal the distance to the union boundary. Residual semantics must therefore be identified by plugin and version.

```text
build(P, radii):
    validate coordinates and one nonnegative radius per passage
    return {balls: zip(P, radii), evidence_refs, metric_version}

evaluate(model, x):
    delta = min(distance(x, p) - r for (p, r) in model.balls)
    return geometric_result(delta <= 0, delta)
```

An early exit on the first covering ball is valid for Boolean membership, but not necessarily for the minimum residual or complete support enumeration. A naive query costs O(md); storage is O(md). Spatial indexing may reduce candidate checks, but performance depends on dimension, overlap and distribution.

### 4.3 Incremental evolution

A new eligible passage can add a local region without recomputing all centers. Removing evidence requires tracking which balls and indexed cells depend on it. Overlapping contributions must not be removed merely because one supporting passage is revoked. Local growth is a candidate delta subject to qualification; persistent outliers may suggest a new channel rather than unconditional expansion.

## 5. Variable-size Block Index acceleration

The original passage-union proposal combines local continuous influence regions with discrete spatial addressing. Let a block $A$ be an axis-aligned cell. A conservative classifier is:

- Interior: prove $A\subseteq S$.
- Exterior: prove $A\cap S=\varnothing$.
- Boundary/undetermined: neither proof is available.

For a ball, the minimum distance from its center to a box is obtained by clamping each coordinate to the box. The maximum distance is obtained by selecting the farther endpoint in each coordinate. If the maximum is at most the radius, the entire block is covered. If the minimum exceeds the radius, the ball is disjoint. For a union, coverage by one ball is a sufficient interior certificate, while disjointness from every ball is a sufficient exterior certificate. Multiple balls may jointly cover a block even when no individual ball does; conservative classification leaves such blocks unresolved.

```text
query(x):
    locate cell under declared addressing scheme
    if certified interior: return YES
    if certified exterior: return NO
    otherwise: evaluate exact geometry using complete local candidates
```

An absent hash key is not automatically an exterior certificate unless the index contract guarantees complete coverage of the indexed domain. Outside the index domain, use an exact fallback or return an explicit unsupported status. Fixed-resolution hashing can provide expected constant-time lookup under standard assumptions; adaptive block addressing may require multiple levels or a separate locator. No universal one-lookup guarantee is claimed.

Interior/exterior certificates can answer membership without computing a residual. If the caller requires a numeric residual or full supporting evidence, the plugin must compute it or mark it unavailable. Index refinement should be driven by query cost, memory budget and unresolved boundary workload. Exact membership must be invariant under refinement when certificates and fallbacks are sound.

See TCI-005 and SPEC-004 for the detailed indexing architecture.

## 6. Algorithm 13 — Convex Channel Construction

### 6.1 Direct convex perspective

Given nonempty passages, define

$$H=\mathrm{conv}(P_u)=\left\lbrace\sum_j\lambda_jp_j:\lambda_j\ge0,\ \sum_j\lambda_j=1\right\rbrace.$$

$$H=\mathrm{conv}(P_u)=\left\\{\sum_j\lambda_jp_j:\lambda_j\ge0,\ \sum_j\lambda_j=1\right\\}.$$


$$H=\mathrm{conv}(P_u)=\left\{\sum_j\lambda_jp_j:\lambda_j\ge0,\ \sum_j\lambda_j=1\right\}.$$

A nonnegative Euclidean extension margin $s$ gives the Minkowski sum $S_{13}=H\oplus B(0,s)$. Equivalently, membership is $\mathrm{dist}(x,H)\le s$. At zero margin the region is exactly the convex hull, possibly lower-dimensional.

In two dimensions, a full-dimensional hull can be built by a standard sorting-based algorithm in O(m log m) time; membership can use oriented edge tests in O(h), where h is the number of hull vertices. Degenerate point and segment hulls require explicit handling. In higher dimensions, hull complexity can grow rapidly; convex feasibility or distance minimization may be preferable. Numerical tolerances and solver termination must be recorded.

### 6.2 Generated passage perspective

The original bottom-up proposal constructs intermediate passages between known points, then reuses Algorithm 12 and its index. A general form samples convex combinations of input passages, including interior combinations rather than only edges. Let $G$ be the resulting finite set. With radius $\rho$ define $U=\bigcup_{g\in G}B(g,\rho)$.

If $G\subseteq H$, then $U\subseteq H\oplus B(0,\rho)$. If every point of H lies within $\rho$ of some g, then $H\subseteq U$. These are distinct guarantees. Finite positive-radius balls generally do not reproduce the exact hull boundary. If exact hull membership is required, clip the union by H or use an exact hull predicate as fallback. Clipping alone does not fill missing interior coverage.

For a known sampling covering radius $\epsilon$, choosing $\rho\ge\epsilon$ guarantees coverage of H, with possible exterior extension. Without a covering certificate, dense-looking samples do not prove coverage. Generated samples retain their parent evidence and generation method; they are not new observations.

### 6.3 Capability boundary

Convexification assumes that intermediate combinations are meaningful for the task. This is not generally true for obstacle-constrained motion, disconnected regimes, categorical logical states or nonconvex feasible sets. Convexity is a selectable modeling hypothesis. A domain qualification layer must reject invalid interpolations independently of geometric membership.

## 7. Algorithm 14 — Open and Growing Plugin Family

The three algorithms are baselines, not a closed taxonomy. Future plugins may use ellipsoids, density level sets, alpha shapes, implicit surfaces, mixtures, learned classifiers or domain-specific predicates. Each must declare its geometry, evidence assumptions, failure modes, supported dimensions, metric and update semantics. A learned classifier is not automatically a certified geometric oracle.

The registry separates a method identity from a particular configured instance. A plugin version, configuration hash and evidence snapshot identify a reproducible model. Replacement is allowed only after compatibility and qualification checks. Index implementations may be internal to a plugin or shared through a contract that preserves its predicate.

## 8. Unified computational interface

```text
build(passages, configuration) -> CrossSection
 evaluate(cross_section, position) -> EvaluationResult
update(cross_section, qualified_delta) -> UpdatedCrossSection  # optional
```

The builder and evaluator form one semantic contract. An evaluator must reject incompatible coordinate frames, metrics and versions. A suggested result record is:

```yaml
section_id: section-017
plugin_id: passage-union
plugin_version: '0.1.0'
model_version: 3
geometric_membership: YES
status: OK
residual:
  value: -0.2
  units: section_units
  semantics: minimum_ball_radial_residual
boundary_status: exact_evaluation
supporting_refs: [passage-04]
domain_qualification: NOT_EVALUATED
confidence: null
```

Confidence is optional and requires a defined calibration target. An exact geometric answer is not necessarily a reliable domain prediction. Evidence references may be partial if explicitly declared. A plugin should expose whether it supports exact residuals, approximate membership, incremental updates, and rollback. See SPEC-003 and SPEC-005.

## 9. Worked synthetic comparison

Consider three aligned two-dimensional passages $(0,0),(4,0),(0,4)$. Use zero global and convex margin, and local radii 0.75 for the union. The centroid is $(4/3,4/3)$ and the maximum radius is $\sqrt{80}/3\approx2.9814$. The convex hull is the triangle $x\ge0,y\ge0,x+y\le4$.

| Candidate | Centroid-radius | Passage union | Convex hull | Interpretation |
|---|---|---|---|---|
| (0,0) | Yes | Yes | Yes | Observed passage |
| (1,1) | Yes | No | Yes | Convex interior without local support |
| (2,2) | Yes | No | Yes | Hull boundary, unsupported by local balls |
| (3,3) | Yes | No | No | Global enclosure includes exterior of hull |
| (-0.5,0) | Yes | Yes | No | Local influence extends outside hull |
| (5,5) | No | No | No | Outside all three models |

These are analytically derived synthetic outcomes, not benchmark measurements. They demonstrate that the three models answer different region-membership questions. No one algorithm dominates without a target definition of admissibility. In particular, disagreement is not automatically an error; it is an opportunity to inspect modeling assumptions.

## 10. Discrete–continuous hybrid computation

The passage union makes the complementary perspectives explicit:

1. Discrete CCC passages preserve identity and evidence.
2. Continuous local regions generalize around passages.
3. Boolean composition builds a region.
4. Discrete blocks provide addressable certificates.
5. Continuous local evaluation resolves uncertain boundaries.
6. Discrete residual records support method and structure evolution.

The conversion is not necessarily lossless. Quantization, interpolation and metric encoding introduce distinct residuals. Preserve source references and avoid replacing the CCC object with its position vector. A differential tree may organize refinement by geometric uncertainty or by task-relevant distinctions, provided each refinement rule has a declared semantic contract.

## 11. From local sections to channel qualification

A channel is a family of sections indexed by a shared coordinate u, together with alignment, transition and evidence metadata. Membership at finitely many sampled sections does not prove continuous containment between them. For example, a trajectory can leave a region and return between samples. Continuous containment requires additional assumptions, segment checks, swept-region evaluation or certified bounds.

A geometric Yes is a candidate qualification signal, not a claim of safety, causality, legality or profitability. A geometric No may reveal novelty, alignment failure or an inappropriate model rather than an invalid trajectory. Downstream domain checks and transition constraints remain independent. Two-Ways CCC may organize forward candidate evaluation and reverse search for conditions or methods, but a geometric inverse query does not itself establish reachability.

## 12. Residual-driven evolution and method learning

Record geometric residuals together with alignment residuals, evidence uncertainty, domain outcomes and plugin versions. Do not directly compare residual magnitudes across incompatible metrics or semantics. A qualified counterexample may motivate a local radius change, alternative plugin, channel split, new perspective or rollback.

A minimal evolution loop is: observe; localize; evaluate; identify residual; propose delta; independently qualify; commit or reject; retain lineage. The MVP may use manual method selection. Future method intelligence can learn which construction works for which evidence distribution, task and resource budget. The learning target is not merely a parameter but the selection, configuration, composition and evolution of methods.

A CDE-compatible implementation should preserve reversible deltas and reproducible snapshots. The old model remains addressable until dependent evaluations and indexes are invalidated or rebuilt. See TCI-008, TCI-010 and EXT-003.

## 13. Validation plan

The proposed MVP implements all three predicates with exact or documented numerical semantics, a brute-force reference for passage union, and a conservative indexed evaluator. The following cases are required before performance claims:

| Test | Expected property |
|---|---|
| Empty or nonfinite input | Explicit invalid/insufficient-evidence result |
| Single point and duplicate points | Defined degenerate geometry; provenance preserved |
| Collinear points | Lower-dimensional hull handled correctly |
| Boundary and near-boundary points | Consistent tolerance and closed-boundary convention |
| Disconnected clusters and holes | No unjustified claim of convexity or coverage |
| Jointly covered blocks | Conservative fallback remains correct |
| Index domain edge and absent key | No unsupported exterior decision |
| Evidence removal and update | Agreement with full rebuild under same configuration |
| Coordinate or metric mismatch | Explicit rejection or qualified conversion |
| Unaligned and ambiguous passages | Upstream qualification respected |

Measure false acceptance and rejection against an independently defined target region or domain oracle, not merely agreement with training points. Separately measure implementation correctness against the mathematical predicate. Report construction time, query latency distribution, memory, update cost, index fallback rate and evidence coverage. Compare across dimensions, sample densities, overlap, outlier rates and query distributions. Use held-out trajectories rather than randomly splitting correlated points when evaluating generalization. Record seeds, configuration and hardware. No measured speedup or accuracy improvement is asserted in this release.

## 14. Related mathematical foundations and contribution boundary

Centroids, enclosing balls, unions of balls, convex hulls, Minkowski sums, spatial hashing and adaptive spatial subdivision are established mathematical and engineering techniques. TCI does not claim their invention. The proposed research contribution is their integration into a CCC-based, evidence-preserving, open and evolvable channel computation architecture, with explicit method selection and discrete–continuous perspective conversion. A systematic related-work review and comparative implementation are future tasks.

Useful established starting points for that review include computational geometry texts on convex hulls and spatial search, literature on adaptive meshes and quadtrees, and work on geometric set approximation. The research registry should distinguish known mathematical properties, proposed architectural contracts and empirical hypotheses.

## 15. Repository navigation and open relays

- [TCI-002 — Representation](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)
- [TCI-003 — Alignment and extraction](TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md)
- [TCI-005 — Variable-size Block Index](TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md)
- [SPEC-003 — Plugin interface](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [EX-001 — Centroid-radius lab](../examples/EX-001-Centroid-Radius-Channel-Lab.md)
- [EX-002 — Passage union lab](../examples/EX-002-Observed-Passage-Union-Lab.md)
- [EX-003 — Convex construction lab](../examples/EX-003-Convex-Channel-Construction-Lab.md)
- [EXT-007 — Perspective unification](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Open relays include certified convex sampling, adaptive influence-radius selection, high-dimensional indexing, non-Euclidean metrics, continuous channel containment, and controlled comparisons of method selection. These are optional research directions rather than dependencies of the minimal kernel.

## 16. Conclusion

The minimal TCI kernel transforms discrete passage evidence into a computable cross-section and returns a qualified geometric membership result. Centroid-radius construction supplies a simple enclosure; passage union supports local and potentially nonconvex organization; convex construction provides an explicit interpolation hypothesis. Their shared plugin contract enables comparison, replacement and incremental growth without confusing geometry with domain validity. The broader research opportunity is to make the construction and use of channels themselves objects of method learning, while retaining the original evidence and the ability to challenge every generalization.
