# SPEC-006 — Channel Graph and Switching Interface

**Trajectory Channel Intelligence (TCI)**  
Version: v0.1.0 | Status: Proposed engineering specification  
Dependencies: SPEC-001 through SPEC-005

## 1. Purpose and scope

This specification defines an interoperable contract for organizing trajectory channels into a graph, localizing candidate channels, evaluating transitions, selecting process paths, and recording the evidence and residuals required for subsequent structural and method evolution.

The objective is not to replace graph theory or domain-specific planning. It is to make channel-level process intelligence addressable, independently qualifiable, and incrementally evolvable. A channel represents a family of trajectories; a graph represents relationships among such families. A graph path is a candidate process description, not automatically a feasible execution.

![Trajectory Channel Graph Intelligence](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

The keywords MUST, MUST NOT, SHOULD, and MAY express proposed conformance requirements. This document does not claim that a conforming implementation already exists.

## 2. Architectural separation

The implementation MUST distinguish five operations:

1. Localization: identify candidate channels relevant to the current CCC state.
2. Selection: compare candidates against a declared goal and constraints.
3. Switching: qualify a particular transition between channel occurrences.
4. Composition: construct and qualify a sequence of transitions.
5. Execution: invoke a separately authorized domain capability and observe its outcome.

Localization MAY use geometric membership, indexes, structural similarity, or domain retrieval. None of these alone establishes execution feasibility. A selector MUST NOT silently promote a candidate to a qualified transition.

![Channel localization, selection and switching](../figures/Fig-007-Channel-Localization-Selection-and-Switching.png)

## 3. Graph model and identity

Define a versioned directed multigraph G_v = (V_v, E_v, P_v), where V contains channel references, E contains typed edges, and P contains graph-level policies. Parallel edges permit different methods or contexts between the same channels. A node is a reference to a particular channel version, not a duplicate of its native CCC evidence.

Each graph snapshot MUST have a stable logical identity, immutable revision identifier, parent revision references where applicable, and dependency manifest. A graph query MUST resolve against one consistent snapshot. A channel revision MUST NOT be substituted implicitly during a query.

A runtime occurrence is distinct from a graph node. The same channel may be visited repeatedly at different coordinates, times, resource states, or subject contexts. Search state therefore includes at least:

```
SearchState = (channel_ref, coordinate, native_state_ref,
               context_ref, resource_state, visit_identity)
```

Implementations MAY compress this state only when they establish that the abstraction preserves the relevant guards and objectives. Channel identity alone is generally insufficient for visited-state deduplication.

## 4. Typed edge semantics

| Edge type | Meaning | Traversable as a process transition? |
|---|---|---|
| similarity | Similarity under a named perspective and metric | No |
| overlap | Intersection of regions under compatible coordinates | No |
| correspondence | Mapping between representations or perspectives | No |
| refinement | Relationship between granularity levels | No |
| lineage | Derivation, split, merge, or revision history | No |
| dependency | Required structural or computational dependency | No |
| transition | Candidate process conversion with an explicit method and guards | Only after qualification |

Symmetric relations MAY be stored as two directed edges or a declared symmetric relation. Symmetry of overlap or similarity MUST NOT imply reversibility of a transition. A reverse transition requires its own method and qualification.

An overlap edge MUST identify its coordinate mapping, scope, and evidence. An overlap computed in a lossy projection MUST NOT be interpreted as overlap of all native constraints. Disjoint channels MAY be connected by a qualified transition method whose intermediate states are separately checked.

## 5. Logical records

The following YAML illustrates logical records, not a finalized serialization schema. References use illustrative identifiers; implementations SHOULD align their naming and versioning with SPEC-001 and UTN conventions.

```yaml
graph:
  id: graph:demo
  version: v1
  parent_versions: []
  policy_ref: policy:demo@v1
  nodes:
    - id: A
      channel_ref: channel:A@v1
    - id: B
      channel_ref: channel:B@v1
  edges:
    - id: e1
      version: v1
      type: transition
      source: A
      target: B
      source_scope: {coordinate_min: 0.4, coordinate_max: 0.8}
      target_scope: {coordinate_min: 0.0, coordinate_max: 0.2}
      method_ref: method:connector@v1
      guard_refs: [guard:resource@v1, guard:context@v1]
      postcondition_refs: [claim:target-entry@v1]
      evidence_refs: [evidence:fixture@v1]
      qualification_ref: qualification:edge-e1@v1
      cost_model_ref: cost:demo@v1
      status: candidate
```

A published graph MAY contain candidate or rejected edges for research and explanation. Publication of the graph MUST NOT imply qualification of every edge. Edge status is scoped to a claim, context, evidence set, and version. Execution authorization is a separate runtime decision.

## 6. Transition contract

A transition method defines a relation from admissible source states to possible target states. It need not be deterministic or invertible.

Let T_e(s) denote the set of possible successor states under edge e and source state s. A transition qualification MUST identify whether it concerns existence of a feasible successor, all successors under a stated uncertainty model, or a particular proposed successor. These quantifiers MUST NOT be conflated.

Required transition information:

- Source and target channel versions and entry/exit coordinate scopes.
- Method identity, version, input/output contract, and capability boundary.
- Preconditions, resource requirements, and relevant temporal constraints.
- Intermediate-state constraints and target postconditions.
- Evidence references, uncertainty, and qualification scope.
- Cost model and units, when used for ranking.
- Failure behavior, observability, and authorization requirements.

A method proposal MAY originate from an LLM, rule engine, historical trajectory, or domain solver. Its origin MUST be retained. A proposed method is not an executable capability until separately registered and authorized.

## 7. Guard evaluation and uncertainty

Guards use three-valued results: yes, no, indeterminate. For conjunction, any no yields no; all yes yields yes; otherwise the result is indeterminate. For disjunction, any yes yields yes; all no yields no; otherwise the result is indeterminate. Negation preserves indeterminate.

A mandatory guard that is indeterminate MUST NOT be treated as satisfied. Missing evidence, stale dependencies, unsupported coordinate mappings, numerical uncertainty, and exhausted evaluation budgets MUST be represented explicitly. A failed input contract is an input error, not evidence of an impossible transition.

A transition qualification SHOULD return separate judgments for source eligibility, guard satisfaction, intermediate feasibility, target membership, domain qualification, and evidence sufficiency. A policy MAY require additional checks. Execution authorization MUST remain independent.

## 8. Localization interface

```
localize(graph_snapshot, native_state, perspective, policy)
    -> LocalizationResult
```

The result contains candidate channel references, coordinate hypotheses, membership results, evidence references, residuals, and a coverage status. The implementation MUST disclose whether retrieval is exhaustive, conservatively pruned, approximate, or budget-limited.

A candidate omitted by approximate retrieval is not proven infeasible. If multiple channel coordinates are plausible, localization SHOULD preserve alternatives rather than arbitrarily selecting the first. SPEC-002 governs alignment and passage extraction; SPEC-003 and SPEC-004 govern membership and index acceleration.

## 9. Switching interface

```
qualify_transition(snapshot, source_state, edge_ref, proposed_target, policy)
    -> TransitionEvaluation
```

The service MUST verify snapshot consistency, edge type, source scope, method capability, mandatory guards, successor relation, target scope, and relevant domain constraints. It MUST preserve the distinction between prediction and observed outcome.

```yaml
transition_evaluation:
  edge_ref: e1@v1
  graph_ref: graph:demo@v1
  source_state_ref: state:s0@v1
  source_eligibility: 'yes'
  guard_result: 'yes'
  intermediate_feasibility: 'yes'
  target_membership: 'yes'
  domain_qualification: qualified
  evidence_qualification: qualified
  decision: qualified
  execution_authorization: not_evaluated
  evidence_refs: [evidence:fixture@v1]
  residual_refs: []
```

The decision vocabulary is qualified, rejected, indeterminate. Input and service errors are reported separately. A rejected candidate MUST carry a reason and the scope of rejection. A qualified candidate is not a guarantee of future success under changed conditions.

## 10. Selection and objective contracts

```
select(candidates, goal, constraints, objective_policy)
    -> SelectionResult
```

Hard constraints are evaluated before soft objectives. An objective policy MUST declare units, direction of preference, normalization, weights if applicable, and tie-breaking. Costs from different domains MUST NOT be summed without a justified conversion. A Pareto set MAY be returned instead of a scalar ranking.

Selection results include selected, deferred, or rejected; candidate rankings; reasons; unresolved alternatives; and search completeness. If no candidate is qualified, the selector SHOULD return defer or reject according to policy rather than inventing a feasible path.

## 11. Two-Ways CCC over channel graphs

Forward CCC starts from a native state and explores candidate successor channels and methods. Reverse CCC starts from a desired target claim and retrieves candidate predecessor states, required methods, guards, and missing evidence.

```
forward(snapshot, source_state, goal, budget, policy)
    -> SearchResult
reverse(snapshot, target_claim, budget, policy)
    -> RequirementResult
```

Reverse traversal is requirement propagation, not execution of an inverse method. A reverse search MUST distinguish necessary conditions, sufficient conditions under assumptions, and merely proposed conditions. Where a method has no reliable predecessor model, reverse search MAY return unresolved requirements and request a domain solver or active observation.

The intersection of forward and reverse candidate sets is a localization aid. It does not establish path feasibility until the composed state transitions have been qualified.

## 12. Path composition and search

A candidate path contains ordered edge references and intermediate state hypotheses. Adjacent edges MUST agree on compatible state, coordinate, context, and resource semantics. Individually qualified edges may fail when composed because of cumulative resource consumption, time, history-dependent guards, or correlated uncertainty.

```
qualify_path(snapshot, initial_state, path, policy)
    -> PathEvaluation
```

A baseline finite search can use a priority queue over expanded search states:

```text
frontier <- initial state with empty path
while frontier is nonempty and budget remains:
    item <- pop according to objective policy
    if goal is satisfied:
        independently qualify composed path
        if qualified: retain candidate
    for each outgoing transition edge:
        evaluate edge for item.state
        if qualified:
            enqueue each supported successor with updated resources
        else:
            record rejection or unresolved requirement
return candidates, residuals, completeness status
```

The baseline MAY use Dijkstra for nonnegative additive costs on a finite expanded state graph, or A* with a justified admissible heuristic and appropriate reopening policy. Otherwise, no optimality claim is permitted. Cycles require explicit depth, time, or resource limits unless termination is established. Budget exhaustion is not proof of unreachability.

## 13. Switching categories and recursive organization

Channel switching changes the process family being followed. Perspective switching changes the representation of a structural object. Method switching changes the computation or action capability. These operations MAY occur together but MUST have distinct records and qualification requirements.

A qualified graph path MAY be represented as a higher-level CCC trajectory. Its native path references, transition methods, evidence, and abstraction losses MUST remain accessible. Multiple such trajectories MAY form a higher-level channel. Recursive organization SHOULD use explicit abstraction boundaries and bounded expansion; a high-level qualified path does not automatically qualify every possible low-level realization.

## 14. Deterministic worked fixture

Consider a synthetic process with channels A, B, C, D and an initial resource budget of 5 units. All edges except A→B are assumed to satisfy local non-resource guards. The A→B overlap is known, but its mandatory context guard is false.

| Edge | Resource consumption | Objective cost | Local guard |
|---|---:|---:|---|
| A→B | 1 | 1 | no |
| A→C | 2 | 2 | yes |
| C→B | 2 | 1 | yes |
| B→D | 2 | 1 | yes |
| C→D | 3 | 4 | yes |

Assume resources are nonrenewable and objective costs are additive in the same declared unit. All successor states and intermediate constraints are defined by the fixture to be valid except where the stated guards or resource budget fail.

A→B→D is rejected despite its low nominal cost and geometric overlap. A→C→B→D consumes 6 units and is rejected despite each edge being locally feasible under a fresh budget. A→C→D consumes 5 units, costs 6, and is qualified under the fixture assumptions. Reverse search from D identifies B and C as candidate predecessors but must propagate resource requirements to distinguish the composed paths.

If the budget becomes 6, A→C→B→D becomes feasible and has cost 4. This illustrates context-dependent selection rather than a permanent ranking of channels or methods. These are analytically derived expected results, not executed benchmark results.

## 15. Evidence, residuals and explanation

SPEC-005 governs evidence and qualification. Graph services SHOULD emit typed residuals with references to the smallest relevant structural object:

| Residual | Typical localization |
|---|---|
| Localization ambiguity | Node, coordinate, perspective |
| Missing transition | Source/target pair and context |
| Guard failure | Edge and predicate |
| Composition failure | Intermediate state or path prefix |
| Resource mismatch | State and cost model |
| Outcome mismatch | Executed transition and observation |
| Stale dependency | Graph, channel, method or evidence revision |
| Search limitation | Frontier, budget or abstraction |

A residual does not establish its own cause. For example, an unsuccessful transition may reflect an incorrect guard, a stale observation, an unsuitable method, or a changed environment. Candidate repairs MUST be independently qualified. A missing edge MAY motivate active observation or method discovery; it MUST NOT automatically create an executable edge.

## 16. Incremental graph evolution and CDE

Graph revisions MAY add, retire, split, merge, or replace nodes and edges, revise guards, change perspective mappings, or register new candidate methods. The implementation MUST preserve lineage and dependency information.

A change to a channel or method version MUST trigger dependency analysis of affected edge qualifications and cached paths. Reuse of a qualification requires an explicit compatibility argument. Candidate changes SHOULD be applied in an isolated snapshot, checked against hard constraints and independent fixtures, and published atomically only after acceptance.

Rollback restores a prior graph snapshot or publishes a compensating revision. It does not undo external actions already taken. Concurrent updates MUST detect stale base revisions and requalify after rebasing. SPEC-007 defines the detailed evolution contract.

## 17. Execution boundary

A planning service MUST NOT invoke a domain action merely because a graph path is qualified. A separate execution adapter checks authority, current state, freshness, domain policy, and applicable safety constraints. A state change between planning and execution requires revalidation. Actual observations MUST be recorded independently of predictions.

For high-consequence applications, the MVP SHOULD remain in replay or shadow evaluation. Human approval and domain-specific controls are not replaced by graph qualification.

## 18. Complexity and engineering trade-offs

For an explicit graph with n nodes and m edges, adjacency storage is O(n+m), excluding referenced channel geometry and evidence. Expanded-state search may be much larger than the channel graph because resource, context, coordinate, and history variables distinguish states. Dijkstra with a binary heap has O((N+M) log N) time on a finite explicitly represented expanded graph with N states and M edges, excluding transition evaluation cost.

Geometric indexes accelerate candidate localization but do not eliminate guard or composition costs. Reverse adjacency indexes can accelerate predecessor retrieval. Caches MUST include graph, method, evidence, context, and policy dependencies sufficient for correctness. Benchmark reporting SHOULD separate retrieval, qualification, search, and update costs.

## 19. Growing method intelligence

The graph provides a substrate for learning which localization, selection, switching, and composition methods work under which conditions. A method trajectory records the ordered operations and observations of a problem-solving attempt. Multiple qualified attempts MAY form a Method Channel and eventually a Method Channel Graph.

Method learning SHOULD compare alternative methods on independently qualified tasks, including failures and boundary cases. Active imitation MAY propose methods from another domain, but transfer requires explicit semantic mappings and new qualification. A meta-method MAY learn when to request evidence, refine granularity, or change search strategy. Recursion MUST remain bounded by resource and termination policies. SPEC-008 defines the method learning interface.

## 20. Minimum conformance fixtures

The following fixtures are proposed acceptance tests. They have not been executed.

| ID | Fixture | Required behavior |
|---|---|---|
| G01 | Unknown node reference | Report invalid graph |
| G02 | Parallel transition edges | Preserve distinct method identities |
| G03 | Overlap without transition | Do not traverse as executable edge |
| G04 | Symmetric similarity | Do not infer reverse transition |
| G05 | Disjoint channels with qualified connector | Permit candidate transition |
| G06 | False mandatory guard | Reject transition in scope |
| G07 | Unknown mandatory guard | Return indeterminate |
| G08 | Missing method | Report unresolved capability |
| G09 | Incompatible coordinate mapping | Reject or defer qualification with reason |
| G10 | Multiple coordinate hypotheses | Preserve alternatives |
| G11 | Approximate localization | Report incomplete coverage |
| G12 | Stale graph snapshot | Detect version mismatch |
| G13 | Changed method dependency | Invalidate affected qualification |
| G14 | Individually feasible edges exceed cumulative budget | Reject composed path |
| G15 | Same node with different resource states | Do not incorrectly deduplicate |
| G16 | Cycle with finite search budget | Terminate and report limitation |
| G17 | Reverse search without inverse method | Return requirements, not executable inverse |
| G18 | Unreachable goal under incomplete search | Do not claim proven unreachability |
| G19 | Incompatible cost units | Reject scalar ranking unless mapped |
| G20 | Qualified path without execution authorization | Do not execute |
| G21 | Changed state before execution | Require revalidation |
| G22 | Graph split with affected incident edges | Requalify dependencies |
| G23 | Rollback | Restore snapshot without claiming reversal of external effects |
| G24 | Concurrent stale candidate delta | Detect conflict and requalify |
| G25 | Higher-level path abstraction | Retain native provenance and scope |
| G26 | Deterministic fixture in Section 14 | Select A→C→D at budget 5; prefer A→C→B→D at budget 6 |

## 21. MVP acceptance and research roadmap

Phase I uses a small manually registered directed multigraph, deterministic guards, explicit resource states, forward search, reverse requirement retrieval, and the fixtures above. A local file or SQL store is sufficient. No graph database, LLM, or autonomous method generation is required.

Phase II adds versioned incremental graph evolution, multi-perspective localization, and independent path qualification on historical replay. Phase III investigates method channel learning, active observation, cross-domain transfer, and adaptive search policies.

Evaluation SHOULD compare against a flat channel selector, a graph search without context-dependent guards, and a state-aware baseline. Report false acceptance and rejection, unresolved rate, search completeness, qualification cost, memory, update cost, and path feasibility on independent tasks. Compare methods under equivalent evidence and resource budgets. No superiority claim is made before experiments.

## 22. Research navigation and conclusion

- [TCI-007 — Channel Localization, Selection and Switching](../papers/TCI-007-Channel-Localization-Selection-and-Switching.md)
- [TCI-009 — Trajectory Channel Graph Intelligence](../papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md)
- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [SPEC-001 — Data Model](SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md)
- [SPEC-005 — Qualification, Residual and Evidence](SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-007 — Incremental Evolution and Rollback](SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)
- [SPEC-008 — Method Selection and Learning](SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EX-007 — Channel Selection and Switching Lab](../examples/EX-007-Channel-Selection-and-Switching-Lab.md)
- [EXT-001 — Selection and Channel Switching Intelligence](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md)

TCI proposes channel graphs as explicit, evidence-linked objects for process decision intelligence. Their value lies not in graph connectivity alone, but in the qualification, composition, and evolution of typed relationships and methods. Established graph search, guarded transitions, and state-space planning are inherited computational assets, not claimed mathematical inventions. The proposed integration with CCC, Two-Ways CCC, CDE, and growing method intelligence remains subject to implementation, schema reconciliation, independent testing, and related-work review.
