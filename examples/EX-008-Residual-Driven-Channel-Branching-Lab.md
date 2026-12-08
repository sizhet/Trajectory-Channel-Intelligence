# EX-008 — Residual-Driven Channel Branching Lab

**Trajectory Channel Intelligence (TCI) · v0.1.0**  
Phase II — Channel Evolution and Growing Method Intelligence  
Status: executable synthetic reference lab; not a production implementation.

## 1. Purpose

This lab investigates how a new qualified experience can trigger structural evolution without destroying previously qualified distinctions. It connects Algorithm 12, Two-Ways CCC, Channel Graph Intelligence and Constrained Delta Evolution (CDE).

The central question is not merely how to accept a new passage, but how to accept it while preserving negative evidence, context boundaries and the ability to recover a prior structural state.

![Residual-driven channel evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

## 2. Prerequisites and scope

Read [EX-002](EX-002-Observed-Passage-Union-Lab.md), [EX-004](EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md), [EX-007](EX-007-Channel-Selection-and-Switching-Lab.md), [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md), [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md) and [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md).

The fixture uses one aligned two-dimensional Euclidean section, closed balls, radius 0.6 m, manually assigned contexts and synthetic reference labels. It does not infer real-world safety or causal transitions. Python 3.10+ standard library is sufficient.

## 3. Initial experience and incoming residual

| Evidence | Position (m) | Context | Role |
|---|---|---|---|
| P0 | (0,0) | A | Admitted passage |
| P1 | (1,0) | A | Admitted passage |
| P2 | (3,0) | B | Incoming qualified passage |
| N0 | (2,0) | A or B | Known negative reference |

The initial section is the union of balls around P0 and P1. Define the membership margin as `min(distance(x,p)-r)` over admitted passages. Nonpositive values indicate membership. This is not necessarily the exact signed distance to the union boundary.

At P2 the initial margin is 1.4 m. At N0 it is 0.4 m. The former triggers investigation; the latter must remain outside. P2 is independently admitted as evidence for context B in this synthetic scenario, not merely because it is outside the old channel.

## 4. Experiment A — Competing candidate deltas

Compare four candidates against the same evidence:

1. **No change:** retain the original union.
2. **Global envelope:** use the centroid of all three passages and maximum distance plus 0.6 m. The centroid is (4/3,0), effective radius 34/15 m. The negative point is incorrectly accepted.
3. **Local union:** add a ball around P2 to the original union, without contextual routing.
4. **Contextual fork:** retain A and create B with P2; route only with independently established context.

| Candidate | P2 in B | N0 rejected | P2 rejected in A |
|---|---|---|---|
| No change | No | Yes | Yes |
| Global envelope | Yes | No | No |
| Local union | Yes | Yes | No |
| Contextual fork | Yes | Yes | Yes |

The last constraint is a deliberately imposed domain rule, not a consequence of geometry. Without it, the local union is a simpler qualified candidate. Disconnected geometry alone does not justify a fork.

## 5. Experiment B — Independent qualification

Use a separate reference fixture with positive points (0,0.3), (1,0.3) in A and (3,0.3) in B; negative points (2,0) in both contexts, (3,0.3) in A, (0,0.3) in B. These are synthetic probe points not used as construction centers. They are not statistically independent real-world observations.

Evaluate hard constraints first: zero false acceptances and zero false rejections on the fixture. Only then compare complexity, update cost and other objectives. A passing finite fixture is not a proof of universal validity.

Unknown context must yield indeterminate routing for a contextual fork. Do not convert missing context into a negative geometric claim or choose a branch arbitrarily.

## 6. Experiment C — Two-Ways CCC

Forward computation evaluates the old region and candidate regions against P2 and N0. Reverse computation asks which local radius can admit P2 while excluding N0. Since their separation is 1 m, a new closed ball centered at P2 must satisfy `0 <= r < 1`. The existing balls also exclude N0. If the positive probe at (3,0.3) must be included, the admissible interval becomes `0.3 <= r < 1`.

No choice of this radius alone can make the same context-blind region accept P2 in B and reject the identical position in A. The conflicting requirements identify a structural residual, not simply a parameter residual. A context-aware predicate or separate channel is required.

## 7. Experiment D — CDE publication and rollback

Treat candidate construction as isolated staging. Each snapshot has an immutable version and parent. Qualification is bound to the exact candidate and base version. Publication requires the current version to match the candidate base. A stale candidate is rejected and must be reconsidered and requalified.

Rollback publishes a new version referencing the earlier structural content. It does not delete the evidence ledger, reverse external actions, or assert that historical qualification remains valid under changed policy. In this lab the policy is fixed; restoration is checked against the original A-only operating scope. The incoming B evidence remains in the ledger and requires further handling.

## 8. Experiment E — Graph and index dependencies

![Channel graph intelligence](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

A fork creates new channel identities and lineage edges. It does not automatically create executable transition edges. A transition from A to B requires a separately qualified connector, guards, resources and outcome evidence (SPEC-006).

For a pure union expansion under identical semantics, previously certified INSIDE blocks remain inside; OUTSIDE blocks may need recertification. A context fork changes the query contract and requires context-specific certificates. An index keyed only by position is insufficient. A full rebuild is the reference oracle. This dependency behavior is specified here but not implemented in the minimal code below.

## 9. Executable Python reference

Save the following block as `ex008.py` and run `python3 ex008.py`. No external dependencies are required.

```python
from dataclasses import dataclass
from math import dist

P0, P1, P2, N0 = (0.,0.), (1.,0.), (3.,0.), (2.,0.)
R = .6

@dataclass(frozen=True)
class Model:
    kind: str
    centers: tuple
    radius: float = R

    def evaluate(self, x, context):
        if self.kind == 'fork':
            if context not in ('A', 'B'):
                return None
            points = self.centers[:2] if context == 'A' else self.centers[2:]
        else:
            points = self.centers
        if self.kind == 'envelope':
            c = tuple(sum(p[i] for p in points)/len(points) for i in range(2))
            return dist(x,c) <= max(dist(p,c) for p in points)+self.radius
        return any(dist(x,p) <= self.radius for p in points)

old = Model('union', (P0,P1))
models = {
    'no_change': old,
    'global_envelope': Model('envelope',(P0,P1,P2)),
    'local_union': Model('union',(P0,P1,P2)),
    'contextual_fork': Model('fork',(P0,P1,P2)),
}
probes = (
    ((0.,.3),'A',True), ((1.,.3),'A',True), ((3.,.3),'B',True),
    (N0,'A',False), (N0,'B',False), ((3.,.3),'A',False),
    ((0.,.3),'B',False),
)

def qualify(model, fixture=probes):
    fa = fr = unknown = 0
    for x, context, expected in fixture:
        actual = model.evaluate(x,context)
        if actual is None:
            unknown += 1
        elif actual and not expected:
            fa += 1
        elif not actual and expected:
            fr += 1
    return fa, fr, unknown

@dataclass(frozen=True)
class Snapshot:
    version: int
    parent: int | None
    model: Model

@dataclass(frozen=True)
class Candidate:
    base: int
    model: Model
    scope: str

class Store:
    def __init__(self):
        self.current = Snapshot(0,None,old)
        self.history = {0:self.current}
        self.ledger = ('P0','P1','P2','N0')

    def publish(self, candidate):
        if candidate.base != self.current.version:
            return 'stale'
        if candidate.scope == 'full':
            fixture = probes
        elif candidate.scope == 'restore_A':
            fixture = tuple(p for p in probes if p[1]=='A')
        else:
            return 'invalid_scope'
        # Recompute qualification on exact candidate; do not trust a flag.
        if qualify(candidate.model,fixture) != (0,0,0):
            return 'rejected'
        v = self.current.version+1
        self.current = Snapshot(v,self.current.version,candidate.model)
        self.history[v] = self.current
        return 'published'

    def restore(self, historical_version):
        return self.publish(Candidate(self.current.version,
                            self.history[historical_version].model,'restore_A'))

assert abs(min(dist(P2,p)-R for p in old.centers)-1.4)<1e-12
assert abs(min(dist(N0,p)-R for p in old.centers)-.4)<1e-12
expected = {'no_change':(1,1,0), 'global_envelope':(4,0,0),
            'local_union':(2,0,0), 'contextual_fork':(0,0,0)}
for name, model in models.items():
    result = qualify(model)
    print(name, result)
    assert result == expected[name]
assert models['contextual_fork'].evaluate(P2,None) is None
assert models['local_union'].evaluate(N0,'A') is False
assert models['global_envelope'].evaluate(N0,'A') is True
assert Model('union',(P2,),.3).evaluate((3.,.3),'B') is True
assert Model('union',(P2,),1.).evaluate(N0,'B') is True
store = Store()
assert store.publish(Candidate(0,models['global_envelope'],'full'))=='rejected'
assert store.current.version == 0
assert store.publish(Candidate(0,models['contextual_fork'],'full'))=='published'
assert store.publish(Candidate(0,models['contextual_fork'],'full'))=='stale'
assert store.restore(0)=='published'
assert store.current.version == 2 and store.current.parent == 1
assert store.current.model == old
assert store.history[1].model == models['contextual_fork']
assert store.ledger == ('P0','P1','P2','N0')
print('All assertions passed.')
```

## 10. Result interpretation

The printed tuples are `(false_acceptances, false_rejections, indeterminate)`. There are four negative and three positive probes. The global envelope accepts all four negatives; the local union accepts two context-incompatible negatives. The contextual fork passes this particular fixture. No-change preserves geometry but misses the new positive and admits one incompatible B probe.

The code deliberately separates structural publication from evidence retention. Its restore scope is an illustrative restricted operating scope, not a production authorization mechanism. In a real system the scope and policy must be controlled externally, and restoring A must explicitly disable B service rather than silently advertise full coverage.

## 11. Proposed audit record

```yaml
record_type: candidate_delta
base_snapshot: 0
residual_refs: [P2-outside-old-section]
operations:
  - retain_channel: A
  - create_channel: B
    passage_refs: [P2]
    radius_m: 0.6
    context_guard: B
qualification:
  fixture: EX-008-probes-v1
  false_acceptances: 0
  false_rejections: 0
  indeterminate: 0
  scope: synthetic_fixture_only
transition_authorization: not_evaluated
origin: derived
```

This is an illustrative record, not a finalized serialization schema. Evidence origin and qualification are independent fields.

## 12. Residual localization and learning

| Residual | Candidate response |
|---|---|
| New qualified passage outside | Local addition or new branch |
| Known negative admitted | Contract, split, change method |
| Context conflict at identical position | Context predicate or contextual fork |
| Missing context | Defer and request evidence |
| Stale snapshot | Rebase and requalify |
| Index disagreement | Repair index before changing geometry |
| Transition failure | Requalify connector; do not infer reachability |

The method-learning record should retain the residual, localization, candidate operator, parameters, evidence, qualification, cost and observed outcome. Repeated qualified records may become method trajectories and channels. This lab does not train a method selector.

## 13. Additional conformance fixtures

Future integration tests should cover: evidence retraction with overlapping balls; branch identity stability; unknown context; conflicting context evidence; rejected candidate isolation; stale publication; rollback under changed policy; graph edge invalidation; index rebuild equivalence; reader snapshot pinning; repeated publication idempotency; and resource exhaustion. These are proposed tests beyond the executable assertions above.

## 14. Research hypotheses

- H-EX008-A: local residual-driven updates preserve known negative regions more reliably than unconditional global expansion on heterogeneous synthetic fixtures.
- H-EX008-B: contextual branching improves qualification when geometry alone cannot distinguish incompatible outcomes, provided context is independently observable.
- H-EX008-C: learning operator capability boundaries reduces unnecessary forks and rebuilds relative to fixed branching policies.

Evaluate on held-out trajectories and contexts, compare static, expansion-only, local-union and branching baselines, report false acceptance, false rejection, abstention, branch count, update cost and query cost. Avoid using construction points as the sole evaluation set.

## 15. Conclusion and relay

Residual-driven evolution is not synonymous with expansion. The qualified response may be no change, local repair, refinement, contextual branching, method switching or active observation. Geometry provides evidence for structural organization; context and transition qualification determine its operational meaning.

Continue with [EX-009 — Cross-Domain Method Selection](EX-009-Cross-Domain-Method-Selection-Lab.md), [TCI-008](../papers/TCI-008-Residual-Driven-Channel-Evolution.md) and [EXT-002](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md).
