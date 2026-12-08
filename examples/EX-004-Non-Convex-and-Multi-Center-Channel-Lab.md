# EX-004 — Non-Convex and Multi-Center Channel Lab

**Trajectory Channel Intelligence (TCI) · v0.1.0**  
**Status:** Executable synthetic research example; not a production implementation.

## 1. Purpose

This lab extends EX-002 and EX-003 from membership computation to the organization of experience regions. Its central question is whether local qualified passages should remain in a single channel, form multiple centers within it, or become separately routed channels. Geometry provides evidence for this decision, not sufficient authorization.

![Three cross-section construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

Read [TCI-006](../papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md), [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md), and [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md) before integrating the lab.

## 2. Experimental contracts

Use a two-dimensional Euclidean section, coordinates in meters, closed balls, finite positive radii, and synthetic reference labels independent of the algorithms. Each passage is an occurrence with a stable identifier, position, radius and evidence reference. All fixtures are artificial; no physical safety or domain validity is implied.

For centers p_j and radii r_j, Algorithm 12 defines S = union_j B(p_j,r_j). Its margin is min_j(||x-p_j||-r_j). Nonpositive means geometric membership; the margin is not a calibrated confidence or necessarily a signed distance to the union boundary. Missing evidence is not a negative label. Empty inputs are rejected in this lab rather than silently interpreted as an empty qualified channel.

Algorithm 11 uses the centroid and maximum center distance plus extension s. Algorithm 13A uses the convex hull of centers extended by s. With equal radii r=s, the union is contained in the extended hull, which is contained in the centroid envelope. The inclusion follows from convexity of the enclosing ball and the triangle inequality. It need not hold with unequal radii and unrelated margins.

## 3. Experiment A — Non-convex experience

Use centers (0,0), (1,0), (2,0), (0,1), (0,2), each with radius 0.6. The union forms a connected L-like region. The two points (2,0) and (0,2) are members but their midpoint (1,1) is not. This is a direct witness of non-convexity. A convex construction necessarily fills this midpoint.

| Query | Reference | Union | Extended hull | Centroid envelope |
|---|---|---|---|---|
| (2,0) | Yes | Yes | Yes | Yes |
| (0,2) | Yes | Yes | Yes | Yes |
| (1,1) | No | No | Yes | Yes |
| (4,4) | No | No | No | No |

Reference labels express the deliberately chosen synthetic task, not observations of real processes.

## 4. Experiment B — Multiple centers and disconnected components

Use centers (-2,0), (2,0), radius 0.5. The two balls are disjoint. The midpoint (0,0) is rejected by Algorithm 12 but accepted by Algorithms 11 and 13A. Use a contact graph: each ball is a vertex; an undirected edge exists when center distance is at most the sum of radii. For a finite family of closed balls, graph connected components correspond to connected components of the union. This follows because each ball is connected, intersecting balls form connected unions, and distinct finite components are separated compact sets.

For equal radius r and separation 4, the components remain separate for r<2, touch at r=2, and overlap for r>2. A touching point is not evidence of a robust transition corridor. A positive overlap margin is also insufficient to establish process reachability.

A geometric component is not necessarily a channel identity. Multiple modes can share one context and goal; overlapping regions can instead represent incompatible contexts.

## 5. Experiment C — Interior hole

Place eight centers at (±2,±2), (±2,0), (0,±2), with radius 1.1. Adjacent centers are two meters apart and their balls overlap. The origin is two meters from the nearest center and is outside the union. Every point on the perimeter of the square [-2,2]^2 is within one meter of a center, hence inside the union. The perimeter separates the origin from infinity, proving a bounded complement component (a hole). This proof is specific to the fixture; connected-component counting alone cannot detect holes.

| Query | Reference | Union | Extended hull | Centroid envelope |
|---|---|---|---|---|
| (2,0) | Yes | Yes | Yes | Yes |
| (1,2) | Yes | Yes | Yes | Yes |
| (0,0) | No | No | Yes | Yes |
| (5,0) | No | No | No | No |

A hole is a geometric absence of coverage, not automatically a prohibited state. Its interpretation requires negative evidence or domain constraints. Conversely, absence of a hole is not proof of safety.

## 6. Experiment D — Bridge and radius sensitivity

Add a candidate ball centered at (0,0), radius 1.5, to the two-center fixture of Experiment B. It touches both original balls and joins their contact components. The original midpoint counterexample is now accepted. A connectivity improvement is therefore not necessarily an intelligence improvement. Test a radius of 1.49 as a near-contact contrast. Record the contact margin d-(r_i+r_j), not merely the Boolean edge.

Candidate alternatives: retain the original snapshot; add a locally supported ball with smaller radius; register a separate context-specific branch; acquire discriminating observations. A bridge that conflicts with a hard negative label must not be published under the same qualification policy.

## 7. Experiment E — Geometry versus context routing

Consider two context-specific channels with identical geometric sections. Channel A requires context `mode_a`; channel B requires `mode_b`. Both accept the same position geometrically. With known context, select only the corresponding channel; with missing context, defer rather than choose arbitrarily. With a known unsupported context, reject both. These are synthetic hard guards, not inferred domain rules.

Conversely, disconnected components may remain one channel if qualified process trajectories and a common context justify that organization. A transition between them needs an independently qualified connector, not a fabricated geometric bridge.

![Channel localization and switching](../figures/Fig-007-Channel-Localization-Selection-and-Switching.png)

## 8. Executable reference implementation

Save the following block as `ex004.py` and run `python3 ex004.py`. Python 3 standard library only. The implementation uses ordinary floating-point arithmetic and exact comparisons on the chosen fixtures; it is not a certified numerical kernel. The convex hull routine handles point and segment degeneracy.

```python
from math import hypot, isfinite
from collections import deque


def dist(a, b):
    return hypot(a[0]-b[0], a[1]-b[1])


def validate(balls):
    if not balls:
        raise ValueError('empty passages')
    for p, r in balls:
        if len(p) != 2 or not all(isfinite(v) for v in (*p, r)) or r <= 0:
            raise ValueError('invalid passage')


def margin(balls, x):
    validate(balls)
    if len(x) != 2 or not all(isfinite(v) for v in x):
        raise ValueError('invalid query')
    return min(dist(p, x)-r for p, r in balls)


def union(balls, x):
    return margin(balls, x) <= 0


def envelope(points, s, x):
    c = tuple(sum(p[i] for p in points)/len(points) for i in range(2))
    return dist(c, x) <= max(dist(c, p) for p in points)+s


def cross(a, b, c):
    return (b[0]-a[0])*(c[1]-a[1])-(b[1]-a[1])*(c[0]-a[0])


def hull(points):
    pts = sorted(set(points))
    if len(pts) <= 1:
        return pts
    def half(seq):
        out = []
        for p in seq:
            while len(out) >= 2 and cross(out[-2], out[-1], p) <= 0:
                out.pop()
            out.append(p)
        return out
    return half(pts)[:-1]+half(reversed(pts))[:-1]


def segment_distance(x, a, b):
    dx, dy = b[0]-a[0], b[1]-a[1]
    den = dx*dx+dy*dy
    if den == 0:
        return dist(x, a)
    t = max(0, min(1, ((x[0]-a[0])*dx+(x[1]-a[1])*dy)/den))
    return dist(x, (a[0]+t*dx, a[1]+t*dy))


def convex(points, s, x):
    h = hull(points)
    if len(h) == 1:
        return dist(x, h[0]) <= s
    if len(h) >= 3 and all(cross(a, b, x) >= 0 for a,b in zip(h,h[1:]+h[:1])):
        return True
    return min(segment_distance(x,a,b) for a,b in zip(h,h[1:]+h[:1])) <= s


def components(balls):
    validate(balls)
    unseen = set(range(len(balls)))
    result = []
    while unseen:
        seed = min(unseen)
        unseen.remove(seed)
        q = deque([seed])
        group = [seed]
        while q:
            i = q.popleft()
            p, r = balls[i]
            neighbors = [j for j in sorted(unseen)
                         if dist(p, balls[j][0]) <= r+balls[j][1]]
            for j in neighbors:
                unseen.remove(j)
                q.append(j)
                group.append(j)
        result.append(sorted(group))
    return result


def route(context):
    if context is None:
        return 'defer'
    return {'mode_a':'A', 'mode_b':'B'}.get(context, 'reject')


def compare(name, balls, queries):
    points = [p for p,r in balls]
    s = balls[0][1]
    assert all(r == s for p,r in balls)
    counts = {k:[0,0] for k in ('11','12','13A')}
    negatives = sum(not label for x,label in queries)
    positives = len(queries)-negatives
    for x,label in queries:
        values = {'11':envelope(points,s,x), '12':union(balls,x),
                  '13A':convex(points,s,x)}
        assert not values['12'] or values['13A']
        assert not values['13A'] or values['11']
        for k,v in values.items():
            counts[k][0] += int(v and not label)
            counts[k][1] += int(not v and label)
    print(name, 'components=',len(components(balls)),
          'FP/FN=',counts,'negatives=',negatives,'positives=',positives)
    return counts


def main():
    l = [(p,.6) for p in [(0,0),(1,0),(2,0),(0,1),(0,2)]]
    pair = [((-2,0),.5),((2,0),.5)]
    ring = [(p,1.1) for p in [(-2,-2),(-2,0),(-2,2),(0,2),
                             (2,2),(2,0),(2,-2),(0,-2)]]
    assert len(components(l)) == 1
    assert union(l,(2,0)) and union(l,(0,2)) and not union(l,(1,1))
    assert len(components(pair)) == 2
    assert not union(pair,(0,0))
    assert len(components(ring)) == 1 and not union(ring,(0,0))
    for i in range(41):
        t = -2+i/10
        assert all(union(ring,p) for p in [(t,-2),(t,2),(-2,t),(2,t)])
    for r,expected in [(1.99,2),(2,1),(2.01,1)]:
        assert len(components([((-2,0),r),((2,0),r)])) == expected
    bridge = pair+[((0,0),1.5)]
    assert len(components(bridge)) == 1 and union(bridge,(0,0))
    assert len(components(pair+[((0,0),1.49)])) == 3
    assert not union(pair,(0,0))  # original snapshot unchanged
    assert route('mode_a') == 'A' and route('mode_b') == 'B'
    assert route(None) == 'defer' and route('other') == 'reject'
    for name,balls,queries in [
        ('L',l,[((2,0),True),((0,2),True),((1,1),False),((4,4),False)]),
        ('pair',pair,[((-2,0),True),((2,0),True),((0,0),False),((3,0),False)]),
        ('ring',ring,[((2,0),True),((1,2),True),((0,0),False),((5,0),False)])]:
        assert compare(name,balls,queries) == {'11':[1,0],'12':[0,0],'13A':[1,0]}
    assert convex([(0,0)],.5,(.5,0))
    assert convex([(-2,0),(2,0)],.5,(0,.5))
    assert not convex([(-2,0),(2,0)],.5,(0,.6))
    for bad in [[],[((0,0),-1)],[((float('nan'),0),1)]]:
        try:
            validate(bad)
        except ValueError:
            pass
        else:
            raise AssertionError('invalid input accepted')
    print('All embedded assertions passed.')


if __name__ == '__main__':
    main()
```

## 9. Expected results and interpretation

Each of the three comparison fixtures has two positive and two negative labels. Algorithms 11 and 13A each accept one negative; Algorithm 12 accepts neither. All three accept both positives. Thus the fixture FAR is 50%, 0%, 50%, respectively, and FRR is zero. These deliberately selected examples expose a capability boundary, not an estimate of real-world error rates. If the midpoint is instead independently qualified as positive, the pair fixture exposes a false rejection by Algorithm 12. This counterfactual demonstrates the dependence of algorithm selection on the domain label, not geometry alone.

The perimeter assertions are finite samples; the analytical perimeter argument in Section 5 establishes the continuous hole for this specific construction.

## 10. Variable-size Block Index integration

![Variable-size block index](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

Use the SPEC-004 three-state contract. A block is certified inside when at least one ball contains the entire block; it is certified outside when every ball is disjoint from the block. Otherwise refine or evaluate native geometry. The inside rule is sufficient but not necessary: several balls may jointly cover a block. A hole may contain certified outside blocks, while its boundary remains unresolved. Never fill a hole simply because the enclosing bounding box is occupied. The index must bind to the exact region version and boundary policy.

## 11. Channel-level organization and alignment

Repeat the pair fixture at three aligned section coordinates u=0,1,2. A candidate sampled trajectory with positions (-2,0), (2,0), (-2,0) passes every section. This does not establish continuous containment or valid switching. A linear interpolation between the first two positions crosses the gap if the section region remains unchanged between samples. Preserve occurrence identity and alignment provenance; use a qualified swept-region or segment test where continuity matters. Component IDs across sections require correspondence evidence; equal component counts do not establish identity.

## 12. CDE and evidence record

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

A candidate bridge should be applied to an isolated snapshot, followed by dependency closure, geometry/index recomputation, negative-label replay and independent qualification. Retain the original snapshot on rejection. A fork requires a qualified routing policy; a merge requires compatibility and regression evidence. Rollback publishes a new version restoring qualified content, without deleting failure evidence or claiming to reverse external actions.

Illustrative logical record (field names are local to the lab, not a replacement for the canonical schemas):

```yaml
fixture_id: EX-004-D
base_snapshot: synthetic-pair-v1
candidate_id: bridge-v2-candidate
origin: generated
operation: add_passage_region
position: [0, 0]
radius: 1.5
unit: m
reference_evidence: synthetic-negative-midpoint
geometric_membership: 'yes'
domain_qualification: rejected
residual_kind: false_acceptance
execution_authorization: not_evaluated
publication: rejected
```

## 13. Two-Ways CCC and method learning

Forward CCC: given passages, radii, context and method, compute membership, contact components and candidate organizational claims. Reverse CCC: given a target such as preserving a negative gap, derive radius constraints or missing evidence. For the symmetric pair, rejecting the midpoint requires each radius strictly below 2; for connectivity it requires the sum of radii at least 4. Both cannot hold simultaneously with only these two balls. This is a structural incompatibility, not a parameter-search failure. A different connector, context branch or representation may be needed.

Record method trials with task identity, algorithm version, configuration, labels, errors, cost and counterexamples. Distinguish radius learning from method-family learning and channel organization learning. Candidate LLM proposals may be registered but cannot supply their own independent validation.

## 14. Complexity and proposed measurements

For m balls, direct membership costs O(m) in fixed dimension; naive contact graph discovery costs O(m²) time and O(m) auxiliary space in this implementation, excluding inputs and outputs. Convex hull construction costs O(m log m) in 2D; the reference query scans hull edges and rebuilds the hull for simplicity. Production comparisons must cache the hull and envelope and account for index construction, memory, query distribution, updates and numerical robustness. Compare brute-force union, indexed union, convex hull, and centroid envelope under identical labels and budgets. Measure component stability, false acceptance/rejection, unresolved rates and routing errors separately. No latency benchmark is claimed.

## 15. Conformance checklist and research relay

The embedded assertions cover non-convex witnesses, disconnected components, contact thresholds, ring membership and sampled perimeter, bridge rejection evidence, snapshot preservation, context routing, shared comparison counts, degenerate hulls and invalid passage inputs. Further integration tests remain proposed: unequal-radius indexing; boundary uncertainty; stale certificates; duplicate occurrences; component correspondence across sections; independent transition qualification; atomic publication; rollback under changed context; holdout evaluation; and resource budgets.

Research hypotheses: (H-EX004-A) local union preserves independently labeled non-convex gaps more reliably than global convex envelopes on appropriately stratified tasks; (H-EX004-B) context-aware routing reduces errors compared with geometry-only component splitting; (H-EX004-C) residual-driven local refinement reduces update cost without changing qualified membership. Test against matched baselines and independent labels, including tasks where convex interpolation is valid. These hypotheses are not established by the synthetic fixtures.

Continue with [EX-005 — Variable-size Block Index Lab](EX-005-Variable-size-Block-Index-Lab.md), [EX-008 — Residual-Driven Channel Branching Lab](EX-008-Residual-Driven-Channel-Branching-Lab.md), [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md), and [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md).

**Conclusion:** Let local evidence determine candidate geometric structure, but let independently qualified context and process evidence determine channel identity, switching and evolution.
