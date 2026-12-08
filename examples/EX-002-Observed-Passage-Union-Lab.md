# EX-002 — Observed Passage Union Lab

**Trajectory Channel Intelligence (TCI)** · v0.1.0  
**Status:** Reproducible synthetic laboratory; reference implementation, not a production benchmark.  
**Dependencies:** SPEC-001–005, SPEC-007; EX-001.

## 1. Purpose

Algorithm 12 constructs a cross-section from local influence regions around historical passages. Unlike Algorithm 11, it need not fill the space between separated observations. This lab investigates membership, local radius sensitivity, non-convexity, incremental growth, and conservative indexing. It separates geometric acceptance from evidence and domain qualification. All labels are synthetic assumptions, not empirical findings.

![Three cross-section construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

## 2. Mathematical contract

For aligned passages $p_j\in\mathbb R^d$ with finite nonnegative radii $r_j$, define

$$S=\bigcup_j\{x:\|x-p_j\|_2\le r_j\},\qquad \Delta(x)=\min_j(\|x-p_j\|_2-r_j).$$

Membership is Yes exactly when the margin is nonpositive under exact arithmetic. The margin is not generally the signed distance to the union boundary inside overlapping balls, and is not a calibrated confidence. A zero radius represents a singleton. Empty evidence produces an unresolved construction in this lab, rather than a claim that all positions are invalid. The plugin must validate dimension, units, finite coordinates, radius and perspective compatibility. The reference implementation uses two-dimensional Euclidean coordinates in metres and ordinary floating-point arithmetic; production boundary decisions require the numerical contract of SPEC-005.

## 3. Experiment A — Shared baseline fixture

Use passages P1=(-2,0), P2=(2,0), each with radius 0.5. These are the two-passage baseline used for comparing the three construction families. Algorithm 11 uses centroid (0,0), base radius 2 and extension 0.5; Algorithm 13A uses the segment hull extended by 0.5.

| Query | Position | Reference label | Union margin | Alg. 11 | Alg. 12 | Alg. 13A |
|---|---|---|---:|---|---|---|
| P1 | (-2,0) | Yes | -0.5 | Yes | Yes | Yes |
| Q2 | (2,0.5) | Yes | 0 | Yes | Yes | Yes |
| Q3 | (2.5,0) | Yes | 0 | Yes | Yes | Yes |
| Q4 | (0,0) | No | 1.5 | Yes | No | Yes |
| Q5 | (0,1) | No | sqrt(5)-0.5 | Yes | No | No |
| Q6 | (3,0) | No | 0.5 | No | No | No |

For these labels only, Algorithm 11 has FAR=2/3, Algorithm 12 has FAR=0/3, and Algorithm 13A has FAR=1/3. All have FRR=0/3. FAR is false accepts divided by reference negatives; FRR is false rejects divided by reference positives. Report indeterminate counts separately; do not silently exclude them from coverage reporting. These results demonstrate a capability distinction, not universal superiority. If the gap is genuinely traversable, the union can instead produce false rejections.

## 4. Experiment B — Radius and topology sensitivity

Hold both centres fixed and vary their common radius. The two closed balls are disjoint for r<2, touch at r=2, and overlap for r>2. The midpoint margin is 2-r. At r=2 a single-point connection is not evidence of robust process connectivity.

| Radius | Midpoint margin | Membership | Region relation |
|---:|---:|---|---|
| 0.25 | 1.75 | No | Disjoint |
| 0.5 | 1.5 | No | Disjoint |
| 1 | 1 | No | Disjoint |
| 2 | 0 | Yes | Touching |
| 2.5 | -0.5 | Yes | Overlapping |

Local radii can differ: with r1=0.5 and r2=1, query (2,0.75) is accepted while (-2,0.75) is rejected. Radius selection is a method parameter, not an observed fact. Record its origin, units, version and qualification. Do not enlarge radii merely to absorb every residual.

## 5. Experiment C — Non-convexity and multi-centre organization

Take three centres (0,0), (1,0), (1,1) with radius 0.6. Consecutive balls overlap, yet the union is non-convex: (0,0.6) and (0.4,1) are accepted while their midpoint (0.2,0.8) is rejected (nearest-centre distance sqrt(0.68)>0.6). This demonstrates that connectedness does not imply convexity. Multiple centres are not automatically separate semantic channels. Context, subject identity and transition qualification determine whether to retain one union or fork it.

## 6. Experiment D — Sampled trajectory evaluation

Use three aligned sections at u=0,1,2. At each section the two centres are (-2,u) and (2,u), with radii 0.5 in a common two-dimensional feature perspective. These are coordinate-aligned slices, not physical hyperplane intersections.

| Candidate | Positions at u=0,1,2 | Section results | Sampled result |
|---|---|---|---|
| T1 | (-2,0),(-2,1),(-2,2) | Y,Y,Y | Yes |
| T2 | (-2,0),(0,1),(2,2) | Y,N,Y | No |
| T3 | (-2,0),(2,1),(2,2) | Y,Y,Y | Yes |
| T4 | (-2,0),missing,(-2,2) | Y,U,Y | Indeterminate |

T3 is a deliberate warning: all sampled points pass but a linear interpolation between the first two visits crosses an unsupported gap. Continuous containment requires an explicit interpolated or swept-region model and a separate qualification. Missing alignment is not negative membership. Use SPEC-002 for extraction and SPEC-006 for actual channel switching.

## 7. Experiment E — Incremental growth and CDE

Start with centres (0,0),(1,0), radii 0.6. A new independently qualified observation (3,0) proposes a local ball of radius 0.6. A reference counterexample (2,0) must remain rejected.

| Query | Old union | Candidate union | Candidate centroid envelope (s=0.6) |
|---|---|---|---|
| (0,0) | Yes | Yes | Yes |
| (1,0) | Yes | Yes | Yes |
| (3,0) | No | Yes | Yes |
| (2,0) | No | No | Yes |

The centroid of the three centres is (4/3,0), and its maximum distance is 5/3. The local union absorbs the new point without filling the gap. This does not prove that the new point belongs to the same process family. Compare a fork with explicit context routing, a local union, and no change. Retain independent holdout evidence before publishing any candidate. Preserve the old snapshot; rollback is a new qualified publication, not deletion of evidence or reversal of external actions.

## 8. Experiment F — Conservative block certification

![Variable-size block index](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

For an axis-aligned block B=[a,b], compute squared minimum and maximum distance from each centre to B. A sufficient INSIDE certificate is that one ball covers the entire block. A sufficient OUTSIDE certificate is that every ball is disjoint from the block. Otherwise return UNRESOLVED. A block covered jointly by several balls may be unresolved even when the whole block is inside; the certificate is conservative, not complete.

For the baseline fixture:

| Block | Expected certificate |
|---|---|
| [-2.1,-1.9] × [-0.1,0.1] | INSIDE |
| [-0.1,0.1] × [-0.1,0.1] | OUTSIDE |
| [2.4,2.6] × [-0.1,0.1] | UNRESOLVED |

Refine unresolved blocks or evaluate the native union at the query point. A missing hash entry is not an OUTSIDE certificate. One-check lookup is conditional on the address directory design and a matching snapshot. See EX-005 for a dedicated index experiment.

## 9. Reference implementation (Python 3, standard library)

The following executable reference is intentionally small. It is not a full SPEC-003 service implementation. It returns a geometric result only. Exact boundary fixtures use representable values; near-boundary production arithmetic needs certified error bounds.

```python
from math import hypot, isfinite

def point(p):
    p = tuple(p)
    if len(p) != 2 or not all(isfinite(v) for v in p):
        raise ValueError('invalid point')
    return p

def build(passages):
    balls = tuple((point(p), float(r)) for p, r in passages)
    if not balls:
        raise ValueError('insufficient evidence')
    if any(not isfinite(r) or r < 0 for _, r in balls):
        raise ValueError('invalid radius')
    return balls

def evaluate(balls, x):
    x = point(x)
    if not balls:
        return 'indeterminate', None
    margin = min(hypot(x[0]-p[0], x[1]-p[1])-r for p,r in balls)
    if not isfinite(margin):
        return 'indeterminate', None
    return ('yes' if margin <= 0 else 'no'), margin

def certify(balls, a, b):
    a, b = point(a), point(b)
    if any(lo > hi for lo,hi in zip(a,b)):
        raise ValueError('invalid block')
    if not balls:
        return 'unresolved'
    outside = True
    for p,r in balls:
        lo = hypot(*(max(l-v, 0, v-h) for v,l,h in zip(p,a,b)))
        hi = hypot(*(max(abs(l-v),abs(h-v)) for v,l,h in zip(p,a,b)))
        if hi <= r:
            return 'inside'
        if lo <= r:
            outside = False
    return 'outside' if outside else 'unresolved'

def aggregate(results):
    if not results:
        return 'indeterminate'
    if 'no' in results:
        return 'no'
    return 'yes' if all(v == 'yes' for v in results) else 'indeterminate'

base = build([((-2,0),.5),((2,0),.5)])
queries = [(-2,0),(2,.5),(2.5,0),(0,0),(0,1),(3,0)]
assert [evaluate(base,x)[0] for x in queries] == ['yes']*3+['no']*3
assert evaluate(base,(2,.5))[1] == 0
assert certify(base,(-2.1,-.1),(-1.9,.1)) == 'inside'
assert certify(base,(-.1,-.1),(.1,.1)) == 'outside'
assert certify(base,(2.4,-.1),(2.6,.1)) == 'unresolved'
assert aggregate(['yes','indeterminate','yes']) == 'indeterminate'
assert aggregate(['yes','no','indeterminate']) == 'no'
old = build([((0,0),.6),((1,0),.6)])
new = build(old + (((3,0),.6),))
assert evaluate(old,(3,0))[0] == 'no'
assert evaluate(new,(3,0))[0] == 'yes'
assert evaluate(new,(2,0))[0] == 'no'
assert len(old) == 2
print('EX-002 reference assertions passed')
```

## 10. Logical evidence record

Illustrative record; reconcile field names with the canonical schema before implementation. The source IDs below are synthetic local identifiers.

```yaml
section_ref: section-001@1
plugin_ref: algorithm-12@0.1.0
perspective_ref: euclidean-2d@1
position_unit: m
passages:
  - passage_ref: P1@1
    position: [-2, 0]
    origin: observed
    source_ref: synthetic-fixture/P1
    radius: 0.5
    radius_origin: configured
  - passage_ref: P2@1
    position: [2, 0]
    origin: observed
    source_ref: synthetic-fixture/P2
    radius: 0.5
    radius_origin: configured
query: [0, 0]
geometric_membership: 'no'
domain_qualification: not_evaluated
execution_authorization: not_evaluated
residual:
  kind: ball_union_margin
  value: 1.5
  unit: m
  sign_convention: nonpositive_inside
```

The observed origin is a simulated role in this fixture, not a claim of real-world measurement. Interpolated passages are derived, hypothetical synthesized passages generated. Qualification is independent of origin. A query accepted by a configured influence ball is not itself an observation.

## 11. Two-Ways CCC and active observation

Forward: given passages, radii and a query, compute membership and identify supporting balls or nearest candidates. Reverse: for a target query x and fixed centres, the smallest common radius that includes x is min_j ||x-p_j||. With independently adjustable radii, multiple candidate changes exist. For midpoint (0,0) the common radius must reach 2. This is a geometric requirement, not evidence that the midpoint should be accepted. A reverse request can instead propose acquiring observations in the gap, testing context distinctions, or selecting a different method. Preserve negative evidence and distinguish insufficient coverage from confirmed exclusion.

## 12. Method learning and cost accounting

A direct build stores O(md) coordinates for m balls in d dimensions; a full margin query costs O(md). A Boolean query can short-circuit on a covering ball, but a minimum margin generally needs further search. A local append can be cheap in an append-oriented store, while the immutable tuple reference implementation copies the sequence. Index maintenance can dominate updates; measure it separately. Record build time, query latency distribution, memory, update cost, unresolved rate and disagreement with native evaluation. Compare identical query sets and snapshot versions. Do not claim constant-time end-to-end evaluation from a hash lookup alone.

Use separate development and holdout fixtures. Compare Algorithm 11, 12, and 13A under equal evidence and explicit parameter policies. Learn whether disconnected support, anisotropy, sampling density or domain context predicts method suitability. Avoid learning a selection rule from this single fixture. Anisotropic regions, local metrics, density-dependent radii and learned routing are future plugins requiring independent qualification.

## 13. Conformance checklist

| ID | Test | Expected |
|---|---|---|
| C01 | Baseline centres | Yes |
| C02 | Exact closed boundary | Yes |
| C03 | Midpoint gap | No |
| C04 | Exterior point | No |
| C05 | Empty construction | Explicit error |
| C06 | Negative radius | Explicit error |
| C07 | NaN radius | Explicit error |
| C08 | Invalid dimension | Explicit error |
| C09 | Zero radius centre | Yes |
| C10 | Zero radius distinct point | No |
| C11 | Unequal radii | Local asymmetry retained |
| C12 | Reordered passages | Same membership |
| C13 | Duplicate ball | Same membership |
| C14 | Touching balls | Midpoint Yes |
| C15 | Non-convex fixture | Midpoint No |
| C16 | Certified interior block | Inside |
| C17 | Certified exterior block | Outside |
| C18 | Boundary block | Unresolved |
| C19 | Missing section | Indeterminate unless another section rejects |
| C20 | Sampled switch across gap | No continuous-containment claim |
| C21 | Local append | New observation accepted |
| C22 | Gap counterexample after append | No |
| C23 | Immutable old snapshot | Unchanged |
| C24 | Geometric Yes | No automatic execution authorization |

The executable assertions cover a subset of these cases; remaining cases are proposed acceptance fixtures, not reported test passes. Production tests must also cover stale index versions, numeric uncertainty, incompatible units, source retraction, and dependency invalidation.

## 14. Relay and navigation

- [EX-001 — Centroid-Radius](EX-001-Centroid-Radius-Channel-Lab.md): coarse baseline.
- [EX-003 — Convex construction](EX-003-Convex-Channel-Construction-Lab.md): generated interior coverage versus observed support.
- [EX-004 — Non-convex and multi-centre](EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md): shape and semantic branching.
- [EX-005 — Variable-size Block Index](EX-005-Variable-size-Block-Index-Lab.md): conservative acceleration.
- [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md), [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md), [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md), [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md), [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md).

## 15. Conclusion

Algorithm 12 makes local historical support a composable geometric primitive. It can retain gaps and non-convex structure without imposing a global shape, while permitting incremental updates and conservative discrete indexing. Its usefulness depends on qualified evidence, appropriate local influence parameters, alignment, and domain constraints. The next research step is to compare observed-support construction with explicitly generated convex coverage and learn when each is appropriate.
