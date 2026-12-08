# TCI-003 — Trajectory Alignment and Cross-section Extraction

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Version:** v0.1.0 | **Status:** Specification-first research proposal

## Abstract

Trajectory channels organize multiple process experiences into computable regions. Their construction requires a meaningful correspondence between trajectories that may differ in sampling frequency, duration, length, direction, event sequence, or logical granularity. This paper separates trajectory alignment, cross-section extraction, and cross-section construction into independently replaceable computational capabilities. It introduces a shared channel coordinate, perspective-dependent alignment contracts, geometric and event-based extraction, evidence-preserving passage records, and explicit handling of missing, ambiguous, and generated observations. The proposed architecture supports physical trajectories, abstract metric-space trajectories, and logical process sequences without assuming that all such objects admit a common Euclidean geometry. A minimal implementation and falsifiable validation program are specified. No experimental performance claims are made.

**Keywords:** trajectory alignment, cross-section extraction, CCC, structural intelligence, resampling, event alignment, differential trees, method learning, hybrid computation.

## 1. Motivation

A trajectory is an ordered sequence of CCC-based structural objects. A channel organizes multiple trajectories under a declared perspective. As established in [TCI-002](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md), position is one component of a CCC, not a replacement for its identity, context, constraints, and evidence.

A naïve cross-section algorithm takes the i-th position of every historical trajectory and treats those positions as comparable. This is valid only when the index has a shared interpretation. A vehicle sampled every second and another sampled every ten seconds do not generally reach the same process stage at index i. Two reasoning traces may reach equivalent intermediate conclusions after different numbers of steps. A market event may occur at different elapsed times in different historical episodes.

The central question is therefore not merely how to interpolate points, but how to establish a qualified correspondence between process states.

![Trajectory alignment and cross-section extraction](../figures/Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png)

*Figure 003. Conceptual architecture: heterogeneous CCC trajectories are aligned under a declared perspective, passages are extracted with provenance, and a separate construction plugin builds the section. Missing and ambiguous passages remain explicit. The figure is an architectural illustration, not an experimental result.*

## 2. Structural problem formulation

Let trajectory k be

$$T_k=(c_{k,0},\ldots,c_{k,n_k-1}),\qquad c_{k,j}=(p_{k,j},a_{k,j}).$$

Here p denotes a position in a declared coordinate or metric space when available; a denotes the remaining CCC components. The notation is a local computational projection, not a complete CCC definition.

A channel perspective P declares a shared coordinate domain U, an alignment relation, a position representation, and qualification constraints. For a simple ordered scalar coordinate, an alignment map is

$$\phi_k:D_k\rightarrow U,$$

where D_k is the native trajectory parameter domain. D_k may be time, sample order, arc length, or a process-stage parameter. More general perspectives require a relation rather than a single-valued map.

At a section coordinate u, extraction produces a set of passage candidates:

$$E_k(u;P)=\{e: e\text{ satisfies the extraction relation for }T_k,u,P\}.$$

A candidate may be absent, unique, or multiple. The section input is the provenance-preserving collection of candidates across trajectories, after the declared qualification policy. Construction subsequently maps that collection to a region or another computable section representation. Extraction does not itself establish membership of a new query position.

## 3. Three independent plugin families

| Family | Input | Output | Responsibility |
|---|---|---|---|
| Alignment | trajectories, perspective, reference | alignment artifact | establish comparable process coordinates |
| Extraction | trajectory, alignment, section request | passage candidates and diagnostics | locate relevant states or intersections |
| Construction | qualified passages, configuration | cross-section model | construct and evaluate the section |

This separation allows one alignment method to serve several geometric algorithms and one construction method to accept several extraction strategies. It also allows a failed alignment to be investigated without silently changing the geometry.

Construction and evaluation remain paired under the TCC contract described in [TCI-004](TCI-004-Open-Cross-section-Computation-Algorithms.md). Alignment and extraction are upstream dependencies. All artifacts carry perspective and version identifiers.

## 4. Shared channel coordinate perspectives

| Coordinate | Appropriate use | Principal limitation |
|---|---|---|
| Absolute time | synchronized observations | clock and timezone consistency |
| Elapsed time | repeated episodes with comparable timing | different rates of progress |
| Normalized progress | comparable start/end processes | may hide dwell times and unequal stages |
| Arc length | spatial paths | ignores temporal and semantic differences |
| Reference spatial station | corridors and route-like processes | loops and multiple intersections |
| Event anchor | milestone-driven processes | missing or repeated events |
| Logical stage | proofs, workflows, method traces | requires semantic and rule qualification |

A shared coordinate is a modeling decision, not an intrinsic property of all trajectories. Different perspectives can coexist. Their results must not be pooled without a declared transformation and qualification policy.

### 4.1 Normalized progress

For native scalar parameter s with endpoints a and b, b > a,

$$u=(s-a)/(b-a).$$

This gives a common interval [0,1], but assumes comparable relative progress. A process with a long waiting phase may align poorly with one that progresses steadily. Zero-duration trajectories require a separate policy rather than division by zero.

### 4.2 Arc length

For a Euclidean polyline, define cumulative length

$$\ell_j=\sum_{h=1}^{j}\|p_h-p_{h-1}\|.$$

Normalized arc length is u_j = ell_j / ell_last when total length is positive. Duplicate positions produce repeated coordinates; time and event information must remain available to distinguish dwell states. Arc length in an encoded space is meaningful only to the extent that the metric is qualified for the task.

## 5. Alignment algorithms and capability boundaries

The MVP supports identity alignment, elapsed-time alignment, normalized progress, and piecewise linear anchor alignment. Additional plugins may implement dynamic time warping (DTW), constrained sequence matching, or reference projection.

For ordered corresponding anchors (s_i,u_i), piecewise linear alignment between adjacent anchors is

$$\phi(s)=u_i+\frac{s-s_i}{s_{i+1}-s_i}(u_{i+1}-u_i).$$

Strictly increasing native anchors are required for this formula. Nondecreasing target anchors permit plateaus, whose inverse may be an interval. Missing anchors, inconsistent order, and conflicting anchor identities are explicit diagnostics. Extrapolation is disabled by default.

DTW can align sequences with variable local rates by minimizing cumulative matching cost under path constraints. It is a candidate baseline, not a universal solution. A low matching cost does not establish semantic equivalence. Unconstrained matching can align incompatible events or conceal meaningful deviations. A standard full dynamic-programming implementation uses O(nm) time for sequences of lengths n and m; memory and runtime depend on implementation and constraints.

For online decision systems, alignment must use only information available at the decision time. Full-episode normalization and retrospective warping may be valid for historical analysis but can leak future information into predictive evaluation.

## 6. Parameter-based cross-section extraction

Given aligned coordinates u_j and u_{j+1} with u_j < u < u_{j+1}, a piecewise linear position estimate is

$$\alpha=\frac{u-u_j}{u_{j+1}-u_j},\qquad p(u)=(1-\alpha)p_j+\alpha p_{j+1}.$$

This formula requires compatible Euclidean coordinates or an explicitly supported interpolation operation. It does not imply that every CCC component is interpolable. Categorical state, subject identity, event labels, and logical truth must follow component-specific rules. Unknown values remain unknown.

Exact sample matches preserve the observed record. Interpolated positions are derived estimates under a declared segment model. Repeated aligned coordinates require an explicit policy: retain all candidates, select a qualified event, or report ambiguity. The default is to preserve candidates rather than silently average incompatible states.

## 7. Geometric cross-section extraction

For a differentiable reference curve gamma(u) in Euclidean d-space with nonzero tangent, define

$$t(u)=\frac{\gamma'(u)}{\|\gamma'(u)\|},\qquad H(u)=\{x:(x-\gamma(u))\cdot t(u)=0\}.$$

H(u) is the normal hyperplane at the reference station. It is a line in two dimensions and a plane in three dimensions. For a polyline reference, tangent estimation at vertices requires a declared convention; a cusp or zero-length segment may require an alternative perspective.

For a historical segment from a to b, define signed offsets

$$f_a=(a-\gamma(u))\cdot t(u),\qquad f_b=(b-\gamma(u))\cdot t(u).$$

When the denominator is nonzero, the intersection parameter is

$$\lambda=\frac{f_a}{f_a-f_b},\qquad q=a+\lambda(b-a).$$

Accept the segment intersection when lambda lies in [0,1], subject to numerical tolerance and qualification. If both offsets are approximately zero, the segment may lie in the section; report an interval or ambiguous intersection rather than inventing a unique point. If only one endpoint lies on the section, retain that endpoint and deduplicate adjacent segment hits by source identity.

An infinite hyperplane may intersect unrelated parts of a looping trajectory. Local station windows, direction constraints, event anchors, and maximum transverse distance can restrict the extraction. These restrictions are part of the perspective, not universal geometric truths.

### 7.1 Local section coordinates

Let B be an orthonormal basis matrix for the hyperplane tangent space, with B^T t = 0. The section coordinate of q is

$$z=B^T(q-\gamma(u)).$$

For an exact intersection, q = gamma(u) + Bz. The basis identifier and orientation must be stored; coordinates from different sections cannot be compared directly without a declared frame transformation. Basis orientation continuity matters when constructing a sequence of sections. In high-dimensional or non-Euclidean spaces, a suitable local chart or alternative extraction method is required.

## 8. Multiple crossings, missing passages, and ambiguity

A trajectory may cross a section more than once, touch it tangentially, lie partly in it, or never reach it. These cases are structurally different.

| Extraction status | Interpretation | Default treatment |
|---|---|---|
| UNIQUE | one candidate under the extraction rule | qualify candidate |
| MULTIPLE | several candidates | preserve and resolve using context |
| INTERVAL | non-unique continuous intersection | retain interval or defer |
| MISSING | no candidate in supported domain | do not fabricate a passage |
| INVALID | incompatible frame or invalid input | reject input and report reason |

These are extraction statuses, not geometric membership results. A missing passage is not evidence that a query is outside a channel. Multiple passages from one trajectory must not automatically count as independent historical support. A downstream aggregation policy should account for trajectory identity and correlated evidence.

## 9. Event and logical-stage extraction

Some trajectories have no defensible Euclidean position. A workflow may be aligned by completion of a prerequisite, a proof by establishment of a proposition, or a discovery process by acquisition of a specified evidence class.

A logical section is then a set of states satisfying a declared stage predicate or equivalence relation. For example, two valid solution traces can reach the same intermediate invariant through different operations. The alignment identifies the invariant, while the extraction returns the associated CCC states and evidence. It need not interpolate between logical truth values.

An embedding may assist candidate localization, but rule checks or domain verification determine qualification. Semantic similarity is not proof of logical equivalence. This provides a bridge to [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) without assuming that LLM hidden states implement the proposed representation.

## 10. Passage provenance and qualification

A passage is an addressable derived or observed structural record. Its origin and qualification are independent dimensions.

```yaml
passage_id: passage-A-050
trajectory_id: trajectory-A
trajectory_version: 1
perspective_id: normalized-time-v1
alignment_version: 1
section_coordinate: 0.5
position: [5.0, 2.0]
origin: derived
source_ccc_refs: [A0, A1]
extraction_method: piecewise-linear-v1
interpolation_fraction: 0.5
qualification_status: pending
uncertainty: null
```

Observed means a directly recorded source state. Derived means computed from source evidence under a declared transformation. Generated means a candidate introduced by a generative or hypothetical process rather than a recorded crossing. Qualification records whether the candidate meets the specified use conditions; it does not change its origin. A qualified generated candidate remains generated.

The example schema is illustrative; normative fields are to be reconciled with [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md), [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md), and [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md).

## 11. Worked numerical example

Consider two planar trajectories with unequal sample counts and time scales.

| Trajectory | Native time | Position |
|---|---:|---|
| A | 0 | (0,0) |
| A | 10 | (10,4) |
| B | 0 | (0,1) |
| B | 4 | (3,1) |
| B | 8 | (7,3) |
| B | 12 | (10,5) |

At normalized elapsed time u = 0.5, A is evaluated at time 5 and B at time 6. Linear interpolation gives A = (5,2) and B = (5,2). Both are derived passages; their coincident positions do not imply identical histories or independent evidence.

At the geometric station x = 7, A intersects at (7,2.8), while B has an observed sample at (7,3). The transverse coordinates relative to reference point (7,0) and basis (0,1) are 2.8 and 3.0. These may serve as inputs to a one-dimensional section construction plugin.

The two perspectives answer different questions: comparable relative elapsed time versus comparable spatial station. Neither is universally superior. A channel built from one perspective must not silently be evaluated using the other.

For a looping example, a polyline (0,0), (8,1), (2,2), (9,3) intersects x = 5 three times, at transverse positions 0.625, 1.5, and approximately 2.429. Direction filtering can distinguish forward from reverse crossings but still leaves two forward candidates. Event or station-window evidence may be necessary.

All examples are synthetic calculations, not empirical validation.

## 12. Multi-granularity and discrete–continuous computation

Discrete samples may be interpolated into local continuous segments, intersected with continuous section geometry, and returned as discrete passage records. Those records may subsequently support continuous region construction and discrete block indexing.

A differential tree can organize coarse alignment intervals and refine only where local variation, uncertainty, or qualification residual warrants additional computation. Candidate refinement triggers include excessive sample gaps, curvature, anchor mismatch, ambiguous intersections, and changes in downstream membership decisions.

Refinement must distinguish additional computation from additional evidence. Subdividing an interpolated segment does not create new observations. A smaller numerical step cannot resolve uncertainty caused by missing measurements without additional assumptions or data.

This is a concrete instance of the hybrid perspective framework developed in [TCI-011](TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md).

## 13. Residuals and uncertainty

Alignment residuals describe disagreement under an alignment model. Extraction residuals describe uncertainty or inconsistency in locating a passage. Section membership residuals describe a query relative to a constructed region. These quantities have different meanings and must not be conflated.

Potential diagnostics include anchor mismatch, temporal displacement, transverse projection error, sample gap, frame transformation error, and semantic constraint violations. Numeric residuals carry units and method identifiers. A categorical violation need not be converted into a scalar score.

If a physical trajectory is twice differentiable and its acceleration norm is bounded by M over a time interval of length h, linear interpolation has a position error bound of M h^2 / 8. This conditional bound does not apply without the smoothness and acceleration assumptions, nor does it establish logical-stage accuracy. Unknown uncertainty should be recorded explicitly rather than assigned zero.

Downstream qualification may use conservative uncertainty margins or defer boundary cases. Such margins are policy decisions, not automatically validated channel expansions.

## 14. Proposed computational contract

```text
align(trajectory, reference, perspective, configuration)
    -> AlignmentArtifact

extract(trajectory, alignment_artifact, section_request)
    -> ExtractionResult

build(qualified_passages, construction_configuration)
    -> CrossSection

evaluate(cross_section, position)
    -> EvaluationResult
```

The alignment artifact records coordinate semantics, supported domain, reference identity, source versions, algorithm version, and diagnostics. The extraction result contains zero or more candidates, status, provenance, and unresolved constraints. Construction and evaluation use a compatible section frame and perspective.

```text
for trajectory in bundle:
    alignment = align(trajectory, reference, perspective, config)
    if alignment is invalid:
        record diagnostic; continue
    result = extract(trajectory, alignment, section_request)
    retain result and all candidate provenance
    apply declared passage qualification policy
if qualified support is insufficient:
    return unresolved section with diagnostics
return construction_plugin.build(qualified_passages, config)
```

Insufficient support must not be interpreted as an empty region unless the domain contract explicitly establishes that interpretation. A failed extraction is not a negative membership observation.

## 15. Incremental evolution and method learning

New trajectories can be aligned and extracted against an existing reference version. A reference change, coordinate transformation change, or anchor revision may invalidate prior passage artifacts. Dependency tracking enables selective recomputation and rollback rather than silent mutation.

Residual-driven method learning can compare alignment plugins by held-out correspondence accuracy, ambiguity rate, downstream qualification quality, and cost. Candidate changes may include a new anchor, a revised metric, a local refinement, or a perspective branch. A candidate method is not promoted solely because it reduces its own training residual.

The learning loop is: observe residual; localize its source; propose a method delta; evaluate on independent evidence; qualify or reject; version the resulting artifact. MVP method selection is manual. Automated selection and learning are research extensions, connected to [TCI-010](TCI-010-Channel-Based-Growing-Method-Intelligence.md) and [EXT-003](../extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md).

## 16. Complexity and implementation considerations

For a monotone aligned coordinate sequence of n samples, binary search locates a bracketing interval in O(log n) time after alignment, followed by O(d) Euclidean interpolation. A sorted sequence of m section requests can be processed by a joint scan in O(n+m) coordinate comparisons, plus position computation. A direct geometric intersection scan costs O(nd) per section. Spatial or station indexes may reduce candidate counts, with construction and memory costs that must be measured.

These bounds describe specified elementary algorithms, not measured TCI performance. Nonmonotone coordinates, repeated events, and multiple intersections require additional processing. High-dimensional geometry may limit the usefulness of spatial indexing.

Numerical tolerances must be scale-aware, documented, and tested near endpoints and degenerate segments. Units, coordinate reference systems, and metric versions must be compatible before any distance or intersection computation.

## 17. Cross-domain application perspectives

| Domain | Candidate alignment | Qualification concern |
|---|---|---|
| Robotics and industrial processes | time, station, task milestone | physical constraints and sensor uncertainty |
| MI-SESI | elapsed event time, market event anchor | causal availability, regime changes, leakage |
| AI Geometrics | spatial station, observation event | coordinate systems, evidence quality |
| Engineering and business workflows | stage, prerequisite, state transition | feasibility and domain rules |
| Logical reasoning and AI coding | invariant, test milestone, dependency state | semantic validity and independent verification |

These are proposed mappings, not demonstrated domain deployments. A common interface does not imply that the same alignment algorithm is suitable for all domains.

## 18. MVP and validation roadmap

The initial implementation should support synthetic two-dimensional polylines, monotone scalar alignment, piecewise linear extraction, reference-line intersections, passage provenance, and explicit missing/multiple statuses. Event-based extraction may be represented by a small deterministic milestone example. General manifold geometry, learned alignment, and LLM activation analysis remain future work.

| Test | Expected check |
|---|---|
| Identical sampling | identity alignment preserves observations |
| Unequal sampling | recover known synthetic correspondences |
| Unequal durations | compare normalized time and event anchors |
| Looping path | retain all distinct crossings |
| Tangency and coplanarity | avoid fabricated unique intersections |
| Missing support | preserve missing status |
| Duplicate samples | avoid division by zero and duplicate evidence |
| Frame mismatch | reject incompatible coordinates |
| Online replay | exclude future observations from alignment |
| Reference revision | invalidate dependent artifacts reproducibly |

Compare index matching, elapsed-time interpolation, normalized progress, anchor alignment, and a constrained DTW baseline where appropriate. Use synthetic ground truth and held-out real data when available. Split by trajectory or episode, not randomly by correlated points. Report correspondence error, extraction position error, ambiguity and missing rates, false correspondence rate, downstream false acceptance/rejection, runtime, and memory. Report uncertainty coverage only when a calibrated uncertainty model exists.

Hypothesis A: qualified alignment improves downstream section decisions relative to naïve index matching when sampling differs. Hypothesis B: event anchors improve correspondence for processes with variable stage durations. Hypothesis C: adaptive refinement reduces computation at a specified error tolerance. Each can fail under particular data distributions; evaluation must report those failures.

See [EX-006](../examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md) and [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 19. Related work and contribution boundaries

Trajectory resampling, curve intersection, dynamic time warping, spatial reference systems, event sequence matching, and adaptive discretization are established areas. TCI does not claim their invention. Relevant starting points include Sakoe and Chiba (1978), *Dynamic programming algorithm optimization for spoken word recognition*, IEEE Transactions on Acoustics, Speech, and Signal Processing, and Alt and Godau (1995), *Computing the Fréchet distance between two polygonal curves*, International Journal of Computational Geometry & Applications. These are background references, not evidence of TCI performance. A systematic literature comparison remains to be completed.

The proposed contribution is the integration of independently replaceable alignment and extraction capabilities into a CCC-based channel architecture with provenance, perspective control, qualification, residual-driven evolution, and method-learning interfaces. Its comparative value remains an empirical research question.

## 20. Open research relays

Open questions include how to align branching rather than linear processes; how to establish logical-stage equivalence across different methods; how to propagate correlated uncertainty through channel construction; how to choose reference curves without circular validation; how to detect perspective distortion; and how to learn alignment methods without sacrificing evidence integrity. Multi-perspective alignment may preserve competing interpretations rather than force a single correspondence.

## 21. Conclusion

A trajectory channel cannot be more trustworthy than the correspondence and evidence on which its sections are built. Alignment establishes comparable process coordinates; extraction identifies candidate passages; construction organizes qualified passages into computable regions. Keeping these responsibilities separate creates a small, extensible computational foundation for channel localization, selection, switching, and growing method intelligence.

The key principle is to align process meaning before aggregating positions, preserve uncertainty before constructing experience regions, and retain the original evidence before learning new methods.

---

**Research status:** Proposed architecture and analytical examples. Implementation, benchmarking, and systematic related-work review remain open.  
**Previous:** [TCI-002 — CCC-Based Trajectory and Channel Representation](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)  
**Next:** [TCI-004 — Open Cross-section Computation Algorithms](TCI-004-Open-Cross-section-Computation-Algorithms.md)
