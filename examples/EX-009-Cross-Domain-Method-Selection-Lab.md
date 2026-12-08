# EX-009 — Cross-Domain Method Selection Lab

**Trajectory Channel Intelligence (TCI) | v0.1.0 | Executable synthetic example**

## 1. Purpose

This lab investigates whether a common method registry and qualification loop can support distinct process domains without transferring domain-specific assumptions indiscriminately. It connects MI-SESI (Market Informetrics) and AI Geometrics as prospective application environments. Neither real market performance nor geological discovery is evaluated here.

![Channel-based growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

## 2. Research question

Can a method learned in one domain become a reusable candidate in another domain, while its applicability boundary is independently qualified? The transferable asset is an algorithm, its input/output contract, and its evidence-bearing capability description, not a source-domain conclusion.

## 3. Shared structural representation

A trajectory consists of ordered CCC occurrences. Each occurrence retains its native identity, provenance and context, alongside a position under a named metric perspective. A section is identified by a common coordinate and alignment version, not by sample index. This lab starts after alignment and extraction, with one section per fixture.

| Shared core | Domain adapter |
|---|---|
| Passage and section references | Native observations and units |
| Metric membership algorithms | Feature mapping and normalization |
| Method registry and candidate search | Applicability predicates |
| Qualification and residual records | Independent reference labels and constraints |
| Versioned method selection | Domain-specific authorization and outcome evaluation |

The two adapters below use dimensionless synthetic coordinates. In a real market adapter, time ordering, information availability, transaction costs and regime changes require explicit handling. In a geological adapter, coordinate reference systems, measurement uncertainty, sampling bias and geological constraints require explicit handling. Neither adapter may silently mix incompatible units.

## 4. Candidate methods

- Algorithm 11: centroid-radius envelope with nonnegative extension s.
- Algorithm 12: union of closed passage balls of radius r.
- Algorithm 13A: convex hull extended by s. The executable fixture uses two distinct collinear centers, so the hull is a line segment; this is not a general polygon implementation.

All three use Euclidean distance. Membership is geometric only. The registry records method identity, version, metric, supported input shape and resource model. An unsupported input is not a negative membership result.

![Three cross-section algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

## 5. Synthetic domain fixtures

Both fixtures have centers (-2,0), (2,0) and radius or extension 0.5. Their geometry is identical, but their stipulated domain labels differ. This deliberately isolates the effect of domain assumptions.

| Selection query | Market-like separated regimes | Geometrics-like continuous corridor |
|---|---|---|
| (-2,0.25) | positive | positive |
| (2,-0.25) | positive | positive |
| (0,0) | negative | positive |
| (0,1) | negative | negative |
| (3,0) | negative | negative |

The labels are artificial assumptions, not evidence that markets have separated regimes or geological bodies are convex. The second fixture is a simplified corridor hypothesis, not an ore prediction.

Independent holdout queries, not used to choose a method:

| Query | Market-like | Geometrics-like |
|---|---|---|
| (-2,-0.4) | positive | positive |
| (2,0.4) | positive | positive |
| (0.5,0.2) | negative | positive |
| (0,1.2) | negative | negative |
| (-3,0) | negative | negative |

The holdout is deterministic and authored, not a statistical estimate of generalization.

## 6. Selection policy and forward CCC

For each compatible registered method, construct the section, evaluate selection queries, and compute false acceptance (FA) and false rejection (FR). A candidate qualifies only if both counts are zero. Among qualifying methods, use a fixed illustrative priority order 11, 12, 13A; this order is not a measured cost ranking. If no candidate qualifies, abstain. Evaluate the chosen method on the holdout only after selection.

The objective vector for future experiments may include FAR, FRR, query latency, construction cost, memory, update cost and outcome loss. Hard domain constraints precede optimization. Undefined error-rate denominators must remain undefined.

## 7. Reverse CCC and capability residual

For the midpoint (0,0), the distance to either center is 2. A shared-radius union excludes it exactly when r < 2. The market-like positive queries require r >= 0.25 on selection data, giving 0.25 <= r < 2 before considering other negatives. The corridor-like midpoint requires r >= 2, but the negative query (3,0) requires r < 1. No shared radius can satisfy both corridor requirements. This is a structural capability residual for this union family and fixture, not a universal impossibility for all unions. Derived interior passages or another representation could resolve it.

For the extended segment, the midpoint is admitted even with s=0; hence no nonnegative extension can satisfy the market-like midpoint exclusion. The centroid-radius envelope likewise necessarily includes the midpoint. Reverse requirements therefore help localize the failure before further parameter search.

## 8. Active imitation and transfer protocol

1. Register a source method and preserve its source qualification scope.
2. Translate only compatible input/output contracts into the target adapter.
3. Re-evaluate the unchanged method against target selection evidence.
4. Localize failures to metric, alignment, representation, parameter, context or method boundary.
5. Propose alternative methods or a bounded adaptation in an isolated candidate state.
6. Select using target evidence and independently evaluate on held-out queries.
7. Publish a target-specific qualification record only if the required policy is met.

A failed transfer does not invalidate the source qualification. A successful transfer does not establish unrestricted cross-domain applicability. The reverse direction must be independently evaluated as well.

![Inheritance-based migration](../figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

## 9. Executable reference implementation

Save the following block as `ex009.py` and run `python3 ex009.py`. It uses only the Python standard library. The fixed two-center geometry intentionally keeps the experiment small and auditable.

```python
from math import hypot, isfinite

CENTERS = ((-2.0, 0.0), (2.0, 0.0))
METHODS = ('11', '12', '13A')


def membership(method, point, margin=0.5, centers=CENTERS):
    if not isfinite(margin) or margin < 0:
        raise ValueError('invalid margin')
    if len(centers) != 2 or centers[0] == centers[1]:
        raise ValueError('fixture requires two distinct centers')
    if any(len(p) != 2 or not all(isfinite(v) for v in p)
           for p in (*centers, point)):
        raise ValueError('invalid 2D position')
    a, b = centers
    x, y = point
    if method == '11':
        c = ((a[0]+b[0])/2, (a[1]+b[1])/2)
        radius = max(hypot(p[0]-c[0], p[1]-c[1]) for p in centers)
        return hypot(x-c[0], y-c[1]) <= radius+margin
    if method == '12':
        return any(hypot(x-p[0], y-p[1]) <= margin for p in centers)
    if method == '13A':
        dx, dy = b[0]-a[0], b[1]-a[1]
        t = max(0., min(1., ((x-a[0])*dx+(y-a[1])*dy)/(dx*dx+dy*dy)))
        return hypot(x-a[0]-t*dx, y-a[1]-t*dy) <= margin
    raise ValueError('unregistered method')


def score(method, cases):
    fa = fr = 0
    for p, label in cases:
        predicted = membership(method, p)
        fa += predicted and not label
        fr += not predicted and label
    return fa, fr


def select(cases):
    if not cases or not any(y for _, y in cases) or all(y for _, y in cases):
        return None  # policy requires both label classes
    return next((m for m in METHODS if score(m, cases) == (0, 0)), None)


def fixture(corridor, holdout=False):
    if holdout:
        return [((-2,-.4),True), ((2,.4),True), ((.5,.2),corridor),
                ((0,1.2),False), ((-3,0),False)]
    return [((-2,.25),True), ((2,-.25),True), ((0,0),corridor),
            ((0,1),False), ((3,0),False)]


market, geo = fixture(False), fixture(True)
assert [score(m, market) for m in METHODS] == [(2,0),(0,0),(1,0)]
assert [score(m, geo) for m in METHODS] == [(1,0),(0,1),(0,0)]
assert select(market) == '12'
assert select(geo) == '13A'
assert score('12', fixture(False, True)) == (0,0)
assert score('13A', fixture(True, True)) == (0,0)
assert score('12', geo) == (0,1)
assert score('13A', market) == (1,0)
assert score('12', fixture(True, True)) == (0,1)
assert score('13A', fixture(False, True)) == (1,0)
assert select([]) is None
assert select([((0,0), True), ((0,0), False)]) is None
assert membership('12', (2,.5))
assert not membership('12', (2,.5001))
for name, cases, corridor in [('market',market,False), ('geometrics',geo,True)]:
    chosen = select(cases)
    print(name, {m:score(m,cases) for m in METHODS},
          'selected',chosen,'holdout',score(chosen,fixture(corridor,True)))
print('All embedded assertions passed.')
```

## 10. Results and interpretation

| Method | Market selection FA / FR | Geometrics selection FA / FR |
|---|---:|---:|
| 11 | 2 / 0 | 1 / 0 |
| 12 | 0 / 0 | 0 / 1 |
| 13A | 1 / 0 | 0 / 0 |

The selected market-like method is 12; the selected corridor-like method is 13A. Each yields zero errors on its five authored holdout queries. Direct transfer of 12 to the corridor produces one false rejection; direct transfer of 13A to the market fixture produces one false acceptance. The same computing core is reused without changing the algorithm implementations. The labels, not the domain names, drive selection.

## 11. Evidence and residual contract

```yaml
transfer_id: ex009-market-to-geometrics-001
source_method: {id: '12', version: '0.1.0'}
source_scope: synthetic-market-like-section
target_scope: synthetic-corridor-section
```

The logical record should additionally contain the adapter version, metric and units, source and target evidence references, policy version, selected method, selection and holdout scores, and lineage. A target false rejection is a method capability residual candidate. Its cause is independently diagnosed by the reverse constraint analysis in Section 7. Execution authorization remains not_evaluated. Synthetic reference labels must never be relabeled as observed field evidence.

## 12. CDE and method growth

Keep source and target method qualifications as separate immutable records. Stage candidate target selection against a pinned registry and evidence version. Publish only after qualification, with dependency invalidation if the adapter or metric changes. Restore a prior selection through a new manifest, not by erasing failed transfer records. This lab executes selection and scoring, not transactional publication or rollback.

## 13. Cross-domain engineering relay

MI-SESI can organize event sequences and trajectory channels using point-in-section qualification, while maintaining chronological train/validation/test partitions and accounting for subject intervention. AI Geometrics can organize historical observation sequences and query what evidence is missing or what observation should be considered next. Its domain adapter must preserve spatial reference, uncertainty and provenance. Both can use the same registry, membership interface, residual taxonomy and CDE contract. A real cross-domain evaluation should measure integration effort, shared code fraction, qualification cost, transfer success and maintenance burden against domain-specific baselines. No such measurements are claimed here.

## 14. Conformance and research hypotheses

The embedded assertions cover method comparison, selection, held-out evaluation, bidirectional negative transfer, abstention and closed boundary semantics. Additional integration fixtures are proposed: incompatible metric rejection; missing alignment; stale adapter version; missing provenance; contradictory evidence; resource exhaustion; registry update invalidation; independent rollback qualification; chronological leakage prevention; and coordinate-system mismatch. These additional fixtures are not executed here.

H-09A: shared structural interfaces reduce integration effort relative to independent implementations without degrading domain qualification.

H-09B: target-specific qualification reduces negative transfer relative to unconditional source-method reuse.

H-09C: reverse requirement localization reduces unsuccessful parameter trials relative to blind parameter search under equal budgets.

All require independent experiments on larger, independently labeled data. The current toy fixture establishes only deterministic behavior of the specified algorithms and policy.

## 15. Related TCI assets

- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [TCI-012 — Cross-Domain Applications and AI-Native Architecture](../papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-008 — Method Selection and Learning Interface](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EXT-004 — AI-Native Structural Process Intelligence](../extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md)
- [EX-010 — Active Logical Channel Distillation](EX-010-Active-Logical-Channel-Distillation-Lab.md)

The engineering objective is to transfer qualified computing capabilities rather than domain conclusions, and to retain transfer residuals as sources of growing method intelligence.
