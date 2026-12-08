# EX-005 — Variable-size Block Index Lab

**Trajectory Channel Intelligence (TCI)** · v0.1.0  
**Status:** Executed synthetic reference experiment; specification-first engineering relay.

## 1. Purpose

This lab tests the Variable-size Block Index as a reusable computational primitive for cross-section membership. It follows EX-002 and EX-004 and operationalizes SPEC-004. The objective is to replace repeated continuous geometric calculations with certified discrete addressing wherever possible, without changing membership semantics. Boundary evaluation remains available in situ.

![Variable-size block index and boundary qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

Three paths are compared: native passage-union evaluation, adaptive quadtree descent, and a direct finest-cell hash directory referencing adaptive leaf certificates. The latter implements the proposed One-check Yes/No fast path under explicit addressing and coverage assumptions. This is not a claim that arbitrary variable-size spatial indexes provide constant-time lookup.

## 2. Shared fixture and semantics

Use two observed passage centers (-2,0) and (2,0), each with radius 0.5 m, in a common two-dimensional Euclidean cross-section. The synthetic region S is the union of their closed disks. The midpoint is outside; both centers and their disk boundaries are inside. The fixture tests computational equivalence to S, not whether S correctly models a real process.

The index root is [-4,4) × [-4,4) m. Each split creates four equal children; maximum depth D controls the smallest side length 8/2^D. Half-open ownership assigns each point to exactly one leaf. Certification uses the closed block enclosure, conservatively including its excluded upper faces. Queries outside the root use native geometry, unless a separately proven global exclusion certificate exists.

All queries and geometry parameters in the executed fixture are dyadic rational numbers represented exactly in binary floating point. The small squared-distance calculations here are exact; general floating-point inputs require conservative error bounds or exact predicates. Reject nonfinite coordinates, negative radii and incompatible coordinate systems at the service boundary. The minimal code assumes valid inputs.

## 3. Native reference and certification

Native membership is true iff at least one disk satisfies squared distance <= squared radius. For a block with lower corner (a,b) and width w, the minimum squared distance to a disk center (p,q) is

```
dmin2 = max(a-p,0,p-a-w)^2 + max(b-q,0,q-b-w)^2
```

The maximum squared distance is

```
dmax2 = max(abs(a-p),abs(a+w-p))^2 + max(abs(b-q),abs(b+w-q))^2
```

Certify INSIDE if any disk has dmax2 <= r². Certify OUTSIDE if every disk has dmin2 > r². Otherwise mark UNRESOLVED. The inside test is sufficient, not necessary: multiple disks may jointly cover a block without any single disk covering it. The outside test is exact in real arithmetic for a finite disk union and closed block. Tangency cannot certify outside.

An unresolved block is not necessarily a boundary-intersecting block. It means the selected certificate has not resolved membership uniformly. Refine it or invoke the native evaluator. Never interpret an absent index record as No.

## 4. Experiment A — Adaptive construction

Start with the root. Certify each block, stopping on a certificate or the depth budget. Only unresolved blocks are split. This produces a partition of variable-size leaves. The tree is a spatial instance of differential granularity organization, not a general implementation of all SI Differential Trees.

Tree descent computes the child quadrant at each level. A certified leaf returns a Boolean directly; an unresolved leaf delegates to the same native evaluator. By induction over the partition and soundness of each certificate, this preserves native membership for every valid query, subject to numerical correctness. Finite testing complements but does not replace this argument.

## 5. Experiment B — One-check directory

At depth D, each finest cell has integer address (floor((x+4)/w), floor((y+4)/w)). Populate a hash directory mapping every finest cell to the certificate of its owning adaptive leaf. This directory duplicates references or status values, not the underlying geometry. The example stores status values; production records should carry leaf identity and version.

The query path is coordinate normalization, root check, key calculation, one dictionary lookup, and optional native fallback. Expected dictionary lookup cost is O(1) under ordinary hashing assumptions; key calculation is O(d) in dimension d. This does not guarantee worst-case constant time or a single machine memory access. The directory requires 4^D entries in two dimensions even if the adaptive tree is small. A sparse directory needs an explicit missing-key policy. Level-key hashing is another candidate, but may require multiple probes.

## 6. Experiment C — Reproducible query workload

Use the Cartesian grid (i/32,j/32) for integers i,j from -128 through 127. There are 65,536 deterministic queries per depth. Compare both indexed paths against native membership. Count nodes, leaves, directory entries, certified direct decisions, unresolved fallbacks, and total tree node visits. The workload is uniform in space and dominated by exterior points; it is not a representative production workload.

### Executed results

| D | Nodes | Leaves | Directory entries | Direct | Fallback | Tree visits | Mismatches |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 21 | 16 | 16 | 32768 | 32768 | 196608 | 0 |
| 4 | 85 | 64 | 256 | 59392 | 6144 | 237568 | 0 |
| 6 | 341 | 256 | 4096 | 64384 | 1152 | 246272 | 0 |
| 8 | 1173 | 880 | 65536 | 65272 | 264 | 247968 | 0 |

262,144 query/depth combinations were checked against native geometry, using both indexed paths (524,288 indexed membership evaluations). All embedded assertions passed. Mismatch counts count a query once if either path differs. Tree and directory statuses were also asserted equal. No latency or actual memory measurement was performed. Entry counts are structural cost proxies, not byte measurements.

At depth 8 the directory contains approximately 74.5 entries per adaptive leaf. Fallback rate falls from 50% at depth 2 to 0.403% at depth 8, while tree visits per query rise from 3 to approximately 3.78. A direct directory can reduce address traversal but may incur cache and construction costs. With only two disks, native evaluation may still be faster.

## 7. Executable Python 3 reference

Save the following code as `lab005.py` and run `python3 lab005.py`. No third-party dependencies are required. The code is deliberately a small reference, not a production index or full SPEC-004 implementation.

```python
from dataclasses import dataclass
from itertools import product
from time import perf_counter

BALLS = ((-2.,0.,.5),(2.,0.,.5))
LO, SIDE = -4., 8.

def native(x,y,balls=BALLS):
    return any((x-a)**2+(y-b)**2 <= r*r for a,b,r in balls)

def certify(x,y,w,balls=BALLS):
    bounds=[]
    for a,b,r in balls:
        low=max(x-a,0,a-x-w)**2+max(y-b,0,b-y-w)**2
        high=max(abs(x-a),abs(x+w-a))**2+max(abs(y-b),abs(y+w-b))**2
        bounds.append((low,high,r*r))
    if any(hi<=rr for lo,hi,rr in bounds): return 'inside'
    if all(lo>rr for lo,hi,rr in bounds): return 'outside'
    return 'unresolved'

@dataclass
class Node:
    status: str
    children: tuple=()

def build(x,y,w,depth,limit,balls=BALLS):
    s=certify(x,y,w,balls)
    if s!='unresolved' or depth==limit: return Node(s)
    h=w/2
    return Node(s,tuple(build(x+i*h,y+j*h,h,depth+1,limit,balls)
                        for j in range(2) for i in range(2)))

def counts(n):
    if not n.children: return (1,1)
    c=[counts(k) for k in n.children]
    return (1+sum(a for a,b in c),sum(b for a,b in c))

def locate(n,x,y):
    a=b=LO; w=SIDE; visits=1
    while n.children:
        w/=2; i=int(x>=a+w); j=int(y>=b+w)
        a+=i*w; b+=j*w; n=n.children[2*j+i]; visits+=1
    return n.status,visits

def in_root(x,y): return LO<=x<LO+SIDE and LO<=y<LO+SIDE

def directory(n,depth):
    out={}; size=2**depth
    def fill(node,i,j,k):
        if not node.children:
            for a,b in product(range(i,i+k),range(j,j+k)):
                out[a,b]=node.status
        else:
            h=k//2
            for q,child in enumerate(node.children):
                fill(child,i+(q%2)*h,j+(q//2)*h,h)
    fill(n,0,0,size)
    return out

def lookup(d,depth,x,y):
    w=SIDE/(2**depth)
    return d.get((int((x-LO)/w),int((y-LO)/w)),'unresolved')

def evaluate(status,x,y,balls=BALLS):
    return native(x,y,balls) if status=='unresolved' else status=='inside'

def run():
    queries=[(i/32,j/32) for i in range(-128,128) for j in range(-128,128)]
    truth=[native(x,y) for x,y in queries]
    print('depth,nodes,leaves,entries,direct,fallback,visits,mismatches')
    for depth in (2,4,6,8):
        n=build(LO,LO,SIDE,0,depth); d=directory(n,depth)
        direct=visits=errors=0
        for (x,y),expected in zip(queries,truth):
            s,v=locate(n,x,y); t=lookup(d,depth,x,y)
            assert s==t
            direct+=s!='unresolved'; visits+=v
            errors+=evaluate(s,x,y)!=expected or evaluate(t,x,y)!=expected
        assert errors==0
        print(depth,*counts(n),len(d),direct,len(queries)-direct,visits,errors,sep=',')
    assert certify(-2.125,-.125,.25)=='inside'
    assert certify(-.25,-.25,.5)=='outside'
    assert certify(-1.5,-.125,.25)=='unresolved'
    assert native(-1.5,0) and not native(-1.5,.125)
    assert not in_root(4,0)
    assert evaluate('unresolved',-2,0)
    # Verify expansion preserves certified inside blocks on a dyadic grid.
    expanded=BALLS+((0.,2.,.5),)
    for i,j in product(range(32),repeat=2):
        x,y=LO+i*.25,LO+j*.25
        if certify(x,y,.25)=='inside': assert certify(x,y,.25,expanded)=='inside'
    print('All embedded assertions passed.')

if __name__=='__main__': run()
```

## 8. Experiment D — Boundary and missing-address behavior

The block with lower corner (-2.125,-0.125) and side 0.25 is certified inside. The block with lower corner (-0.25,-0.25) and side 0.5 is certified outside. The block with lower corner (-1.5,-0.125) and side 0.25 is unresolved: (-1.5,0) belongs to the closed disk, but (-1.5,0.125) does not. The embedded assertions test these cases.

A production wrapper must validate the coordinate frame, root ownership and snapshot identity before calling `locate` or `lookup`. Outside-root queries and missing directory entries must fall back to native geometry or return indeterminate if native evaluation is unavailable. The reference lookup returns unresolved for missing keys; it does not implement version checks. The root upper face (4,0) is outside the half-open root, not necessarily outside the modeled region in general.

## 9. Experiment E — Incremental CDE evolution

Add a third qualified candidate disk at (0,2) with radius 0.5. This is a pure expansion of the modeled region. Every old INSIDE certificate remains semantically sound. Old OUTSIDE certificates must be reconsidered if the added disk intersects their closed enclosures. Old unresolved leaves may become certified inside. The reference checks preservation of inside certificates over a 32 × 32 grid of quarter-meter blocks; it does not implement an incremental update engine.

For a pure contraction, old OUTSIDE certificates remain sound while INSIDE certificates require reconsideration. For a mixed change, neither reuse rule applies globally without a proof of local containment. If a radius changes, consider both old and new influence regions in dependency localization. Changes in coordinate frame, alignment, boundary convention, numerical policy or plugin semantics may invalidate certificates beyond the local geometric delta.

Proposed incremental workflow:

1. Pin the published section, plugin, index and evidence versions.
2. Localize affected leaves using the delta's conservative bounding region.
3. Recompute affected certificates and refine or coarsen as appropriate.
4. Update directory entries for changed leaf ownership or certificates.
5. Compare the candidate against a full rebuild and native reference, including independent regression cases.
6. Publish a coherent snapshot atomically only after qualification; retain the previous snapshot for recovery.

Coarsening requires a sound parent certificate, not merely a majority of child statuses. Four certified children of identical status covering the parent can establish the corresponding set relation, provided their enclosures and semantics cover the parent. A rollback restores a coherent versioned index/geometry pair; it does not reverse external actions.

## 10. Cost model and benchmark protocol

Let m be passage count, N visited construction nodes, L leaves, Q queries, F unresolved queries, and D maximum depth. For this naive disk scan, native query worst-case cost is O(m); construction is O(Nm); tree addressing is O(D) worst-case; directory construction and storage are O(4^D) in 2D; directory lookup is expected O(1) after addressing. Both indexed methods incur O(Fm) fallback work. Early exits and spatial distribution change actual costs. The reference stores both representations simultaneously for comparison.

For a future benchmark, measure build time, directory materialization time, update time, peak allocated bytes, resident memory, query throughput and p50/p95/p99 latency separately. Use identical queries, fixed seeds, warm-up, repeated runs, environment metadata and separate cold/warm cache conditions. Include native early-exit baselines and a conventional spatial index such as a bounding-volume hierarchy. Vary passage count, dimension, overlap, query locality, boundary density and update frequency. Include a boundary-heavy workload and an inside-heavy workload; uniform exterior-heavy queries alone can exaggerate the value of exclusion certificates. Report build amortization and break-even query count only from measured costs.

## 11. Growing Granularity Intelligence

The index is itself a method object. A candidate policy chooses maximum depth, local refinement budget, addressing strategy and certificate method. A useful objective is to minimize measured build plus query plus update cost under memory and correctness constraints. Do not combine unlike units without an explicit normalization or resource policy. Correctness is a hard constraint, not a weighted penalty that can be traded for speed.

Local residuals include repeated fallback, excessive directory expansion, stale certificates, numerical uncertainty and disagreement with native geometry. The last is a correctness failure requiring isolation and diagnosis, not ordinary tuning feedback. High fallback frequency may motivate refinement; high memory cost may motivate coarsening or tree addressing. Query distributions can shift, so a policy learned on one workload requires independent qualification on another.

Forward CCC maps a candidate granularity policy to expected resource use and qualification behavior. Reverse CCC starts from a target fallback budget and memory limit, then searches for admissible policies. For example, on this fixture D=6 meets a 2% fallback limit with 4096 directory entries, whereas D=8 meets a 0.5% limit but exceeds a 4096-entry directory budget. These are fixture-specific observations, not universal depth rules. A mixed directory/tree strategy or local adaptive addressing is a future method candidate.

## 12. Evidence and result records

Illustrative logical record (field names are local candidates to reconcile with SPEC-001 and SPEC-005):

```yaml
experiment_id: EX-005
origin: generated
fixture_kind: synthetic
section_ref: synthetic-pair@1
plugin_ref: passage-union-reference@1
index_ref: adaptive-dyadic@1
coordinate_unit: m
max_depth: 6
query_count: 65536
leaf_count: 256
directory_entries: 4096
fallback_count: 1152
membership_mismatch_count: 0
qualification_scope: computational_equivalence_on_fixture
qualification_status: qualified
production_performance_status: not_evaluated
domain_qualification: not_evaluated
execution_authorization: not_evaluated
```

The generated fixture is not observed domain evidence. A successful test record is evidence of this computation on this fixture only. Geometric membership, domain qualification and execution authorization remain independent. Index status must not be interpreted as confidence.

## 13. Conformance checklist

| ID | Test | Status |
|---|---|---|
| C01 | Inside certificate on contained block | Executed |
| C02 | Outside certificate on disjoint block | Executed |
| C03 | Unresolved boundary block | Executed |
| C04 | Closed disk tangency accepted | Executed |
| C05 | Nearby exterior point rejected | Executed |
| C06 | Root upper face excluded from ownership | Executed |
| C07 | Native fallback for unresolved status | Executed |
| C08–C11 | Tree and directory agreement at D=2,4,6,8 | Executed |
| C12–C15 | Native agreement at D=2,4,6,8 | Executed |
| C16 | Expansion preserves inside certificates on test grid | Executed |
| C17 | Missing-key service fallback | Proposed |
| C18 | Outside-root service fallback | Proposed |
| C19 | Invalid/nonfinite input rejection | Proposed |
| C20 | Conservative floating-point certification | Proposed |
| C21 | Joint coverage by multiple disks | Proposed |
| C22 | Incremental update equals full rebuild | Proposed |
| C23 | Contraction certificate reuse | Proposed |
| C24 | Stale version rejection and rollback | Proposed |
| C25 | Concurrent publication consistency | Proposed |
| C26 | Independent workload and performance benchmark | Proposed |

## 14. Research hypotheses and limitations

H-005A: Conservative adaptive certificates reduce native evaluations while preserving membership under qualified arithmetic and addressing. H-005B: Direct directories outperform tree descent in some query-heavy workloads after construction and memory costs are accounted for. H-005C: Residual-driven local refinement outperforms fixed maximum-depth policies under matched correctness and resource budgets. H-005D: Incremental certificate reuse reduces update costs relative to full rebuilding under localized qualified deltas.

The executed experiment supports only the fixture-level computational equivalence and fallback-count observations. It does not establish runtime speedup, general numerical robustness, cross-domain transfer or learning effectiveness. Quadtrees, spatial hashing and bounding-box certification are established techniques; the research contribution proposed here is their integration with CCC-based channels, explicit qualification, reversible evolution and learnable granularity policies.

## 15. Research navigation

- [TCI-005 — Variable-size Block Index and Hybrid Qualification](../papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md)
- [TCI-011 — Discrete-Continuous Hybrid Structural Computation](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md)
- [SPEC-003 — Cross-section Computation Plugin Interface](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [SPEC-004 — Variable-size Block Index and Boundary Evaluation](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md)
- [SPEC-007 — Incremental Channel Evolution and Rollback](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [SPEC-008 — Method Selection and Learning Interface](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EX-006 — Unaligned Trajectory Cross-section Lab](EX-006-Unaligned-Trajectory-Cross-section-Lab.md)

The central relay is to learn not only the geometry of experience, but also where, when and at what granularity computation should occur. Discrete addressing and continuous qualification cooperate as complementary perspectives of the same region.
