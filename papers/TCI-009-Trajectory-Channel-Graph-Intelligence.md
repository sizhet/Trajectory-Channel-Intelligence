# TCI-009 — Trajectory Channel Graph Intelligence

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

Version: 0.1.0 | Status: Research proposal and specification-first design

## Abstract

A trajectory records an ordered process experience. A trajectory channel organizes a family of such experiences into a computable region under a declared perspective. Neither object alone represents the intelligence required to move between experience families, compose process alternatives, or revise the organization of experience. This paper proposes the Trajectory Channel Graph (TCG), a typed, versioned graph whose nodes reference channel intelligence objects and whose edges represent explicitly qualified structural relationships or candidate process transitions. It combines channel localization, forward and reverse candidate generation, transition qualification, differential organization, and constrained delta evolution. The graph is intended as a reusable substrate for process decision systems and growing method intelligence. Its proposed advantages remain hypotheses rather than demonstrated performance results.

**Keywords:** CCC, trajectory channel, channel graph, Two-Ways CCC, switching, differential tree, CDE, method learning.

## 1. Motivation and research question

[TCI-007](TCI-007-Channel-Localization-Selection-and-Switching.md) separates localization, selection and switching. [TCI-008](TCI-008-Residual-Driven-Channel-Evolution.md) introduces reversible channel evolution. Their combination raises a further question: how can a system organize many evolving channels without reducing them to either a flat catalog or a monolithic process program?

A graph can externalize relationships that would otherwise remain embedded in application code. It can preserve alternative process families, distinguish similarity from reachability, and make the methods governing transitions independently inspectable. The research objective is not a new general graph theory, but a structural computing contract for graphs of experience regions.

![Trajectory Channel Graph Intelligence](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

*Figure 9. Proposed architecture: CCC trajectories form channels; typed relationships and qualified transition methods form a graph; forward and reverse search, execution feedback and residual-driven evolution operate over versioned graph objects. Conceptual architecture, not experimental evidence.*

## 2. Recursive organization of experience

The proposed organization is:

| Object | Primary role | Qualification question |
|---|---|---|
| CCC | Native structural carrier | What is the local state and its evidence? |
| Trajectory | Ordered CCC occurrences | Is the observed or proposed sequence coherent? |
| Bundle | Collection of trajectories | Are the experiences comparable? |
| Channel | Computable experience family | Does a state or segment belong under a declared perspective? |
| Channel graph | Relations among channel families | Can a proposed relationship or transition be justified? |
| Method intelligence | Methods operating on these objects | Which method works under which conditions? |

A graph path is not automatically a native trajectory. It is a higher-level sequence of channel visits and transition proposals. Once grounded in native states, events and qualified methods, it may be represented as a higher-level CCC trajectory. This permits recursive organization without asserting that all abstraction levels are interchangeable.

## 3. Formal graph model

Let a graph snapshot be

$$G^v=(V^v,E^v,\Pi^v,\mathcal{M}^v,\mathcal{Q}^v),$$

where $v$ identifies an immutable snapshot, $V$ contains channel references, $E$ contains typed directed relations, $\Pi$ identifies perspective contracts, $\mathcal M$ references methods, and $\mathcal Q$ references qualification records. Parallel edges are permitted because the same pair of channels may admit distinct transition methods or contexts.

A node references a channel identifier and version, not merely a centroid. Its contract includes coordinate system, valid process interval, native CCC references, construction plugin, evidence scope, and domain constraints. A channel may be disconnected in its geometric representation; its node does not assert internal reachability.

A runtime search state should generally be richer than a node identifier:

$$z=(c,u,x,h,b),$$

where $c$ is a channel version, $u$ a process coordinate, $x$ the native state, $h$ relevant history, and $b$ remaining resources. The implementation may compress this state only when the compression preserves the decisions required by the declared task. Graph cycles are allowed, but repeated visits need not represent identical states.

## 4. Edge taxonomy and semantics

| Edge type | Meaning | Traversable as a process action? |
|---|---|---|
| Similarity | Related experience under a metric | No |
| Overlap | Shared geometric region under aligned coordinates | No |
| Correspondence | Cross-perspective mapping | No, unless separately qualified |
| Refinement | Granularity or abstraction relationship | No |
| Lineage | Version, split, fork or merge provenance | No |
| Dependency | Declared prerequisite relationship | Not by itself |
| Transition | Proposed process change with a method and guard | Only after qualification |

Structural relations and executable transitions must be distinct even if displayed in one graph. Symmetric similarity does not imply symmetric transitions. A reverse search index does not create a reverse executable action.

A transition edge can be represented by

$$e=(c_s,c_t,m,g,F,D,K,Q),$$

with source and target channel references, method $m$, guard $g$, transition model $F$, applicability domain $D$, cost contract $K$, and evidence/qualification record $Q$. The transition model may be deterministic, set-valued or stochastic; the choice must be declared. Edge qualification is scoped to a context, version and evidence set rather than a universal certificate.

## 5. Transition qualification

Given state $z$ and edge $e$, qualification checks source membership, guard satisfaction, method applicability, resource feasibility, intermediate-state constraints, target membership and evidence sufficiency. Geometry is one input, not the final authority.

For a deterministic transition with intermediate trace $\tau$, an illustrative acceptance condition is

$$g_e(z)\land D_e(z)\land \operatorname{ValidTrace}(\tau)\land \operatorname{TargetQualified}(F_e(z)).$$

Each predicate must have declared semantics. Unknown evidence is not silently converted into either truth or falsity. Use `PASS`, `FAIL`, and `UNRESOLVED` for the composite decision; a geometric plugin may retain its Boolean membership interface when its inputs are valid. For stochastic transitions, a domain-approved risk policy is needed; expected success alone does not certify safety.

A connector between geometrically disjoint channels can be qualified through a valid intermediate process. Conversely, overlap can coexist with incompatible prerequisites. Even within one channel, two states may not be mutually reachable.

## 6. Two-phase graph localization

First retrieve candidate nodes using channel coordinate, coarse bounds, Variable-size Block Index, metadata or perspective-specific similarity. Then qualify candidates against native CCC evidence, exact local geometry and domain constraints. See [TCI-005](TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md) and [TCI-006](TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md).

The first phase may use approximate retrieval, but any completeness claim requires a conservative candidate envelope or an explicit recall guarantee. A missed candidate cannot be recovered by exact evaluation of the remaining candidates alone. Preserve multiple plausible channel assignments rather than forcing a single nearest node. An empty candidate set is a residual, not evidence that no feasible process exists.

## 7. Two-Ways CCC over channel graphs

Forward organization starts from the current native state and proposes applicable methods, successors and candidate channels. Reverse organization starts from a desired channel or outcome and derives candidate prerequisites, predecessor states and methods. Reverse computation can use a preimage, constraint solver, regression operator or domain-specific proposal method; it need not be a numerical inverse.

For target state set $Y$, the deterministic preimage is

$$\operatorname{Pre}_e(Y)=\{z\in D_e:g_e(z)\land F_e(z)\in Y\}.$$

Approximate preimages are proposals unless their guarantees are established. Forward and reverse candidates meet through compatibility of native state, coordinate, context, resource and evidence. Matching channel identifiers alone is insufficient.

This is an application-level interpretation of Two-Ways CCC, not a replacement for its upstream specification. Bidirectional graph search is an available implementation baseline, not the entirety of Two-Ways CCC intelligence.

## 8. Selection and graph search

The MVP uses a manually configured objective and a finite search budget. For additive nonnegative costs and a sufficient state representation, Dijkstra-style search is a suitable baseline. A* requires an admissible heuristic for its usual optimality guarantee; other algorithms are needed for negative costs, uncertainty, temporal constraints or non-additive objectives.

A feasible plan is a sequence of transition methods with a consistent witness trace. Hard constraints filter candidates before utility ranking. Where objectives conflict, retain Pareto alternatives or use a declared policy rather than inventing a universal scalar score. Confidence is not a cost unless an explicit calibrated conversion is defined.

```text
plan(snapshot, initial, goal, budget):
    starts = qualify(localize(snapshot, initial))
    targets = reverse_propose(snapshot, goal)
    frontier = initialize(starts, targets)
    while frontier not empty and budget remains:
        candidate = choose(frontier)
        if candidate meets goal:
            result = qualify_full_trace(candidate)
            if result == PASS: return candidate
        for edge in applicable_transition_edges(candidate):
            outcome = qualify_transition(candidate.state, edge)
            if outcome == PASS: enqueue(successor(candidate, outcome))
            if outcome == UNRESOLVED: record_evidence_request(candidate, edge)
            if outcome == FAIL: record_residual(candidate, edge)
    return NO_QUALIFIED_PLAN_WITHIN_BUDGET
```

The pseudocode assumes a finite, budgeted search and omits domain-specific successor enumeration. A budget-exhausted result does not prove infeasibility. An execution controller must recheck changing guards and observe actual outcomes.

## 9. Worked synthetic example: resource-dependent process selection

Consider a benign manufacturing workflow with channels A (prepared), B (inspection), C (conditioning), and D (completed). A and B overlap in a projected measurement space; C is disjoint from A. A native Boolean readiness flag is initially false. Costs are synthetic units.

| Edge | Guard | Effect | Cost |
|---|---|---|---:|
| A → B | ready | preserve readiness | 1 |
| A → C | true | set ready=true | 2 |
| C → B | ready | preserve readiness | 1 |
| B → D | ready and inspection passes | complete | 2 |
| C → D | true | complete via alternate qualified process | 6 |

Assume all intermediate traces and target memberships pass for the applicable edges, inspection passes, and available budget is 6. The apparently short A→B→D path costs 3 but fails the first guard. A→C→D costs 8 and exceeds the budget. A→C→B→D costs 5 and is feasible under the stipulated assumptions.

Reverse organization from D proposes inspection or the alternate process. The inspection route requires readiness; the forward conditioning method supplies it. This demonstrates why native state must accompany graph search and why projected overlap is not a transition certificate. It is a constructed arithmetic example, not a benchmark or an empirical manufacturing claim.

If inspection subsequently fails, the system must invalidate the affected plan suffix and record the outcome residual. It must not mark the entire B channel invalid on the basis of one observation.

## 10. Multi-granularity and multi-perspective graphs

A coarse graph may group fine channels into a higher-level node. Its edges should identify whether they are existential candidate summaries, universal guarantees, or merely descriptive relations. An existential coarse edge can help retrieval but cannot certify every member transition. A coarse path can also combine incompatible fine-level witnesses; full path qualification must check continuity of the shared state.

Different perspectives may organize the same native experiences into different graphs. Correspondence edges retain source and target perspective versions, mapping uncertainty and native evidence references. A perspective switch changes the representation; it does not itself change the world state. A method switch changes the computational or operational procedure. A channel switch changes the process family being followed. Keep these three operations distinct.

Differential trees can organize graph families and local refinement. Cross-links remain graph relations rather than being forced into a tree. The hypothesis is that local refinement and selective perspective switching reduce unnecessary computation without losing decision-relevant evidence.

## 11. Graph evolution through CDE

Use constrained delta evolution to isolate candidate changes from the published graph. Candidate operators include node addition, edge addition, edge guard revision, channel split, merge, fork, retirement, perspective remapping and method replacement. A split requires requalification of incident transitions; a merge does not automatically inherit the union of executable edges.

```text
base snapshot → localized residual → candidate delta
              → isolated candidate graph → replay and qualification
              → accept / defer / reject → versioned publication
```

Publication should atomically expose a consistent set of node, edge, method and evidence versions. An MVP may use immutable snapshots and a current-version pointer. Rollback restores a previous graph configuration, not physical actions already executed. External side effects require domain-specific recovery or compensation.

Maintain lineage independently from executable transitions. Retired nodes may remain available for historical replay. Concurrent edits require conflict detection and requalification; a successful local update does not imply global consistency.

## 12. Residuals and diagnosis

| Residual | Example | Candidate response |
|---|---|---|
| Localization | No suitable channel | Retrieve evidence or propose new channel |
| Alignment | Incompatible process coordinates | Revise alignment method |
| Transition | Guard predicted pass but failed | Inspect guard, context or model |
| Composition | Individually feasible edges do not compose | Preserve richer state or revise connector |
| Outcome | Executed result differs from prediction | Requalify model and evidence |
| Perspective | Different graphs disagree | Return to native CCC evidence |
| Cost | Budget estimate differs from observed cost | Revise cost model |
| Search | Feasible alternative missed under budget | Improve candidate organization |

Residuals should carry expected and observed values, context, versions, evidence references and diagnostic status. A residual proposes investigation; it is not proof of a particular cause. Multiple competing explanations may coexist.

## 13. Graph-based method intelligence

Experience learning changes nodes, edges and evidence. Method learning changes how the system constructs, retrieves, qualifies, searches, composes and evolves those objects. A successful path is an instance of a method application, not necessarily a reusable method.

A candidate method asset should specify applicability conditions, required inputs, procedure, expected effects, cost model, counterexamples, provenance and qualification status. Repeated successful paths may suggest a reusable path family, but a candidate abstraction must be tested on held-out cases and against competing methods.

The upstream research directions MET, DGML-IFL, IBMT and GRMI motivate method extraction, counterexample-driven growth, controlled imitation and rule qualification. TCI supplies a proposed explicit graph substrate for these processes. The graph does not by itself implement autonomous method learning.

A useful future relay is to organize method execution traces as trajectories, group related traces into method channels, and construct a method channel graph. This introduces a recursive relationship between domain process graphs and method graphs. To avoid uncontrolled recursion, each invocation needs a declared abstraction level, resource budget and termination condition.

## 14. Proposed implementation contract

The following illustrative record is a design proposal aligned with the planned [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md). It is not a finalized serialization standard.

```yaml
graph_id: TCG-DEMO
snapshot: 1
nodes:
  - {channel_id: A, version: 1}
  - {channel_id: B, version: 1}
  - {channel_id: C, version: 1}
edges:
  - edge_id: E-AB-overlap
    type: overlap
    source: {channel_id: A, version: 1}
    target: {channel_id: B, version: 1}
    executable: false
    perspective_ref: projected-measurement-v1
  - edge_id: E-AC-transition
    type: transition
    source: {channel_id: A, version: 1}
    target: {channel_id: C, version: 1}
    method_ref: conditioning-v1
    guard_ref: guard-AC-v1
    transition_model_ref: model-AC-v1
    cost_contract_ref: synthetic-cost-v1
    evidence_refs: [synthetic-case-AC]
    qualification_status: candidate
```

The synthetic record deliberately marks the transition as a candidate; runtime qualification is required before traversal. References are illustrative identifiers, not external files.

Suggested interfaces:

```text
localize(snapshot, native_state, perspective) -> CandidateSet
propose_forward(snapshot, state, policy) -> TransitionCandidates
propose_reverse(snapshot, target, policy) -> PrerequisiteCandidates
qualify_transition(snapshot, state, edge, context) -> QualificationResult
plan(snapshot, state, goal, budget) -> PlanResult
observe_outcome(plan_ref, observed_trace) -> ResidualSet
propose_delta(snapshot, residuals) -> CandidateDeltaSet
qualify_delta(snapshot, delta, validation_policy) -> DeltaDecision
publish_delta(snapshot, qualified_delta) -> NewSnapshot
```

Each result should preserve version references, evidence, unresolved conditions and reason codes. Planning and execution are separate capabilities. A planner must not acquire execution authority merely because it can propose a path.

## 15. Complexity and engineering boundaries

For a stored graph with $n$ nodes and $m$ edges, adjacency storage is typically $O(n+m)$ excluding channel geometry, evidence and method assets. Dijkstra with a binary heap on a finite explicit state graph has a conventional bound of $O((n_s+m_s)\log n_s)$, where $n_s,m_s$ count expanded state nodes and edges, not necessarily channel identifiers. Qualification costs, candidate generation and state construction are additional. Continuous state, history-dependent guards and resource combinations can cause a much larger search space.

Indexing may reduce candidate retrieval work but cannot eliminate transition qualification. Lazy edge evaluation, cached certificates with explicit invalidation, bounded search and coarse-to-fine organization are candidate optimizations. No constant-time graph search or universal optimality is claimed.

## 16. Cross-domain applications

In engineering, nodes may represent qualified operating regimes and edges validated process changes. In AI Geometrics, channels may organize historical observation and investigation sequences, with edges representing evidence-qualified next-step proposals. In Market Informetrics, channels may represent historical event or regime families; transitions are hypotheses under nonstationarity, not guaranteed profitable actions. In software engineering, nodes may represent development or repair method families, with edges gated by tests and dependency constraints.

The shared graph contract does not replace domain physics, legal reasoning, market uncertainty or software verification. Each application supplies its own native CCC semantics, transition models and qualification policy. Logical channels in LLMs are a separate research hypothesis discussed in [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md); graph-like behavior is not evidence that a model literally stores this graph.

## 17. MVP and validation plan

Start with a small synthetic directed multigraph, finite native states, explicit guards, deterministic transition methods, nonnegative costs and manually defined objectives. Implement forward search, reverse prerequisite retrieval, full-trace qualification, residual recording and one reversible graph delta. Use [EX-007](../examples/EX-007-Channel-Selection-and-Switching-Lab.md) and [EX-008](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md) as planned labs.

Compare four configurations: geometric adjacency only; typed graph with guards; typed graph with forward and reverse candidate organization; and the latter with versioned residual-driven updates. Use identical task sets and explicit budgets. Include disconnected but reachable channels, overlapping but incompatible channels, resource-dependent revisits, incompatible coarse witnesses, stale edge versions and unresolved evidence. For finite cases, exhaustive enumeration supplies an oracle when computationally practical.

Measure false feasible plans, missed feasible plans, objective gap, expanded states, qualification calls, wall-clock time, memory, update cost, regression failures and rollback consistency. Separate search failure from model failure. Report uncertainty across repeated randomized cases and retain counterexamples. No experiment has yet been conducted for this paper.

## 18. Testable hypotheses

| ID | Hypothesis | Falsification criterion |
|---|---|---|
| TCG-H1 | Typed transition qualification reduces false feasible plans relative to geometric adjacency | No reduction on controlled guard-conflict cases |
| TCG-H2 | Forward/reverse candidate organization reduces search work at matched feasibility recall | No improvement or unacceptable recall loss under equal budgets |
| TCG-H3 | Coarse-to-fine graphs reduce qualification cost while preserving required witness validity | Cost does not decrease or invalid plans pass |
| TCG-H4 | Local versioned deltas reduce update work relative to full rebuilds on localized changes | No savings or inconsistent published snapshots |
| TCG-H5 | Explicit graph method assets improve held-out method selection relative to instance-only retrieval | No generalization gain at matched evidence and compute budgets |

These are paper-local identifiers to be mapped to the repository-wide hypotheses registry. They are not validated claims.

## 19. Contribution boundaries and related work

Directed multigraphs, state-space planning, hierarchical planning, automata, hybrid systems, roadmap planning, constraint programming, graph search and versioned data structures provide established conceptual and algorithmic baselines. TCG should be compared with these rather than presented as their replacement. The proposed contribution is the joint organization of CCC-based experience channels, typed transition semantics, multi-perspective qualification, reversible evolution and explicit method-learning assets. A systematic literature review and novelty assessment remain open; see the planned [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

## 20. Open relays and research navigation

Open questions include continuous-state reachability, uncertainty-aware reverse proposals, multi-agent interference, graph abstraction guarantees, distributed version consistency, active evidence acquisition, and learning the choice of graph organization itself. Keep these outside the initial MVP unless a concrete lab requires them.

Related papers and extensions:

- [TCI-002 — CCC-Based Trajectory and Channel Representation](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)
- [TCI-007 — Channel Localization, Selection and Switching](TCI-007-Channel-Localization-Selection-and-Switching.md)
- [TCI-008 — Residual-Driven Channel Evolution](TCI-008-Residual-Driven-Channel-Evolution.md)
- [TCI-010 — Channel-Based Growing Method Intelligence](TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [EXT-001 — Selection and Channel Switching Intelligence](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md)
- [EXT-002 — Residual-Driven Channel Branching Intelligence](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md)
- [SPEC-007 — Incremental Channel Evolution and Rollback](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md)

## 21. Conclusion

A trajectory channel graph is proposed as an explicit organization of experience families and the qualified methods connecting them. Its central distinction is between descriptive structural relations and executable process transitions. Forward and reverse organization can generate candidates; native evidence and domain constraints must qualify their composition. Residual-driven, reversible graph evolution then provides a path from static process organization toward growing experience and method intelligence.

The next research step is not to assume a universal graph planner, but to implement a small verifiable graph and investigate which organization and evolution methods actually improve decisions. The long-term objective is to make the methods of using and growing trajectory channel graphs themselves learnable.
