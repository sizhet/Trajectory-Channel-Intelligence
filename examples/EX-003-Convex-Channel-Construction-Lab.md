# EX-003 — Convex Channel Construction Lab

**Trajectory Channel Intelligence (TCI)**  
Version: v0.1.0 | Status: reproducible synthetic laboratory | Python 3 standard library

![Three cross-section construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

## 1. Purpose

This laboratory investigates Algorithm 13, originally motivated by constructing a convex cross-section through interior passage generation and reusing the observed-passage union computation. Two implementations are compared: 13A, a direct convex hull with an optional Euclidean extension; and 13B, a finite union of balls centred on derived interior passages. The former supplies a geometric reference, not domain ground truth. The latter investigates reusable computation, local indexing and controllable approximation.

Read [TCI-004](../papers/TCI-004-Open-Cross-section-Computation-Algorithms.md), [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md), [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md) and [EX-002](EX-002-Observed-Passage-Union-Lab.md) first. This lab assumes aligned passages in a two-dimensional Euclidean section, with metres as the illustrative unit. No physical or domain validity is inferred from geometry.

## 2. Direct reference: Algorithm 13A

For nonempty finite passage set P, define H = conv(P) and S = H ⊕ B(0,s), where s >= 0 and B is a closed Euclidean ball. Evaluate q using

```text
margin(q) = distance(q,H) - s
membership = yes if margin <= 0, otherwise no
```

The distance is zero throughout H; this margin is not a signed distance to the boundary. At s=0, interior and boundary both have zero margin. The hull may be a point, segment or polygon. Empty input, nonfinite coordinates and negative extension are invalid, not evidence of nonmembership. The reference implementation uses a monotone chain hull and point-to-segment distances. Floating-point calculations are illustrative; production certification requires conservative error bounds under SPEC-005.

## 3. Reuse path: Algorithm 13B

Choose a finite set G contained in H. Include original passage positions and derive additional positions by convex interpolation. Build the union U = union of B(g,r) for g in G using Algorithm 12. Derived points are not new historical observations. Record source passage IDs, interpolation coefficients, algorithm version and independent qualification state. Reuse the same union evaluator and optional block index; do not silently change the reference region.

For a triangle with vertices a,b,c, choose integer n>=1 and generate

```text
g(i,j) = (1-i/n-j/n)*a + (i/n)*b + (j/n)*c
0 <= i <= n; 0 <= j <= n-i
```

Triangulate a convex polygon by a fan from its first vertex. For a segment, subdivide it into n equal pieces. A point needs no subdivision. Deduplicate identical generated coordinates without deleting distinct source evidence records.

## 4. Coverage contract

Let h be a certified upper bound on the distance from every point of H to its nearest sample in G. For the triangular lattice above, h = L/n is conservative, where L is the longest edge among fan triangles (or the segment length). Each small triangle has diameter at most L/n and all its vertices are sampled. For a point h=0. Consequently:

```text
U(r) subset H ⊕ B(0,r)
H ⊕ B(0,max(r-h,0)) subset U(r)  if r >= h
```

The second statement follows by selecting a nearest point in H and then a sample within h. In particular U(s) is an inner approximation to S; U(s+h) is an outer approximation. When s<h, do not claim that U(s) covers H. With exact geometry, an inner Yes certifies reference Yes, and an outer No certifies reference No. Otherwise evaluate 13A or return indeterminate. For s=0 a finite union of zero-radius samples cannot represent a nontrivial continuous hull. The outer cover can introduce false acceptance if used alone. These bounds concern geometric approximation, not historical support or probability.

## 5. Experiment A — shared two-passage fixture

Use P={(-2,0),(2,0)}, s=r=0.5. The hull is a segment, and the extended hull is a capsule. Compare Algorithm 11 (centroid envelope radius 2.5), Algorithm 12 (two balls), and 13A. Synthetic domain labels deliberately treat the gap as invalid.

| Query | Reference label | 11 | 12 | 13A |
|---|---|---|---|---|
| (-2,0) | positive | yes | yes | yes |
| (2,0.5) | positive | yes | yes | yes |
| (2.5,0) | positive | yes | yes | yes |
| (0,0) | negative | yes | no | yes |
| (0,1) | negative | yes | no | no |
| (3,0) | negative | no | no | no |

Expected FAR: 2/3, 0, 1/3 respectively; FRR: zero for all. Denominators are the three negative and three positive labels respectively. If independent evidence instead qualifies the gap, the relative performance changes. Convexity is a modelling hypothesis, not a universal improvement.

## 6. Experiment B — interior coverage

Use the triangle (0,0),(4,0),(0,3), s=0.5. Its longest edge is 5. For n=2,4,8,16,32, the conservative h values are 2.5,1.25,0.625,0.3125,0.15625. Before deduplication the sample counts are 6,15,45,153,561. At n=16 the inner union covers H by the bound, but it need not cover the entire extended hull. Test the interior point (1,1), boundary (2,0), extended boundary (2,-0.5), and exterior (4,3). Also test a point not on the sampling lattice, e.g. (0.37,0.41). Compare direct, inner and outer results; never infer continuous coverage from a finite test grid alone.

## 7. Experiment C — hybrid qualification

For each query evaluate the inner union first. If yes, return yes; otherwise evaluate the outer union. If no, return no; otherwise fall back to direct geometry. The result must agree with 13A under the mathematical assumptions. Record inner hits, outer exclusions and fallback count separately. A production index may accelerate both unions, but construction cost and memory must be charged to the method. A large generated sample set can be more expensive than direct hull evaluation.

![Variable-size block index and boundary qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

## 8. Experiment D — sampled channel

Construct three aligned sections at u=0,1,2 by translating the triangle by (u,0). Evaluate q(u)=(1+u,1) at each section. All three sampled memberships are yes. Evaluate a second trajectory with q(1)=(5,3); the middle section is outside. Keep section identity and coordinate version in each result. Sampled acceptance does not establish containment between sections; continuous swept-region qualification is a separate method.

## 9. Runnable reference implementation

Save the following block as `convex_lab.py` and run `python3 convex_lab.py`. It uses no external packages. It is a laboratory reference, not a robust geometry library. The assertions test selected deterministic fixtures; grid checks are finite empirical checks, not proofs.

```python
import math

def dist(a,b):
    return math.hypot(a[0]-b[0], a[1]-b[1])

def cross(a,b,c):
    return (b[0]-a[0])*(c[1]-a[1])-(b[1]-a[1])*(c[0]-a[0])

def hull(points):
    p=sorted(set(tuple(x) for x in points))
    if not p or any(len(x)!=2 or not all(map(math.isfinite,x)) for x in p):
        raise ValueError('invalid passages')
    if len(p)==1: return p
    def half(seq):
        out=[]
        for x in seq:
            while len(out)>=2 and cross(out[-2],out[-1],x)<=0: out.pop()
            out.append(x)
        return out
    return half(p)[:-1]+half(reversed(p))[:-1]

def segdist(q,a,b):
    dx,dy=b[0]-a[0],b[1]-a[1]
    d=dx*dx+dy*dy
    if d==0: return dist(q,a)
    t=max(0,min(1,((q[0]-a[0])*dx+(q[1]-a[1])*dy)/d))
    return dist(q,(a[0]+t*dx,a[1]+t*dy))

def hd(q,H):
    if len(H)==1: return dist(q,H[0])
    if len(H)==2: return segdist(q,*H)
    edges=list(zip(H,H[1:]+H[:1]))
    if all(cross(a,b,q)>=0 for a,b in edges): return 0.0
    return min(segdist(q,a,b) for a,b in edges)

def samples(H,n):
    if not isinstance(n,int) or n<1: raise ValueError('invalid resolution')
    if len(H)==1: return H[:],0.0
    if len(H)==2:
        a,b=H
        return [(a[0]+i/n*(b[0]-a[0]),a[1]+i/n*(b[1]-a[1])) for i in range(n+1)],dist(a,b)/n
    G=set(); L=0.0
    for k in range(1,len(H)-1):
        a,b,c=H[0],H[k],H[k+1]
        L=max(L,dist(a,b),dist(b,c),dist(c,a))
        for i in range(n+1):
            for j in range(n+1-i):
                G.add((( (n-i-j)*a[0]+i*b[0]+j*c[0])/n,
                       ( (n-i-j)*a[1]+i*b[1]+j*c[1])/n))
    return sorted(G),L/n

def union(q,G,r):
    return any(dist(q,g)<=r for g in G)

def direct(q,H,s):
    if s<0 or not math.isfinite(s) or not all(map(math.isfinite,q)):
        raise ValueError('invalid query or extension')
    return hd(q,H)<=s

def hybrid(q,H,G,s,h):
    # Laboratory arithmetic only; production needs certified roundoff bounds.
    if union(q,G,s): return True,'inner'
    if not union(q,G,s+h): return False,'outer'
    return direct(q,H,s),'fallback'

def main():
    P=[(-2,0),(2,0)]; H=hull(P); s=.5
    Q=[(-2,0),(2,.5),(2.5,0),(0,0),(0,1),(3,0)]
    expected=[[1,1,1,1,1,0],[1,1,1,0,0,0],[1,1,1,1,0,0]]
    actual=[[dist(q,(0,0))<=2.5 for q in Q],
            [union(q,P,s) for q in Q],[direct(q,H,s) for q in Q]]
    assert actual==expected
    assert hull([(1,1),(1,1)])==[(1,1)]
    assert hull([(0,0),(1,0),(2,0)])==[(0,0),(2,0)]
    H=hull([(0,0),(4,0),(0,3)])
    assert direct((1,1),H,s) and direct((2,-.5),H,s)
    assert not direct((4,3),H,s)
    grid=[(i/4,j/4) for i in range(-4,21) for j in range(-4,17)]
    print('n,samples,h,inner,outer,fallback')
    for n in (2,4,8,16,32):
        G,h=samples(H,n); counts=dict(inner=0,outer=0,fallback=0)
        assert len(G)==(n+1)*(n+2)//2
        for q in grid:
            ref=direct(q,H,s); result,route=hybrid(q,H,G,s,h)
            assert result==ref,(n,q,route)
            assert not union(q,G,s) or ref
            assert not ref or union(q,G,s+h)
            counts[route]+=1
        print(n,len(G),h,*(counts[k] for k in ('inner','outer','fallback')),sep=',')
    for u in range(3):
        H=hull([(u,0),(u+4,0),(u,3)])
        assert direct((1+u,1),H,s)
        if u==1: assert not direct((5,3),H,s)
    print('All embedded assertions passed.')

if __name__=='__main__': main()
```

## 10. Evidence and residual records

Illustrative logical record; field names require final schema reconciliation with SPEC-001 and SPEC-005.

```yaml
passage_id: derived-triangle-1-1
origin: derived
source_passage_refs: [p0-v1, p1-v1, p2-v1]
interpolation_weights: [0.5, 0.25, 0.25]
section_position: [1.0, 0.75]
position_unit: m
qualification: not_evaluated
construction_method: triangle_lattice
resolution_n: 4
```

Record geometric membership separately from domain qualification and execution authorization. Distinguish geometric approximation residual (inner/outer disagreement), domain counterexample residual (convex gap rejected by independent evidence), resource residual (sample count or latency), and alignment residual. A union margin is not calibrated confidence. Generated hypothetical passages must not be relabelled observed; deterministic interpolation is derived evidence of the construction, not evidence that a trajectory actually crossed there.

## 11. CDE and granularity relay

A candidate resolution increase changes derived passages and index dependencies, not the underlying historical evidence. Rebuild or conservatively update affected certificates. Publish only after checking reference equivalence, independent domain labels, memory and query budgets. Preserve the prior snapshot for rollback. If a new observed passage changes the hull, invalidate affected triangulation and certificates; an apparently local observation can cause global hull changes. If convexity itself fails, refining the lattice cannot repair the model error: consider Algorithm 12, multiple convex subchannels, or a qualified branch. Reverse CCC asks which missing evidence would discriminate between convex and disconnected models; it does not create that evidence.

## 12. Conformance checklist

| ID | Fixture | Expected |
|---|---|---|
| C01 | Empty passage set | invalid input |
| C02 | Nonfinite coordinates | invalid input |
| C03 | Duplicate positions | stable hull; retain evidence IDs |
| C04 | Single point | ball after extension |
| C05 | Collinear points | segment |
| C06 | Triangle interior | yes |
| C07 | Extended boundary | yes under closed semantics |
| C08 | Exterior point | no |
| C09 | Negative extension | invalid input |
| C10 | Zero extension | direct hull semantics |
| C11 | n=0 | invalid resolution |
| C12 | Triangle sample count | (n+1)(n+2)/2 |
| C13 | Inner yes | reference yes |
| C14 | Outer no | reference no |
| C15 | Inner/outer disagreement | direct fallback or indeterminate |
| C16 | Derived sample provenance | not observed |
| C17 | Convex gap counterexample | domain rejection preserved |
| C18 | Three aligned sections | sampled membership only |
| C19 | Changed hull version | dependent index invalidated |
| C20 | Rejected candidate delta | published snapshot unchanged |

Only the embedded assertions are executed by the reference script; remaining items are proposed integration tests.

## 13. Performance and research relay

For m original points, the 2D monotone chain hull takes O(m log m) time. Direct evaluation here scans O(k) hull edges. A fan with k-2 triangles generates O(k n²) samples before deduplication, and naive union evaluation scans O(|G|). Indexing may reduce query cost at the expense of build, update and storage costs. Benchmark direct hull, naive union, indexed union and hybrid evaluation on identical query sets, recording construction time, query latency distribution, memory, fallback rate, update cost and reference disagreement. Use separate held-out domain labels for FAR/FRR; do not tune and test on the same labels. No speedup is claimed by this lab.

Research hypotheses: certified adaptive sampling can reduce cost relative to uniform sampling for suitable workloads; shared union/index components may reduce integration effort; residual-driven method switching may outperform resolution tuning alone when convexity is invalid. Each requires independent experiments. See [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md), [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md) and [EX-004](EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md).

## 14. Conclusion

Algorithm 13A provides a direct geometric reference. Algorithm 13B demonstrates a transformation from continuous convex geometry to discrete derived passages and reusable union computation. Their cooperation makes approximation, granularity and method choice explicit intelligence objects. Neither geometry nor derived samples establish domain validity. The next laboratory examines non-convex and multi-centre channels where convexity itself becomes a candidate method boundary.
