# EX-006 — Unaligned Trajectory Cross-section Lab

**Trajectory Channel Intelligence (TCI) | v0.1.0**  
**Status:** Executable synthetic laboratory; proposed integration contract  
**Dependencies:** SPEC-001, SPEC-002, SPEC-003, SPEC-005; EX-001–005

## 1. Purpose

Historical trajectories rarely share sampling times, sample counts, spatial positions or event boundaries. This lab demonstrates how to extract comparable passages without equating sample indices. It separates alignment, extraction and cross-section construction into independently replaceable computing primitives. The reference implementation uses Python 3 standard library only.

![Trajectory alignment and cross-section extraction](../figures/Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png)

## 2. Structural model

A trajectory is an ordered sequence of CCC occurrences, each retaining an identity, position, optional timestamp, context and native evidence reference. A shared coordinate `u` can represent time, arc length, normalized progress or a qualified event stage. Alignment establishes a partial correspondence from `u` to a native sample or segment. Extraction produces a passage with provenance. Construction consumes eligible passages and builds a cross-section using Algorithm 11, 12, 13 or another registered plugin.

These operations must not be conflated. Equal normalized progress is not necessarily equal physical position, time or semantic state. A geometric plane can be crossed multiple times. A missing crossing is not a negative membership label.

## 3. Experiment A — Common-coordinate interpolation

Use two trajectories with unequal sample counts and timestamps:

| Trajectory | Native samples (time, x, y) |
|---|---|
| A | (0,0,0), (2,2,2) |
| B | (0,0,2), (0.5,0.5,2), (2,2,2) |

At shared time 1, A yields (1,1), B yields (1,2). For adjacent times `a < u < b`, interpolate with `lambda=(u-a)/(b-a)`. Retain both source sample identities and lambda. Exact native samples retain observed origin; interpolated passages have derived origin. Neither origin establishes domain qualification.

At time 3, neither trajectory has support. Return `insufficient_evidence`, not extrapolation or geometric No. Reject non-increasing time coordinates in this MVP; repeated timestamps require a separate policy.

## 4. Experiment B — Geometric section extraction

For reference position q and unit normal n, define the section H by `(p-q)·n=0`. For endpoints a and b with signed offsets da and db of opposite signs, the segment intersection is `lambda=da/(da-db)`. In this lab H is x=1, with section-local coordinate y.

| Trajectory | Native positions | Expected crossing y |
|---|---|---|
| A | (0,0), (2,2) | 1 |
| B | (0,2), (0.5,2), (2,2) | 2 |
| C | (0,3), (2,3), (0,4) | 3, 3.5 |
| D | (0,5), (0.5,5) | none |
| E | (1,6), (1,7) | coplanar interval |

A and B demonstrate unequal sampling. C demonstrates multiple visits and opposite crossing directions. D has no crossing within the recorded support. E has infinitely many points on the plane; the MVP reports ambiguity instead of inventing a representative point.

## 5. Experiment C — Direction and endpoint policies

Direction is the sign of the segment displacement along the plane normal. Retain all proper crossings by default; a positive-only policy selects C's first crossing, and a negative-only policy selects its second. Direction filtering is a perspective, not deletion of native evidence.

An exact plane vertex shared by adjacent segments is recorded once per occurrence. If adjacent segments approach and leave on the same side, classify it as a touch; if they are on opposite sides, classify it as a crossing. A trajectory endpoint on the plane has incomplete directional evidence. Coplanar intervals are reported separately and are not converted into isolated crossings. Repeated visits to the same position at different native occurrences remain distinct.

## 6. Experiment D — Channel construction and qualification

Use only A and B's extracted passages, with local section positions 1 and 2 and configured influence radius 0.25. For this synthetic fixture, the lab explicitly admits these derived passages for geometric construction only.

Algorithm 12 constructs the union of closed intervals [0.75,1.25] and [1.75,2.25]. Query 1.1 is inside; 1.5 is outside; 2.25 is on the included boundary. Algorithm 11, with centroid 1.5, base radius 0.5 and extension 0.25, accepts all three. This is a difference in model semantics, not an extraction error. If 1.5 is independently labelled invalid, the global envelope produces a false acceptance for this fixture.

An empty eligible passage set is insufficient evidence for construction. It must not silently become an empty region with a definitive No for every query.

## 7. Executable reference implementation

Save the following block as `ex006.py` and run `python3 ex006.py`. No third-party libraries are required. Exact floating-point comparisons are used only for these controlled fixtures; production implementations require a numerical policy.

```python
from math import isclose


def at_time(samples, u):
    if not samples or any(b[0] <= a[0] for a,b in zip(samples,samples[1:])):
        return 'invalid_input', None
    for i,(t,x,y) in enumerate(samples):
        if u == t:
            return 'extracted', ((x,y), 'observed', (i,), None)
    for i,(a,b) in enumerate(zip(samples,samples[1:])):
        if a[0] < u < b[0]:
            w = (u-a[0])/(b[0]-a[0])
            p = tuple(a[k]+w*(b[k]-a[k]) for k in (1,2))
            return 'extracted', (p,'derived',(i,i+1),w)
    return 'insufficient_evidence', None


def extract(points, section=1):
    if not points:
        return 'insufficient_evidence', [], []
    d = [p[0]-section for p in points]
    hits, intervals = [], []
    for i,(a,b) in enumerate(zip(points,points[1:])):
        da,db = d[i:i+2]
        if da == db == 0:
            intervals.append((i,i+1))
        elif da*db < 0:
            w = da/(da-db)
            hits.append(dict(y=a[1]+w*(b[1]-a[1]), origin='derived',
                             source=(i,i+1), parameter=w,
                             direction=1 if db>da else -1, kind='crossing'))
    for i,p in enumerate(points):
        if d[i] != 0:
            continue
        left = d[i-1] if i else None
        right = d[i+1] if i+1<len(d) else None
        if left == 0 or right == 0:
            continue
        kind, direction = 'endpoint', None
        if left is not None and right is not None:
            if left*right < 0:
                kind, direction = 'crossing', 1 if right>left else -1
            else:
                kind = 'touch'
        hits.append(dict(y=p[1], origin='observed', source=(i,),
                         parameter=None, direction=direction, kind=kind))
    hits.sort(key=lambda h:h['source'][0]+(h['parameter'] or 0))
    status = 'ambiguous' if intervals else ('extracted' if hits else 'no_crossing')
    return status,hits,intervals


def union_eval(centers, radius, x):
    if not centers:
        return 'insufficient_evidence', None
    residual = min(abs(x-c)-radius for c in centers)
    return ('yes' if residual<=0 else 'no'), residual


def envelope_eval(centers, extension, x):
    if not centers:
        return 'insufficient_evidence', None
    c = sum(centers)/len(centers)
    r = max(abs(p-c) for p in centers)+extension
    residual = abs(x-c)-r
    return ('yes' if residual<=0 else 'no'), residual


def run():
    A=[(0,0,0),(2,2,2)]
    B=[(0,0,2),(.5,.5,2),(2,2,2)]
    assert at_time(A,1)[1][0]==(1,1)
    assert at_time(B,1)[1][0]==(1,2)
    assert at_time(B,.5)[1][1]=='observed'
    assert at_time(A,1)[1][1]=='derived'
    assert at_time(A,3)[0]=='insufficient_evidence'
    assert at_time([(0,0,0),(0,1,1)],0)[0]=='invalid_input'
    paths={'A':[(0,0),(2,2)],'B':[(0,2),(.5,2),(2,2)],
           'C':[(0,3),(2,3),(0,4)],'D':[(0,5),(.5,5)],
           'E':[(1,6),(1,7)]}
    results={k:extract(v) for k,v in paths.items()}
    assert [h['y'] for h in results['A'][1]]==[1]
    assert [h['y'] for h in results['B'][1]]==[2]
    assert [h['y'] for h in results['C'][1]]==[3,3.5]
    assert [h['direction'] for h in results['C'][1]]==[1,-1]
    assert results['D'][0]=='no_crossing'
    assert results['E'][0]=='ambiguous' and results['E'][2]==[(0,1)]
    assert extract([])[0]=='insufficient_evidence'
    v=extract([(0,0),(1,1),(2,2)])[1]
    assert len(v)==1 and v[0]['kind']=='crossing' and v[0]['origin']=='observed'
    assert extract([(0,0),(1,1),(0,2)])[1][0]['kind']=='touch'
    assert extract([(1,0),(2,1)])[1][0]['direction'] is None
    assert len(extract([(0,0),(2,0),(0,0)])[1])==2
    centers=[results[k][1][0]['y'] for k in ('A','B')]
    assert union_eval(centers,.25,1.1)[0]=='yes'
    assert union_eval(centers,.25,1.5)[0]=='no'
    assert union_eval(centers,.25,2.25)==('yes',0)
    assert envelope_eval(centers,.25,1.5)[0]=='yes'
    assert union_eval([], .25,1)[0]=='insufficient_evidence'
    # Resampling along the same straight segment preserves its intersection.
    assert isclose(extract([(0,0),(.3,.3),(2,2)])[1][0]['y'],1)
    for k,(status,hits,intervals) in results.items():
        print(k,status,[(h['y'],h['direction']) for h in hits],intervals)
    for x in (1.1,1.5,2.25):
        print('query',x,union_eval(centers,.25,x)[0],envelope_eval(centers,.25,x)[0])
    print('All embedded assertions passed.')

if __name__=='__main__':
    run()
```

## 8. Experiment E — Perspective mismatch

A time-aligned passage and a plane-aligned passage can coincide in the fixtures above because x=t. This is deliberately not assumed in general. For trajectory F with samples (time,x,y)=(0,0,0),(4,2,2), time 1 yields (0.5,0.5), while plane x=1 yields (1,1) at time 2. The two extraction results answer different questions. A caller must specify the intended perspective and must not merge incompatible sections by matching numeric coordinate values alone.

Normalized progress also changes if a trajectory is extended. Arc-length normalization is undefined for a zero-length trajectory unless a policy is supplied. Event alignment requires a qualified event correspondence; missing or repeated events must remain unresolved or retain multiple candidates.

## 9. Evidence and residual record

Illustrative logical record (not a finalized serialization schema):

```yaml
passage_id: B-plane1-visit1
trajectory_ref: B@1
section_ref: plane-x1@1
alignment_ref: spatial-frame@1
source_samples: [B-1, B-2]
segment_parameter: 0.3333333333333333
position: [1, 2]
section_position: [2]
position_unit: m
origin: derived
extraction_plugin: linear-plane-intersection@0.1.0
crossing_kind: crossing
direction: positive
qualification: not_evaluated
uncertainty:
  interpolation_error_bound: null
  bound_status: unknown
```

The segment parameter is relative to B's second and third samples. A straight-segment model does not establish the true intervening physical path. Distinguish interpolation error, sampling gaps, correspondence ambiguity, numerical uncertainty and geometric membership residual. None is automatically a calibrated confidence score.

## 10. Two-Ways CCC and active observation

Forward computation asks which passages are compatible with a section definition and which region they support. Reverse computation asks what evidence is required to qualify a desired section or resolve an ambiguity. For a missing crossing, possible actions include extending observation, checking coordinate transforms, selecting a different reference plane or requesting event evidence. For a multiple crossing, direction, visit identity, time or context may distinguish the intended occurrence. These are candidate observation requests, not fabricated observations.

## 11. Incremental evolution and rollback

Appending a native sample can create a new crossing or turn an endpoint into a qualified crossing or touch. A correction can invalidate an existing passage. A changed reference plane or normalized progress denominator may invalidate many passages. Record the dependency chain from native samples and alignment version to passages, cross-sections, indexes and graph edges. Stage changes in an isolated CDE candidate, re-extract affected passages, compare against full recomputation, qualify independently and publish a new immutable snapshot. Rollback restores a qualified historical configuration under current constraints; it does not undo external actions.

## 12. Complexity and capability boundaries

For N native samples in d dimensions, scanning a trajectory for one plane costs O(Nd) arithmetic. For K arbitrary planes, a straightforward scan costs O(KNd). For monotone time coordinates and sorted queries, a two-pointer scan can reduce alignment traversal to O(N+K), excluding coordinate arithmetic and output. The reference code uses linear scans for clarity, not a performance claim. Loops, tangencies, coplanar intervals, uncertain geometry, nonlinear interpolation and high-dimensional encoded spaces require additional policies. An embedding's Euclidean geometry must be independently justified for its downstream task.

## 13. Conformance and validation plan

The embedded assertions cover unequal sampling, exact and interpolated origins, missing support, duplicate timestamps, multiple visits, opposite directions, no crossing, coplanarity, vertex deduplication, touch, endpoint ambiguity, repeated spatial visits, closed boundary membership, empty evidence and straight-line resampling invariance.

Additional proposed integration tests (not executed by this script):

| ID | Fixture | Required behavior |
|---|---|---|
| I01 | incompatible units | reject or explicitly transform |
| I02 | incompatible frame versions | reject or re-align |
| I03 | time versus plane perspective | retain distinct section identities |
| I04 | missing event correspondence | unresolved |
| I05 | repeated event | retain candidates or qualify selection |
| I06 | zero-length normalized path | explicit undefined policy |
| I07 | near-coplanar numerical case | apply declared tolerance policy |
| I08 | corrected native sample | invalidate dependent certificates |
| I09 | appended sample at endpoint | reclassify affected occurrence |
| I10 | stale candidate publication | reject or rebase and requalify |
| I11 | rollback | preserve lineage and current constraints |
| I12 | index versus native geometry | equivalent membership under same semantics |

## 14. Growing method intelligence

The method registry should distinguish time alignment, progress alignment, event alignment, geometric extraction and region construction. Capability boundaries include monotonicity, interpolation assumptions, dimensionality, ambiguity handling and cost. A residual can trigger parameter adjustment, a new alignment perspective, a different extraction plugin or active evidence collection. Do not learn a more permissive geometry merely to hide an alignment failure.

Proposed hypotheses:

- H-EX006-A: shared-coordinate extraction reduces sampling-index artifacts relative to index matching on controlled resampling fixtures.
- H-EX006-B: retaining multiple visits and explicit ambiguity reduces false qualification compared with unconditional first-crossing selection.
- H-EX006-C: dependency-local re-extraction preserves full-rebuild results while reducing work for localized updates; global coordinate changes may defeat this advantage.

Test with independent trajectory-level splits, known continuous reference paths, sampling perturbations and separately measured extraction error, membership error, ambiguity rate, update cost and memory. These hypotheses remain open beyond the deterministic fixtures.

## 15. Integration and relay

Read [TCI-003](../papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md), [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md), [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md) and [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md). Feed qualified passages into [EX-002](EX-002-Observed-Passage-Union-Lab.md) and [EX-005](EX-005-Variable-size-Block-Index-Lab.md). The next lab, [EX-007](EX-007-Channel-Selection-and-Switching-Lab.md), extends qualification to prospective channel selection and transitions.

The central result is architectural: alignment and extraction are independent, evidence-preserving computing primitives. Their outputs enable cross-section construction without requiring identical sampling grids. The lab does not establish production robustness, domain validity or performance superiority.
