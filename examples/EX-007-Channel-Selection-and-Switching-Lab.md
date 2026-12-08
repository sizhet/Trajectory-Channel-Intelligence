# EX-007 — Channel Selection and Switching Lab

**Trajectory Channel Intelligence (TCI) · v0.1.0**  
**Status:** Executable synthetic reference lab; research prototype, not an operational decision system.

## 1. Purpose

EX-001 through EX-006 establish geometric construction, qualification, indexing and alignment. This lab adds prospective decision intelligence: given a current CCC state, a desired channel and a resource budget, select and qualify a sequence of channel transitions. The experiment implements a small deterministic subset of SPEC-006 and SPEC-005. It does not assume that geometric membership implies domain validity or execution authorization.

![Channel localization, selection and switching](../figures/Fig-007-Channel-Localization-Selection-and-Switching.png)

## 2. Structural objects and independent judgments

A channel is a versioned experience object, not merely a graph vertex. Its cross-sections may be evaluated by any registered construction plugin. A state contains the current channel occurrence, remaining resources, context and relevant CCC attributes. An edge is a candidate relationship with a type, source, target, guard, resource consumption, cost and evidence reference.

Separate the following judgments:

1. Geometric localization: which channel regions contain the current position?
2. Context qualification: which of those regions are relevant to this subject and process?
3. Transition qualification: does a directed transition have qualified evidence and a satisfied guard?
4. Path qualification: do all transitions remain valid after propagating the state?
5. Selection: which qualified path best meets the declared objective?
6. Execution authorization: may the selected action actually be performed? This lab never grants authorization.

An unknown guard is not a satisfied guard. A failed search is not proof of global impossibility unless the search space was exhaustively evaluated under the stated model.

## 3. Experiment A — Localization is not selection

Use one-dimensional section coordinates (a special case of Euclidean geometry). Channel A has interval [0,2], B has [1,3], C has [4,5], and D has [6,7]. At position 1.5, A and B both return geometric Yes. The current state is independently identified as A. B is not automatically the current state, nor does overlap authorize switching to B.

A and C are geometrically disjoint, yet a separately qualified process connector may permit A → C. Its intermediate physical or logical states must be supported by domain evidence in a real system. Here the connector is an explicitly stipulated synthetic fixture, not inferred from distance.

## 4. Experiment B — Typed Channel Graph

![Trajectory channel graph](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

The graph is directed and may contain multiple edge types. Similarity, overlap, correspondence, refinement, lineage and dependency are non-executable relationships. Only a transition edge can enter path search, and only after independent qualification.

| Edge | Type | Resource | Cost | Guard / evidence |
|---|---|---:|---:|---|
| AB-overlap | overlap | — | — | geometric relationship only |
| AB | transition | 1 | 1 | requires permit; absent in initial state |
| AC | transition | 2 | 2 | qualified synthetic connector |
| CB | transition | 2 | 1 | qualified synthetic connector |
| BD | transition | 2 | 1 | qualified synthetic connector |
| CD | transition | 3 | 4 | qualified synthetic connector |
| AD-unknown | transition | 1 | 0 | evidence unknown; excluded |

Resource units and costs are dimensionless synthetic quantities. Resource is a hard cumulative constraint; cost is a separate minimization objective. Neither represents a real monetary or physical quantity.

## 5. Experiment C — Forward CCC and path qualification

Start at A, target D, permit false. With resource budget 5, A → C → D consumes 5 and costs 6. A → C → B → D consumes 6 and costs 4, so it is infeasible under this budget. With budget 6, the latter becomes the minimum-cost qualified path.

| Budget | Selected path | Resource used | Cost |
|---:|---|---:|---:|
| 4 | none | — | — |
| 5 | A–C–D | 5 | 6 |
| 6 | A–C–B–D | 6 | 4 |

All results are conditional on the fixed synthetic graph and policy. A locally affordable edge can become unaffordable after earlier transitions consume resources. A shortest-path algorithm that ignores resource state is therefore insufficient.

## 6. Experiment D — Reverse CCC

For a target D, enumerate predecessor paths and accumulate their required resources, cost and guard predicates. In this acyclic fixture the candidate requirements are:

| Path | Minimum initial resource | Cost | Additional condition |
|---|---:|---:|---|
| A–B–D | 3 | 2 | permit true |
| A–C–B–D | 6 | 4 | none |
| A–C–D | 5 | 6 | none |

Reverse reasoning proposes conditions, not their truth. The permit requirement cannot be manufactured by a search algorithm. A forward replay must qualify any candidate after the requirements have been independently satisfied. For state-changing guards, reverse propagation needs a domain-specific precondition operator; conjunction alone is insufficient. This lab uses immutable permit context and additive resources.

## 7. Reference implementation

Save the following block as `ex007.py` and run `python3 ex007.py`. No third-party libraries are required. The search enumerates simple paths in a small DAG; it is not a scalable general graph planner. The immutable state propagation and deterministic tie-breaking are explicit.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Edge:
    id: str
    src: str
    dst: str
    kind: str
    resource: int
    cost: int
    evidence: str = 'qualified'
    permit: bool = False

@dataclass(frozen=True)
class State:
    channel: str
    remaining: int
    permit: bool = False

EDGES = (
    Edge('AB-overlap','A','B','overlap',0,0),
    Edge('AB','A','B','transition',1,1,permit=True),
    Edge('AC','A','C','transition',2,2),
    Edge('CB','C','B','transition',2,1),
    Edge('BD','B','D','transition',2,1),
    Edge('CD','C','D','transition',3,4),
    Edge('AD-unknown','A','D','transition',1,0,'unknown'),
)
INTERVALS = {'A':(0,2),'B':(1,3),'C':(4,5),'D':(6,7)}

def localize(x):
    return tuple(k for k,(a,b) in INTERVALS.items() if a <= x <= b)

def qualify(state, edge):
    if edge.kind != 'transition': return None, 'non_transition'
    if edge.src != state.channel: return None, 'source_mismatch'
    if edge.evidence != 'qualified': return None, 'evidence_unqualified'
    if edge.permit and not state.permit: return None, 'guard_failed'
    if edge.resource > state.remaining: return None, 'resource_insufficient'
    return State(edge.dst,state.remaining-edge.resource,state.permit), 'qualified'

def forward(initial, target, edges=EDGES):
    candidates = []
    def visit(state, nodes, ids, cost):
        if state.channel == target:
            candidates.append((cost,initial.remaining-state.remaining,ids,nodes))
            return
        for edge in edges:
            if edge.dst in nodes: continue
            nxt, reason = qualify(state,edge)
            if nxt is not None:
                visit(nxt,nodes+(nxt.channel,),ids+(edge.id,),cost+edge.cost)
    visit(initial,(initial.channel,),(),0)
    return sorted(candidates)

def reverse(source,target,edges=EDGES):
    results = []
    def visit(node,nodes,ids,resource,cost,permit):
        if node == source:
            results.append((cost,resource,permit,ids,nodes))
            return
        for edge in edges:
            if (edge.dst == node and edge.src not in nodes
                and edge.kind == 'transition' and edge.evidence == 'qualified'):
                visit(edge.src,(edge.src,)+nodes,(edge.id,)+ids,
                      resource+edge.resource,cost+edge.cost,permit or edge.permit)
    visit(target,(target,),(),0,0,False)
    return sorted(results)

def replay(initial, ids, edges=EDGES):
    lookup = {e.id:e for e in edges}
    state = initial
    for eid in ids:
        if eid not in lookup: return None,'unknown_edge'
        state, reason = qualify(state,lookup[eid])
        if state is None: return None,reason
    return state,'qualified'

assert localize(1.5) == ('A','B')
assert localize(3.5) == ()
assert qualify(State('A',5),EDGES[0])[1] == 'non_transition'
assert qualify(State('A',5),EDGES[1])[1] == 'guard_failed'
assert qualify(State('A',5),EDGES[-1])[1] == 'evidence_unqualified'
assert not forward(State('A',4),'D')
assert forward(State('A',5),'D')[0][:2] == (6,5)
assert forward(State('A',6),'D')[0][:2] == (4,6)
assert forward(State('A',3,True),'D')[0][:2] == (2,3)
assert replay(State('A',5),('AC','CB','BD'))[1] == 'resource_insufficient'
assert replay(State('A',6),('AC','CB','BD'))[0] == State('D',0)
assert replay(State('A',6),('BD',))[1] == 'source_mismatch'
assert replay(State('A',6),('missing',))[1] == 'unknown_edge'
assert len(reverse('A','D')) == 3
for cost,resource,permit,ids,nodes in reverse('A','D'):
    final, reason = replay(State('A',resource,permit),ids)
    assert reason == 'qualified' and final.channel == 'D' and final.remaining == 0
    assert replay(State('A',resource-1,permit),ids)[0] is None
for budget in (4,5,6):
    paths = forward(State('A',budget),'D')
    print(budget, paths[0] if paths else 'no qualified path')
print('Reverse requirements:', reverse('A','D'))
print('All embedded assertions passed.')
```

## 8. Experiment E — Selection policy and abstention

The reference policy filters hard constraints before ranking by `(cost, resource_used, edge_ids, nodes)`. The final identifiers are deterministic tie-breakers, not measures of utility. With budget 6, a resource-first policy would instead choose A–C–D. Both policies are legitimate if declared before evaluation. A real system must retain the policy version, objective units, uncertainty and evidence references. If no qualified candidate exists, return defer or no qualified path; never silently relax a hard constraint.

## 9. Experiment F — Switching at three levels

Channel switching changes the process state. Perspective switching changes its representation, e.g. time alignment versus progress alignment. Method switching changes the computing plugin, e.g. centroid-radius versus passage union. Neither of the latter two automatically changes the physical or logical process state. Each requires its own compatibility and qualification contract. The executable fixture implements channel switching only.

## 10. Residuals and CDE evolution

A rejected transition may produce a guard residual, resource deficit, evidence residual or context mismatch. For budget 5, the cheaper A–C–B–D path has resource deficit 1. Candidate responses include a different path, independently verified additional resources, or a new qualified connector. Do not change the resource requirement merely to make the desired path pass.

If AC loses qualification, a new graph snapshot must invalidate dependent path qualifications. Under permit false the current fixture then has no qualified A–D path. Stage this change in isolation, replay dependent paths, qualify, publish atomically and retain the prior snapshot. Rollback restores computational references, not external actions. See SPEC-007.

## 11. Example audit record

```yaml
record_id: ex007-budget5
snapshot_ref: synthetic-graph-v1
policy_ref: minimum-cost-v1
initial_state: {channel: A, remaining: 5, permit: false}
target: D
selected_edges: [AC, CD]
resource_used: 5
cost: 6
path_qualification: qualified
qualification_scope: synthetic_fixture_only
execution_authorization: not_evaluated
alternative:
  edges: [AC, CB, BD]
  status: rejected
  residual: {kind: resource_deficit, value: 1, unit: synthetic_resource}
```

Field names are illustrative and require integration reconciliation with the repository specifications. The record is not a production evidence signature.

## 12. Conformance and extension tests

The embedded assertions cover localization overlap and absence, edge typing, guard failure, unknown evidence, three budget cases, permit-dependent routing, cumulative consumption, source mismatch, unknown edges, reverse enumeration and forward replay. Additional proposed integration tests (not implemented here): stale snapshot rejection; context-changing guards; parallel transitions; cyclic graphs with bounded search; search budget exhaustion; negative cost rejection; non-finite numeric input; evidence revocation; deterministic ties; atomic publication; rollback; separate authorization; uncertain observations; and graph version lineage.

For larger graphs use state-expanded search, constrained shortest-path algorithms or multi-objective label-setting with explicit dominance conditions. Do not discard a higher-cost partial path if it retains resources or context needed later. The enumeration here may be exponential and assumes a small finite DAG with nonnegative additive costs and resources.

## 13. Method learning and research hypotheses

Record successful and unsuccessful selection trajectories as candidate method evidence: initial context, localization, guard evaluation, candidate path, residual, chosen policy and outcome. Repeated failures may motivate a new search heuristic, resource representation, context predicate or graph organization. Learning must not override independent qualification.

- H-EX007-1: state-aware qualification reduces infeasible selections compared with geometry-only or cost-only selection on controlled fixtures.
- H-EX007-2: reverse requirement generation followed by forward replay improves the discovery of feasible alternatives under fixed search budgets.
- H-EX007-3: residual-localized graph or policy evolution reduces repeated selection failures without increasing hard-constraint violations on held-out tasks.

These are hypotheses, not established empirical findings. Compare equal evidence, compute budgets and task distributions; hold out entire process trajectories rather than individual correlated steps. Report infeasible selections, missed feasible paths, cost regret, search effort, abstention and update cost separately.

## 14. Related TCI assets

- [TCI-007 — Channel Localization, Selection and Switching](../papers/TCI-007-Channel-Localization-Selection-and-Switching.md)
- [TCI-009 — Trajectory Channel Graph Intelligence](../papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-006 — Channel Graph and Switching Interface](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md)
- [SPEC-007 — Incremental Channel Evolution and Rollback](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [SPEC-008 — Method Selection and Learning Interface](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EXT-001 — Selection and Channel Switching Intelligence](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md)

## 15. Conclusion

Trajectory channels become prospective intelligence objects when their membership, context, transition evidence and state-dependent constraints are jointly organized. Forward search and reverse requirements complement each other, but neither replaces independent qualification. This small lab provides a reproducible bridge from cross-section computation to channel graph decision intelligence. EX-008 extends the framework toward residual-driven branching and reversible evolution.
