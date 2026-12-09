# EX-001 — Centroid-Radius Channel Lab

**Trajectory Channel Intelligence (TCI)**  
Version: v0.1.0 | Status: Proposed reproducible laboratory example  
Algorithm family: Algorithm 11 — Centroid-Radius Cross-section

![Three cross-section construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

## 1. Purpose

This lab develops the smallest useful end-to-end TCI computation: construct a channel from aligned historical CCC trajectories and evaluate a new trajectory against its cross-sections. It uses the centroid of historical passages, their maximum radial distance, and a configurable extension margin. The resulting model is a coarse geometric envelope, not a proof of process validity.

The lab establishes a baseline for subsequent passage-union, convex-region, indexing, switching and method-learning experiments. All data are synthetic. No external domain dataset, trained model, LLM or spatial database is required.

## 2. Learning objectives

- Preserve native CCC identity while extracting a geometric position perspective.
- Build and evaluate a cross-section through a common plugin contract.
- Distinguish geometric membership, domain qualification and execution authorization.
- Identify overgeneralization through independent counterexamples.
- Observe how a margin and new passages affect capability boundaries.
- Record residuals and propose, rather than automatically publish, structural changes.

## 3. Mathematical model

For aligned section coordinate `u`, let the historical passage positions be $P_u=\{p_1,\ldots,p_m\}$ in a Euclidean section space of dimension $d$. For nonempty finite input and a finite nonnegative extension $s$:

$$C_u=\frac{1}{m}\sum_{j=1}^m p_j,$$

$$R_u=\max_j\|p_j-C_u\|_2,$$

$$S_u=\{x:\|x-C_u\|_2\le R_u+s\}.$$

The radial margin is

$$\Delta_u(x)=\|x-C_u\|_2-(R_u+s).$$

In exact arithmetic, membership is Yes iff the margin is nonpositive. A positive margin indicates geometric exclusion, not necessarily an invalid process. For this ball model the margin is the signed radial distance to the boundary (with the usual degenerate singleton interpretation when radius is zero). It is not a calibrated probability or a domain loss.

Every construction passage is inside the envelope by definition. This is a construction invariant, not independent evidence of generalization. The centroid need not be an observed passage. The envelope may include regions with no historical support.

## 4. Native CCC and section perspective

Use a synthetic progress coordinate `u` with three stations 0, 1 and 2. Each native occurrence contains a CCC reference, trajectory identity, progress, position, context and provenance. The section position is a two-dimensional transverse coordinate in metres. The lab assumes the section coordinate frames have already been aligned; it does not infer alignment from sample indices. A physical embedding could be `(u, x, y)` with `u` a longitudinal coordinate, but here progress is dimensionless.

| Trajectory | u=0 | u=1 | u=2 |
|---|---|---|---|
| T1 | (-1,0) | (-2,0) | (-1,1) |
| T2 | (1,0) | (2,0) | (1,1) |

Each position denotes a separate occurrence. Equal positions at different stations do not imply equal CCC identities. All passages are synthetic observations for the purposes of this fixture, not real-world observations.

```yaml
passage_id: P-T1-U1
trajectory_ref: T1@1
section_ref: U1@1
alignment_ref: ALIGN-LAB@1
source_samples: [CCC-T1-U1@1]
section_position: [-2.0, 0.0]
position_unit: m
origin: observed
qualification: not_evaluated
```

This illustrative record is a logical mapping to SPEC-001 and SPEC-002, not a certified serialization schema. The origin label describes the role of the record within the synthetic experiment.

## 5. Experiment A — Construct the channel

Use `s = 0.5 m` at every station. Expected analytic results:

| Station | Centroid | R (m) | Effective radius (m) |
|---|---|---:|---:|
| 0 | (0,0) | 1 | 1.5 |
| 1 | (0,0) | 2 | 2.5 |
| 2 | (0,1) | 1 | 1.5 |

Store one immutable model per station and bind it to the alignment, evidence set, plugin version, configuration and coordinate frame. Do not pool all station positions into a single centroid.

## 6. Experiment B — Evaluate an independent section fixture

At station 1 use the following independently stipulated synthetic labels. These labels define the test task, not a universal law of valid trajectories. They coincide with two local passage neighbourhoods of radius 0.5 m for this fixture only.

| Query | Reference label | Expected Algorithm 11 | Radial margin (m) |
|---|---|---|---:|
| (-2,0) | Yes | Yes | -0.5 |
| (2,0.5) | Yes | Yes | sqrt(4.25)-2.5 |
| (2.5,0) | Yes | Yes | 0 |
| (0,0) | No | Yes | -2.5 |
| (0,1) | No | Yes | -1.5 |
| (3,0) | No | No | 0.5 |

Expected confusion counts: TP=3, TN=1, FP=2, FN=0. FAR=FP/(FP+TN)=2/3; FRR=FN/(FN+TP)=0. Accuracy=4/6. These are fixture-specific analytic expectations, not measured generalization performance. One positive query repeats a construction location and therefore is a sanity check rather than a novel-location test; report it separately when evaluating held-out generalization.

The two false acceptances illustrate the difference between envelope membership and reference qualification. The central gap has no stipulated valid support even though it lies deep inside the ball.

## 7. Experiment C — Evaluate complete sampled trajectories

| Candidate | u=0 | u=1 | u=2 | Expected sampled membership |
|---|---|---|---|---|
| Q1 | (1,0) | (2,0.5) | (1,1) | Yes |
| Q2 | (0,0) | (3,0) | (0,1) | No |
| Q3 | (0,0) | missing | (0,1) | Indeterminate |
| Q4 | (0,0) | (0,0) | (0,1) | Yes |

Aggregate required station results with three-valued conjunction: any definite No yields No; all Yes yields Yes; otherwise Indeterminate. Invalid inputs or incompatible frames are reported separately as operation failures. Q4 demonstrates that sampled membership alone cannot establish domain qualification. Missing station evidence is not a negative geometric observation.

A sampled Yes does not guarantee continuous containment between stations. Such a guarantee would require a specified interpolation or swept-region model and additional checks. Do not extrapolate beyond the supported station range.

## 8. Experiment D — Margin sensitivity

Hold the station-1 construction data fixed and vary `s` over 0, 0.25, 0.5 and 1 m. Expected counts on the six queries from Experiment B:

| s (m) | TP | FP | TN | FN |
|---:|---:|---:|---:|---:|
| 0 | 1 | 2 | 1 | 2 |
| 0.25 | 2 | 2 | 1 | 1 |
| 0.5 | 3 | 2 | 1 | 0 |
| 1 | 3 | 3 | 0 | 0 |

Increasing a nonnegative margin with a fixed centroid and radius cannot remove accepted points. The central gap remains accepted for every nonnegative margin. Parameter learning alone cannot repair this particular representational limitation. If selecting a margin using these labels, evaluate the chosen configuration on a new independent set; do not report the tuning set as a holdout.

## 9. Experiment E — New passage and candidate evolution

### E1 — Envelope expansion and false acceptance

At station 1, propose a new passage `(4,0)` while retaining the old two passages. The candidate centroid becomes `(4/3,0)`, the maximum distance is `10/3 m`, and the effective radius is `23/6 m` for `s=0.5 m`.

The query `(3,0)` changes from No to Yes, although its reference label remains No. The old boundary point `(-2.5,0)` remains accepted: its distance to the new centroid equals `23/6 m`. Indeed, the old ball is contained in this particular candidate ball, since the center displacement plus the old radius equals the new radius. This collinear example is an expansion witness, not a non-monotonicity witness.

### E2 — Non-monotonic evolution under centroid recomputation

Independently start from the same original passages `(-2,0)` and `(2,0)` and the same extension `s=0.5 m`. Do not accumulate the E1 passage. Add the non-collinear passage `(0,1)` instead.

The original center and effective radius are $(0,0)$ and $5/2$ m. The candidate center and effective radius are

$$C'=(0,1/3),\qquad R'+s=\frac{\sqrt{37}}{3}+\frac12\approx2.527588\ \mathrm{m}.$$

The maximum distance is attained at both original passages; the new passage is only $2/3$ m from the candidate center. All three construction passages remain accepted.

For the old boundary query $q=(0,-5/2)$, the original radial margin is zero, whereas the candidate radial margin is

$$\Delta'(q)=\frac{17}{6}-\left(\frac{\sqrt{37}}{3}+\frac12\right)=\frac{7-\sqrt{37}}{3}\approx0.305746\ \mathrm{m}>0.$$

Thus the old model returns Yes and the candidate returns No. Conversely, `(0,2.75)` is outside the old model but inside the candidate. The two accepted regions are not nested, even though the effective radius increases and the construction passage set grows.

| Query | Original | E1 candidate | E2 candidate |
|---|---|---|---|
| (-2.5,0) | Yes | Yes | Yes |
| (3,0) | No | Yes | No |
| (0,-2.5) | Yes | Yes | No |
| (0,2.75) | No | Yes | Yes |

These are geometric membership results, not independent domain labels. In particular, loss of previously accepted membership is a regression signal, not by itself proof of a domain failure. For a fixed center and radius, increasing the extension is monotone; recomputing the centroid and radius from additional passages is not generally monotone.

### E3 — Candidate qualification and publication boundary

A new passage can be admitted only after evidence qualification. Even if independently qualified, the changed envelope must undergo regression checks. Record E1 and E2 as separate candidate deltas against the original version, recompute affected sections and invalidate dependent certificates. Compare with alternatives such as a local passage union or a context-qualified fork. Preserve the published version until independent qualification succeeds. See SPEC-007.

## 10. Reference implementation (Python 3)

The following standalone program uses only the standard library. It is a lab reference, not a production numerical geometry engine. It uses an explicit boundary band: an exactly represented zero margin is accepted for these simple fixtures; other values within the band are indeterminate. This heuristic is not a certified floating-point error bound. Production implementations must use the numerical contract in SPEC-003 and SPEC-005, including conservative bounds where required.

```python
from dataclasses import dataclass
from math import dist, fsum, isfinite

@dataclass(frozen=True)
class Section:
    center: tuple
    radius: float
    margin: float


def build(points, margin):
    points = tuple(tuple(p) for p in points)
    if not points or not points[0]:
        raise ValueError('nonempty passages required')
    d = len(points[0])
    if any(len(p) != d or not all(map(isfinite, p)) for p in points):
        raise ValueError('invalid position')
    if not isfinite(margin) or margin < 0:
        raise ValueError('invalid margin')
    center = tuple(fsum(p[i] / len(points) for p in points)
                   for i in range(d))
    radius = max(dist(p, center) for p in points)
    if not all(map(isfinite, (*center, radius, radius + margin))):
        raise ValueError('nonfinite model')
    return Section(center, radius, margin)


def evaluate(section, point, eps=1e-12):
    if point is None:
        return 'indeterminate', None
    if not isfinite(eps) or eps < 0:
        raise ValueError('invalid boundary band')
    if len(point) != len(section.center) or not all(map(isfinite, point)):
        raise ValueError('invalid query')
    delta = dist(point, section.center) - (section.radius + section.margin)
    if not isfinite(delta):
        raise ValueError('nonfinite residual')
    if delta == 0:
        return 'yes', delta
    if abs(delta) <= eps:
        return 'indeterminate', delta
    return ('yes' if delta < 0 else 'no'), delta


def aggregate(statuses):
    statuses = tuple(statuses)
    if not statuses:
        return 'indeterminate'
    if 'no' in statuses:
        return 'no'
    return 'yes' if all(s == 'yes' for s in statuses) else 'indeterminate'


history = {
    0: [(-1, 0), (1, 0)],
    1: [(-2, 0), (2, 0)],
    2: [(-1, 1), (1, 1)],
}
models = {u: build(p, .5) for u, p in history.items()}
queries = [(-2, 0), (2, .5), (2.5, 0), (0, 0), (0, 1), (3, 0)]
labels = ['yes'] * 3 + ['no'] * 3
pred = [evaluate(models[1], p)[0] for p in queries]
assert pred == ['yes'] * 5 + ['no']

for s, expected in [(0, (1,2,1,2)), (.25, (2,2,1,1)),
                    (.5, (3,2,1,0)), (1, (3,3,0,0))]:
    results = [evaluate(build(history[1], s), p)[0] for p in queries]
    assert 'indeterminate' not in results
    counts = tuple(sum(a == x and b == y for a,b in zip(labels, results))
                   for x,y in [('yes','yes'), ('no','yes'),
                               ('no','no'), ('yes','no')])
    assert counts == expected
    print(s, counts)

candidates = [[(1,0),(2,.5),(1,1)], [(0,0),(3,0),(0,1)],
              [(0,0),None,(0,1)], [(0,0),(0,0),(0,1)]]
assert [aggregate(evaluate(models[u], p)[0] for u,p in enumerate(q))
        for q in candidates] == ['yes','no','indeterminate','yes']
new = build(history[1] + [(4,0)], .5)
assert evaluate(new, (3,0))[0] == 'yes'
assert evaluate(models[1], (-2.5,0))[0] == 'yes'
assert evaluate(new, (-2.5,0))[0] == 'yes'
nonmonotone = build(history[1] + [(0,1)], .5)
assert all(evaluate(nonmonotone, p)[0] == 'yes'
           for p in history[1] + [(0,1)])
for p, expected in [((-2.5,0), ('yes','yes','yes')),
                    ((3,0), ('no','yes','no')),
                    ((0,-2.5), ('yes','yes','no')),
                    ((0,2.75), ('no','yes','yes'))]:
    assert tuple(evaluate(m, p)[0] for m in
                 (models[1], new, nonmonotone)) == expected
assert models[1] == build(history[1], .5)
print('E1 expansion and E2 non-monotonic evolution passed')
print('Core fixture assertions passed')
```

Save the code as `ex001.py` and run `python3 ex001.py`. No third-party dependencies are required. Expected output is the four margin/count rows followed by the E1/E2 confirmation and the core assertion completion message. For an independent reproduction, record Python version, platform, source hash, input version and output. Do not interpret a passing assertion as validation of the full TCI architecture.

Release correction verification: the revised embedded script was executed successfully with Python 3.13.5. All embedded assertions passed. This is a synthetic fixture check, not full conformance or domain validation.

```text
0 (1, 2, 1, 2)
0.25 (2, 2, 1, 1)
0.5 (3, 2, 1, 0)
1 (3, 3, 0, 0)
E1 expansion and E2 non-monotonic evolution passed
Core fixture assertions passed
```

## 11. Qualification and residual record

```yaml
claim_id: CLAIM-Q-GAP-U1
section_ref: U1@1
plugin_ref: algorithm-11@0.1.0
query_position: [0.0, 0.0]
position_unit: m
geometric_membership: 'yes'
domain_qualification: not_evaluated
execution_authorization: not_evaluated
reference_label: 'no'
reference_evidence_ref: SYNTHETIC-FIXTURE-B@1
residual:
  kind: centroid_radius_margin
  value: -2.5
  unit: m
  sign_convention: nonpositive_inside
  discrepancy: false_acceptance_against_fixture
```

The negative geometric residual and the false acceptance discrepancy coexist. The former is not an error relative to the ball model; the latter concerns the suitability of that model for the stipulated task. Localize the discrepancy at the section, perspective and method levels before choosing a remedy.

## 12. Two-Ways CCC and active observation

Forward computation maps historical passages and configuration to a candidate envelope and membership results. Reverse computation starts from a target claim, such as accepting a new query while rejecting a gap counterexample, and identifies necessary conditions or alternative methods. For a fixed center, acceptance requires `s >= distance - R`, subject to `s >= 0`. Rejection requires `s < distance - R`. A gap query at the center cannot be rejected by any admissible margin. This is a simple infeasibility witness for the current method family, not a general impossibility of representing the domain.

An active observation strategy may request evidence in the gap, near the outer boundary or around a newly observed passage. In real deployments, such observations require domain-specific feasibility, authorization and cost checks. Synthetic labels must not be promoted to real evidence.

## 13. Computational accounting

For `m` passages of dimension `d`, construction uses O(md) arithmetic and evaluation uses O(d) arithmetic. A stored model requires O(d) numeric space excluding provenance. Retaining all passages requires O(md) space. The centroid can be updated from sufficient statistics, but an exact farthest-distance radius after a centroid shift generally requires reconsidering historical points or maintaining additional justified structures. A constant-time exact update is not claimed.

For `k` aligned sections, total construction work is proportional to the sum of section passage counts times dimension. Querying one trajectory at all sections is O(kd) under constant dimension and already resolved station addressing. Alignment, evidence retrieval and index lookup costs are separate. Measure construction, evaluation, update, memory and end-to-end costs separately; do not infer runtime speed from asymptotic notation alone.

## 14. Minimum conformance checklist

| ID | Test | Expected behavior |
|---|---|---|
| C01 | Two symmetric passages | Correct center and radius |
| C02 | Single passage, zero margin | Singleton model |
| C03 | Duplicate passages | Explicit occurrence weighting; no silent deduplication |
| C04 | Empty input | Reject construction |
| C05 | Negative margin | Reject construction |
| C06 | NaN or infinity | Reject input |
| C07 | Dimension mismatch | Reject input |
| C08 | Boundary query | Yes under exact closed-ball semantics |
| C09 | Near-boundary uncertain query | Indeterminate when uncertainty prevents certification |
| C10 | Outside query | No |
| C11 | Missing station | Indeterminate unless another required station is No |
| C12 | Frame mismatch | Reject or explicitly transform before evaluation |
| C13 | Gap counterexample | Report false acceptance against reference |
| C14 | Margin sweep | Nondecreasing accepted set for fixed center |
| C15 | New passage | Recompute center and radius; no automatic publication |
| C15a | Non-collinear new passage | Detect both lost and gained membership; preserve original model |
| C16 | Stale index certificate | Invalidate or requalify |
| C17 | Historical model | Remains unchanged after candidate construction |
| C18 | Sampled trajectory Yes | No implicit continuous or domain guarantee |
| C19 | Translation of all positions | Same exact geometric membership |
| C20 | Orthogonal rotation of all positions | Same exact geometric membership |

The reference script covers core numeric fixtures, not all conformance cases. Frame, evidence, versioning and certificate tests require the surrounding TCI implementation. Add tests for numerical overflow, input ordering and tolerance sensitivity before production use.

## 15. Experimental report template

Record the experiment ID, input and reference-label versions, alignment and perspective references, method version, configuration, numerical policy, expected and actual results, confusion counts, indeterminate count, timing protocol, residuals, proposed delta and qualification decision. Keep construction, tuning and held-out data separate by trajectory or source where possible. Report unknown labels separately from negative labels. For repeated timing, use warm-up, multiple runs and consistent hardware; report dispersion rather than a single best time.

## 16. Relay to growing method intelligence

Algorithm 11 is a useful candidate coarse envelope and may be a first-stage filter when the target region is independently known to be contained in it. It is not automatically a conservative filter for every alternative model. Compare it with Algorithm 12 on disconnected or nonconvex support, and Algorithm 13 on independently justified convex support. Learn when to use each method, not merely which method wins a single fixture.

The next lab reuses the station-1 passages and reference labels to construct local regions. Later labs examine indexing, alignment, switching and residual-driven branching. The central research question is whether qualified method capability boundaries can themselves become addressable and incrementally growing structural objects.

## 17. Research navigation

- [TCI-004 — Open Cross-section Computation Algorithms](../papers/TCI-004-Open-Cross-section-Computation-Algorithms.md)
- [SPEC-001 — CCC Trajectory and Channel Data Model](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md)
- [SPEC-002 — Alignment and Cross-section Extraction Interface](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md)
- [SPEC-003 — Cross-section Computation Plugin Interface](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-007 — Incremental Channel Evolution and Rollback](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [SPEC-008 — Method Selection and Learning Interface](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EX-002 — Observed Passage Union Lab](EX-002-Observed-Passage-Union-Lab.md)

## 18. Conclusion

A centroid-radius channel transforms aligned historical passages into a simple computable geometric envelope. Its low arithmetic cost and transparent residual make it a valuable baseline. Its tendency to cover unsupported gaps provides an equally valuable source of method-learning residuals. The lab establishes a reproducible starting point for TCI without claiming domain validity, continuous containment or autonomous learning.
