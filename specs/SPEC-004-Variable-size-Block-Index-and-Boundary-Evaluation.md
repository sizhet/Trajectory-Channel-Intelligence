# SPEC-004 — Variable-size Block Index and Boundary Evaluation

**Project:** Trajectory Channel Intelligence (TCI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and conformance testing pending  
**Dependencies:** SPEC-001, SPEC-002, SPEC-003  
**Keywords:** Variable-size Block Index, Differential Tree, conservative certification, HashMap, boundary evaluation, hybrid computation, CDE

## 1. Purpose and scope

This specification defines a reusable acceleration component for cross-section membership evaluation. Its purpose is to replace repeated expensive geometric evaluations with discrete addressing wherever a region can be conservatively certified, while preserving the native geometric evaluator for unresolved regions.

The original TCI proposal is to organize the influence regions of historical trajectory passages into variable-size blocks and to answer membership queries through a HashMap whenever possible. This specification makes the conditions for that fast path explicit. It does not claim that arbitrary adaptive spatial indexes support a single hash lookup or that indexing changes the validity of the underlying experience model.

![Variable-size Block Index and Boundary Qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

The normative words MUST, SHOULD and MAY indicate proposed requirements for a conforming implementation of this specification, not an established external standard.

## 2. Architectural separation

The cross-section plugin owns the region semantics. The index owns addressing, conservative block certificates and optional candidate filtering. The native CCC objects own the underlying evidence. Domain qualification and execution authorization remain separate.

```text
Native CCC passages -> Cross-section plugin -> Versioned region
                                                |
                                                v
                                      Block certification
                                                |
                                                v
Query -> Address resolution -> Block index -> Certified answer
                                     |          or
                                     +------> Native evaluator
                                                |
                                                v
                                  Membership + provenance + residual
```

The index MUST NOT silently substitute a different geometric region. In particular, a union of occupied grid cells is not generally equal to the union of the original passage balls. An explicitly quantized region MAY be supported as a separate versioned approximation with its own error contract.

## 3. Mathematical contract

Let S be the region defined by a particular cross-section version in a declared coordinate frame and metric. Let D be a finite indexed domain. A block B is a subset of D. Its certificate is one of:

| Certificate | Required implication |
|---|---|
| INSIDE | B is a subset of S |
| OUTSIDE | B has empty intersection with S |
| UNRESOLVED | Neither implication has been established |

The certificate applies to every point assigned to the block, not merely its center or corners. UNRESOLVED includes both actual boundary blocks and blocks for which the certifier lacks sufficient information. It does not assert that the boundary intersects the block.

For a closed region, boundary points are members. The implementation MUST use the same boundary convention as the native plugin. A missing index entry is not an OUTSIDE certificate. Outside D, the implementation MUST use the native evaluator or return an explicit indeterminate result unless a separate valid global exclusion certificate exists.

### 3.1 Conditional correctness

Suppose the address resolver assigns every indexed query x to a block containing x, all terminal certificates are sound for the active region version, and fallback evaluation obeys the native membership contract. Then every definite indexed answer agrees with native membership. The proof follows directly from the INSIDE and OUTSIDE implications; unresolved blocks use fallback. This is a conditional correctness argument, not evidence that any particular floating-point implementation satisfies the assumptions.

## 4. Block geometry and addressing

The MVP uses axis-aligned dyadic blocks in a two-dimensional Euclidean section coordinate frame. Higher dimensions are permitted by the logical interface but are not required for initial conformance.

A root has origin o, side length L > 0 and maximum depth h. At level l, side length is L / 2^l. Integer cell coordinates identify the block. The root is half-open on its upper faces. Points on internal split planes are assigned to the upper child along the corresponding axis. Points on the excluded root faces use the outside-domain policy.

Certification SHOULD use the closure of the half-open block, which is conservative for the actual assigned points. Root and child calculations MUST use a documented rounding policy. Coordinates that cannot be assigned reliably MUST use fallback rather than an arbitrary address.

```text
BlockKey = (index_version, root_id, level, integer_cell_coordinates)
```

The key MUST be canonical. Floating-point coordinate strings are not suitable as canonical keys. Morton codes, integer tuples or equivalent encodings MAY be used. The implementation MUST detect coordinate overflow, unsupported depths and invalid roots.

## 5. Variable-size organization and Differential Tree

The root is recursively partitioned into four children in the two-dimensional MVP. A terminal block can occur at any depth. Homogeneous areas can therefore use large blocks; uncertain areas can receive smaller blocks.

A parent certificate can be inherited by descendants only for the same region and certification policy. Four certified INSIDE children can be coarsened to an INSIDE parent; four certified OUTSIDE children can be coarsened to an OUTSIDE parent, provided their assigned regions cover the parent. Closure-based certification may require additional proof at interfaces if a different partition convention is used.

A Differential Tree records local refinements and their causes. The MVP can implement this as a quadtree with versioned refinement metadata. The broader SI Differential Tree concept is not restricted to spatial quadtrees. Semantic refinement, alternative perspectives and method branching are separate operations and MUST NOT be confused with spatial subdivision.

## 6. Address resolution and the one-check fast path

Three address strategies are proposed.

| Strategy | Address resolution | Trade-off |
|---|---|---|
| Tree descent | Follow child decisions to terminal leaf | Compact adaptive representation; up to h steps |
| Level-key lookup | Probe candidate keys from fine to coarse or use an auxiliary level directory | Multiple possible hash probes |
| Direct finest-cell directory | Quantize to a finest-cell key mapped directly to the terminal certificate or leaf | Expected constant-time lookup under ordinary hash assumptions; potentially large directory |

The original One-check Yes/No idea is realized most directly by the third strategy when a directory entry stores the certificate itself and the query is within the indexed domain. It requires coordinate conversion, key calculation and a hash lookup; it is not literally one machine instruction. A directory storing only a leaf reference may require an additional access. Hash collisions, cache behavior and worst-case complexity remain implementation-dependent.

A full finest-cell directory can require O(4^h) entries in 2D, even when the adaptive tree has few leaves. Sparse directories MUST define missing-entry behavior. A compressed directory MAY reduce memory but can introduce additional resolution work. No universal constant-time guarantee is asserted for adaptive addressing.

## 7. Plugin certification interface

The optional SPEC-003 certification capability is consumed through the following logical contract:

```text
certify_block(cross_section, block) -> BlockCertificate
```

A certificate contains the block key, region reference, metric/frame reference, certification method and version, status, optional conservative bounds, numerical policy, and evidence or proof references sufficient for auditing. Unsupported geometry returns UNRESOLVED. Exceptions, invalid parameters and numerical failures MUST NOT be converted into OUTSIDE.

The index builder MAY provide a separate certified adapter for a plugin that lacks native certification. Such an adapter MUST be bound to the exact region semantics and version.

## 8. Ball and passage-union certification

For an axis-aligned closed box with lower coordinates a and upper coordinates b, and a ball center p, define:

```text
dmin²(p,B) = sum_i max(a_i-p_i, 0, p_i-b_i)^2
dmax²(p,B) = sum_i max(abs(a_i-p_i), abs(b_i-p_i))^2
```

These are the exact minimum and maximum squared Euclidean distances to the closed box in real arithmetic. For a closed ball of radius r >= 0:

- INSIDE if dmax² <= r².
- OUTSIDE if dmin² > r².
- Otherwise UNRESOLVED.

Algorithm 11 uses the same certificate with center C and effective radius R+s, provided that radius is valid.

For Algorithm 12, S is the union of balls. A sufficient INSIDE certificate is that at least one ball contains the entire block. A sufficient OUTSIDE certificate is that every ball is disjoint from the block. Otherwise return UNRESOLVED unless a stronger certified union-coverage procedure proves one of the implications.

A block can be covered collectively by several balls without being contained in any single ball. The simple certificate deliberately leaves such a block unresolved. This is a loss of acceleration opportunity, not a membership error. Sampling the corners of a block does not prove coverage by a nonconvex union.

### 8.1 Candidate filtering

A ball can be removed from a block's candidate list only when certified disjoint from the entire block. The list MUST contain every ball that could contain any assigned query. Exact fallback can then test only the retained candidates. If a residual requires the minimum distance to all balls, a membership-complete candidate list is not necessarily residual-complete; use a separately certified distance search or the full evaluator.

## 9. Convex cross-section certification

For Algorithm 13A, let H be the convex hull and S = H plus a closed ball of radius s >= 0. S is convex. If every vertex of a box is certified inside S, the whole box is inside S. This holds even for degenerate hulls when the membership evaluator correctly supports them.

A sufficient OUTSIDE certificate is a certified positive separation between the box and S, or a lower bound on distance(B,H) strictly greater than s. A separating hyperplane or conservative bounding box may be used. Failure to find separation does not establish intersection.

For Algorithm 13B, the actual region is the union of generated passage balls. The Algorithm 12 certificate applies to that region, not automatically to the exact convex hull. Approximation error and generated provenance MUST remain explicit.

## 10. Numerical robustness

Real-arithmetic inequalities are not automatically sound floating-point tests. Implementations MUST use conservative bounds or another documented robust certification technique. For example, if the true dmax² is bounded above by U and the true radius squared is bounded below by Rlo, INSIDE is safe when U <= Rlo. If the true dmin² is bounded below by L and radius squared is bounded above by Rhi, OUTSIDE is safe when L > Rhi.

Ambiguous comparisons return UNRESOLVED. A tolerance MUST NOT silently expand or contract the native region. If tolerance is part of the region definition, it belongs in the versioned plugin configuration. NaN, infinity, overflow, incompatible units and invalid transforms require explicit error or indeterminate handling.

## 11. Construction and termination

```text
build_index(section, root, policy):
    validate(section, root, policy)
    pending = [root]
    while pending is not empty:
        B = pop(pending)
        cert = certify_block(section, B)
        if cert is definite:
            store_terminal(B, cert)
        else if may_refine(B, policy, remaining_budget):
            children = partition(B)
            store_internal(B, children)
            push_all(pending, children)
        else:
            store_terminal(B, UNRESOLVED)
    verify_partition_and_version_bindings()
    return immutable_index_artifact()
```

Refinement MUST terminate through maximum depth, minimum representable size, block count or computational budget. If a budget is exhausted, all remaining regions MUST retain an explicit unresolved representation or a fallback rule. A partial build MUST NOT publish uncovered areas as OUTSIDE.

Policies MAY prioritize frequently queried blocks, expensive candidate sets, high residuals or regions near known boundaries. Such priorities affect efficiency, not the soundness requirements.

## 12. Query and boundary evaluation

```text
evaluate_indexed(section, index, x, request):
    if invalid_query(x, section):
        return indeterminate_with_reason()
    if incompatible(index, section, request):
        return native_evaluate(section, x, request)
    leaf = resolve_address(index, x)
    if leaf is absent or unresolved:
        return native_evaluate(section, x, request)
    answer = YES if leaf is INSIDE else NO
    if request.requires_exact_residual_or_native_evidence:
        return native_evaluate(section, x, request)
    return certified_membership(answer, leaf.certificate)
```

The result MUST identify whether it was obtained through a block certificate or native evaluation. An unresolved certificate is not a negative membership result. The native evaluator may itself return indeterminate when inputs or numerical conditions are inadequate.

A certified membership answer need not provide an exact residual, nearest passage, confidence or domain qualification. Unavailable fields MUST be marked unavailable rather than fabricated. A certificate may supply a conservative residual interval if its semantics and bounds are documented.

## 13. Logical data records

Illustrative YAML (not a machine-validated schema):

```yaml
index:
  id: index-section-001
  version: 1
  cross_section_ref: section-001@3
  perspective_ref: euclidean-2d@1
  frame_ref: section-frame-001@1
  plugin_ref: passage-union@1
  certification_policy_ref: conservative-box-ball@1
  root:
    origin: [-2.0, -2.0]
    side_length: 4.0
    upper_faces: excluded
  max_depth: 6
  addressing: tree_descent
  missing_entry_policy: native_fallback
  publication_status: candidate
block:
  key: [index-section-001@1, root, 2, 1, 1]
  status: unresolved
  candidate_passage_refs: [passage-001@1]
  candidate_list_scope: membership_only
  certificate_method: box_ball_bounds
  region_ref: section-001@3
  numerical_policy_ref: conservative-bounds@1
```

```yaml
evaluation:
  cross_section_ref: section-001@3
  index_ref: index-section-001@1
  geometric_membership: 'yes'
  evaluation_path: block_certificate
  residual:
    status: unavailable
  domain_qualification: not_evaluated
  execution_authorization: not_evaluated
```

These records extend the SPEC-001 logical model. Final field names and serialization MUST be reconciled with the shared schema before interoperability is claimed.

## 14. Deterministic numerical fixture

Use one closed ball centered at (0,0), radius 1, and root [-2,2) x [-2,2). All computations below are real-arithmetic expectations.

| Closed certification box | dmin² | dmax² | Expected certificate |
|---|---:|---:|---|
| [0,0.5] x [0,0.5] | 0 | 0.5 | INSIDE |
| [1.5,2] x [0,0.5] | 2.25 | 4.25 | OUTSIDE |
| [0.5,1] x [0,0.5] | 0.25 | 1.25 | UNRESOLVED |
| [1,1.5] x [0,0.5] | 1 | 2.5 | UNRESOLVED |

The final row cannot be certified OUTSIDE because its closure touches the closed ball at (1,0).

| Query | Native expected membership | Possible indexed path |
|---|---|---|
| (0.25,0.25) | Yes | INSIDE certificate |
| (1.75,0.25) | No | OUTSIDE certificate |
| (0.75,0.25) | Yes | Native fallback |
| (0.95,0.45) | No | Native fallback |
| (1,0) | Yes | Native fallback |
| (2,0) | No | Outside-root native fallback |

For a collective-coverage example, use B = [-0.5,0.5] x [-0.1,0.1] and two balls centered at (-0.25,0) and (0.25,0), each of radius 0.3. Each half of B is contained in its corresponding ball because the maximum squared distance is 0.0725 < 0.09. Neither ball contains the entire B. The simple union certificate returns UNRESOLVED, although a stronger proof or subdivision can certify coverage.

## 15. Incremental evolution and CDE

An index is a derived, immutable artifact tied to a specific cross-section version. A qualified passage addition, removal, radius change, alignment change, metric change or plugin replacement can invalidate certificates.

For pure region expansion S_old subset S_new, old INSIDE certificates remain logically valid if frame, partition and numerical semantics are unchanged. Old OUTSIDE certificates may fail. For pure contraction S_new subset S_old, old OUTSIDE certificates remain valid and old INSIDE certificates may fail. Reuse requires explicit proof of the inclusion relation and rebinding to the new version. A general update cannot assume either relation.

For local passage-union changes, conservative affected-region bounds can identify blocks requiring recertification. Candidate lists and residual bounds may have different dependencies from membership certificates. Centroid changes or hull changes may affect distant blocks; local updates MUST NOT be assumed merely because the input delta is local.

CDE workflow:

```text
observe delta -> identify dependencies -> isolate candidate region/index
-> recertify affected blocks -> compare with native evaluator
-> independently qualify -> atomically publish compatible versions
```

Readers MUST use a consistent section/index snapshot. Rollback restores a compatible prior pair; it does not reverse external decisions. Stale candidates require rebase and requalification before publication. SPEC-007 defines the broader evolution contract.

## 16. Residual and diagnostic organization

| Residual family | Example | Candidate response |
|---|---|---|
| Addressing | Query resolves to wrong leaf | Repair resolver; invalidate affected index |
| Certification | Definite answer disagrees with native semantics | Quarantine certificate and investigate |
| Numerical | Comparison cannot be certified | Robust arithmetic or fallback |
| Granularity | Excessive unresolved query rate | Refine selected blocks |
| Cost | Directory consumes excessive memory | Coarsen or switch addressing strategy |
| Dependency | Certificate references stale region | Rebuild or recertify |
| Geometry | Native model accepts invalid domain evidence | Revisit region/plugin, not merely index |
| Perspective | Encoding distorts relevant distances | Return to native CCC or change perspective |

A disagreement with a native floating-point evaluator is a diagnostic signal, not automatic proof that the index is wrong; use a robust reference or analytic fixture to adjudicate. Refining the index cannot repair a misspecified experience region.

## 17. Complexity and performance contract

Let N be the number of terminal and internal blocks, m the number of passage balls, d the dimension and h maximum depth. A naive ball-union certification costs O(md) per block; construction costs O(Nmd) in the worst case for that implementation. Tree descent costs O(h) address decisions for fixed dimension. A direct directory lookup has expected O(1) hash cost after coordinate conversion for fixed dimension under ordinary hashing assumptions. Native fallback costs O(md), or O(kd) for a membership-complete candidate list of size k.

The adaptive tree can require O(4^h) blocks in 2D and O(2^(dh)) in d dimensions in the worst case. Indexing is not guaranteed to outperform native evaluation, especially for a single ball or low query counts.

For a fixed workload, compare build cost B plus Q times mean indexed query cost against Q times mean native query cost. If indexed query cost is smaller, a simplified break-even query count is B divided by the difference. Include update, memory, cache, serialization and fallback costs in actual evaluation.

Report build time, median and tail query latency, memory, definite certificate hit rate, unresolved rate, native fallback cost, update cost, and disagreement rate. Separate cold and warm cache measurements. Use identical region semantics and queries across baselines.

## 18. Minimum conformance fixtures

The following are proposed acceptance tests, not executed results.

| ID | Fixture | Required behavior |
|---|---|---|
| C01 | Single-ball interior box | INSIDE |
| C02 | Strictly separated box | OUTSIDE |
| C03 | Tangent box | Never falsely OUTSIDE |
| C04 | Mixed boundary box | UNRESOLVED or stronger sound certificate |
| C05 | Zero-radius ball | Preserve singleton membership |
| C06 | Empty union, if supported | OUTSIDE throughout valid domain |
| C07 | Disconnected union | Preserve gap membership |
| C08 | Collective coverage | Simple certifier may defer; never falsely OUTSIDE |
| C09 | Nonconvex union with covered corners | Do not infer interior from corners alone |
| C10 | Convex region with all vertices inside | INSIDE with sound vertex tests |
| C11 | Degenerate convex hull | Match plugin semantics |
| C12 | Generated-ball approximation | Bind to actual approximate region |
| C13 | Internal split plane | Unique valid address |
| C14 | Excluded root face | Native fallback or valid global certificate |
| C15 | Missing hash entry | No implicit OUTSIDE |
| C16 | Invalid coordinate or frame | Explicit error/indeterminate |
| C17 | Near-boundary rounding ambiguity | Conservative deferral |
| C18 | Maximum depth reached | Preserve unresolved fallback |
| C19 | Build budget exhausted | No uncovered negative defaults |
| C20 | Stale region version | Reject index or native fallback |
| C21 | Passage addition | Recertify affected negative certificates |
| C22 | Passage removal | Recertify affected positive certificates |
| C23 | Candidate filtering | Same membership as full evaluation |
| C24 | Exact residual requested | Native or separately certified residual evaluation |
| C25 | Rollback | Restore compatible region/index snapshot |
| C26 | Directory versus tree | Identical definite membership semantics |
| C27 | Coarsening | Preserve sound parent certificate |
| C28 | Unsupported certification plugin | Native fallback |

Property-based tests SHOULD generate random and adversarial queries near boundaries, split planes and extreme coordinates. Compare against analytic or robust reference results. A finite test suite is not a proof of universal soundness.

## 19. Growing granularity and method intelligence

The index policy itself is a Method Object. Candidate methods include uniform grids, adaptive trees, direct directories, bounding-volume hierarchies and native evaluation without an index. The system can learn which method to use given geometry, query distribution, memory limits, update frequency and required residual precision.

The first MVP uses manually registered policies. Later experiments can use residual-driven refinement, workload-aware coarsening and active comparison of candidate policies. Hard correctness constraints precede performance optimization. A faster policy that introduces false definite answers is not an acceptable improvement.

Two-Ways CCC provides a proposed organization: forward evaluation estimates the cost and coverage of a candidate policy; reverse reasoning from a latency, memory or reliability requirement proposes candidate policies and prerequisites. Independent qualification remains necessary.

## 20. MVP implementation boundary

Required initial scope: 2D Euclidean sections, dyadic blocks, conservative ball and ball-union certificates, tree addressing, native fallback, immutable version bindings and deterministic fixtures. A direct finest-cell HashMap directory is a comparison implementation, not a mandatory optimization. Convex certification, candidate filtering, incremental recertification and learned policy selection can follow in stages.

Suggested implementation modules: `block_geometry`, `certifier`, `adaptive_index`, `address_resolver`, `indexed_evaluator`, `index_versioning`, and `conformance_tests`. No distributed infrastructure, LLM or graph database is required.

## 21. Research navigation and contribution boundaries

- [TCI-005 — Variable-size Block Index and Hybrid Qualification](../papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md)
- [TCI-011 — Discrete-Continuous Hybrid Structural Computation](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md)
- [SPEC-001 — Data Model](SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md)
- [SPEC-003 — Cross-section Plugin Interface](SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [SPEC-005 — Qualification, Residual and Evidence](SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-007 — Incremental Evolution and Rollback](SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [EX-005 — Variable-size Block Index Lab](../examples/EX-005-Variable-size-Block-Index-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Adaptive spatial partitioning, quadtrees, spatial hashing, bounding-volume tests and conservative geometric predicates are established algorithm families. TCI investigates their integration as reusable, evidence-aware, versioned structural computing primitives and as objects of growing method intelligence. No novelty claim is made for the basic mathematical algorithms. A systematic related-work review and implementation benchmark remain open.

## 22. Conclusion

Variable-size Block Indexing provides a concrete engineering bridge between discrete addressing and continuous geometric computation. Certified blocks permit inexpensive membership answers; unresolved blocks preserve access to native computation. The essential contract is not that every query takes one hash lookup, but that every accelerated definite answer preserves the declared region semantics. Residual-driven refinement and method selection may subsequently improve the allocation of computation without weakening that contract.
