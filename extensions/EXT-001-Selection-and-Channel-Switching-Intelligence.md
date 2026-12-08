# EXT-001 — Selection and Channel Switching Intelligence

**Trajectory Channel Intelligence (TCI)**  
**Version:** v0.1.0 · Research Extension · Open Engineering Relay  
**Status:** Proposed architecture and testable hypotheses; not a validated autonomous decision system.

## Abstract

Trajectory channels need not remain passive representations of historical experience. They may also become addressable candidate structures for prospective process decisions. This extension investigates the intelligence required to localize a current state, select a suitable channel, discover feasible transitions, prepare missing conditions, and revise decisions as evidence changes. It distinguishes geometric membership from domain qualification and transition feasibility, and proposes a Two-Ways CCC architecture for forward candidate exploration and reverse requirement discovery. Channel selection, perspective switching, and method switching are treated as distinct but cooperating intelligence processes. The extension connects these processes to growing method intelligence, active observation, and constrained delta evolution (CDE), while preserving independent qualification and explicit uncertainty.

## 1. From historical membership to prospective selection

The foundational TCI question is whether a position belongs to a constructed cross-section. This is a local geometric question. A process decision introduces a different question: which future trajectory channel should a subject attempt to follow, given its current state, objectives, constraints, and available evidence?

A historical channel is not a prediction or an instruction. Its historical support may be incomplete, context-dependent, or obsolete. Prospective use therefore requires an additional decision layer rather than a reinterpretation of membership as success probability.

![Channel localization, selection and switching](../figures/Fig-007-Channel-Localization-Selection-and-Switching.png)

The proposed progression is:

1. Locate the current state in candidate channels and perspectives.
2. Qualify their applicability to the current context.
3. Explore candidate future paths and transition requirements.
4. Select, defer, or reject a proposed path under a declared policy.
5. Observe outcomes and localize residuals.
6. Propose independently qualified changes to the decision method or channel structure.

## 2. Structural decision objects

Let a decision state be `z = (subject, CCC_state, context, stage, resources, evidence, version_refs)`. A channel reference identifies an immutable channel version, its coordinate and metric perspective, and its qualification scope. A goal is a predicate over future states rather than merely a target geometric position.

A candidate decision includes a source state, a channel path, proposed transitions, required conditions, expected resource consumption, an objective vector, evidence references, and unresolved assumptions. It is a proposal, not execution authorization.

The same channel may be relevant to multiple subjects, but their resource availability, capabilities, permissions, and transition possibilities can differ. Subject identity and state occurrence must therefore survive localization and graph traversal.

## 3. Five distinct judgments

| Judgment | Question |
|---|---|
| Localization | Which channels and sections are relevant candidates? |
| Membership | Does the represented position belong to the geometric region? |
| Applicability | Does the channel have qualified support for this context? |
| Transition feasibility | Can this subject reach the proposed next state under the declared transition model? |
| Selection | Which qualified candidate best satisfies the decision policy? |

Execution authorization is a further independent judgment. An observed outcome is another distinct record. A positive result at one layer cannot silently substitute for a positive result at another.

Missing evidence is not negative evidence. An indeterminate candidate may trigger observation or deferral, but must not be promoted to qualified merely because competing candidates are worse.

## 4. Channel Graph and switching semantics

A Channel Graph is a typed directed multigraph over versioned channel references. Similarity, overlap, correspondence, refinement, lineage, dependency, and transition edges have different semantics. Only an independently qualified transition edge may support a proposed executable switch, and even that edge must be checked against the current state and policy.

A transition contract should identify source and target scope, guard predicates, state transformation, resource effects, applicable context, evidence, uncertainty, validity interval, and version dependencies. A transition can connect geometrically disjoint channels through a qualified connector. Conversely, overlapping channels may have no feasible transition.

![Trajectory channel graph intelligence](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

Path qualification must replay the evolving state. A sequence of individually plausible edges may fail because an earlier edge consumes resources, changes a guard, or invalidates a later assumption. Graph reachability alone is insufficient.

## 5. Forward Two-Ways CCC

Forward computation starts with the current state and a goal. It retrieves candidate channels, enumerates or searches candidate transitions, propagates state and resource changes, and evaluates the resulting paths.

A bounded search returns qualified candidates, rejected candidates with reasons, and unresolved candidates with missing evidence. It also records whether the search was complete within its declared finite scope. Budget exhaustion is not proof of infeasibility.

Hard constraints precede objective comparison. A candidate with a lower cost cannot compensate for a failed mandatory guard. Among qualified candidates, a declared policy may use lexicographic ordering, Pareto comparison, or a calibrated utility function. Incommensurate quantities must not be added without an explicit transformation.

## 6. Reverse Two-Ways CCC and active condition preparation

Reverse computation starts with a target claim and derives candidate predecessor states, necessary guards, resource requirements, and missing observations. It is requirement discovery, not necessarily mathematical inversion of the forward transition.

For a transition with guard `g(z)` and state transformation `f(z)`, reverse search asks for candidate states satisfying `g(z)` and the target predicate evaluated at `f(z)`. Multiple predecessors, noninvertible transformations, and unknown conditions are legitimate outcomes.

Reverse requirements must be replayed forward before a path is qualified. A missing condition can lead to active observation, resource preparation, an authorized prerequisite action, alternative channel search, or deferral. The system must distinguish discovering a requirement from satisfying it.

This is particularly relevant to the AI Geometrics question, “What have I missed, and what should I investigate next?” The same pattern can support engineering diagnosis and other evidence-dependent decisions.

## 7. A deterministic decision fixture

Reuse the graph from [EX-007](../examples/EX-007-Channel-Selection-and-Switching-Lab.md). Resources and costs are synthetic nonnegative units. All listed transitions except A→B have qualified guards in the fixture. A→B requires a permit that is initially absent.

| Transition | Resource | Cost | Additional guard |
|---|---:|---:|---|
| A→B | 1 | 1 | Permit |
| A→C | 2 | 2 | None |
| C→B | 2 | 1 | None |
| B→D | 2 | 1 | None |
| C→D | 3 | 4 | None |

With budget 5 and no permit, A→C→D is qualified at resource 5 and cost 6. With budget 6 and no permit, A→C→B→D is preferred under minimum cost at resource 6 and cost 4. With a qualified permit and budget 3, A→B→D is preferred at resource 3 and cost 2. With budget 4 and no permit, none of these paths qualifies.

Reverse computation identifies the permit and resource 3 as requirements for the direct alternative; it does not grant the permit. These results are analytic expectations for this extension, not a new benchmark or a claim about real-world process decisions.

## 8. Three levels of switching intelligence

| Level | Switching object | Example | Qualification focus |
|---|---|---|---|
| Channel | Process experience structure | Select an alternative process route | State reachability, domain constraints |
| Perspective | Representation of a shared object | Time to event-progress coordinate | Correspondence, information loss |
| Method | Computing or decision procedure | Centroid-radius to passage union | Applicability, accuracy, resources |

A perspective switch does not necessarily change the underlying process. A method switch does not necessarily change the channel being evaluated. A channel switch may require both a new perspective and a new method, but each change needs its own contract and qualification.

A switching policy may itself become a method object. Repeated failure to select an appropriate perspective or method is a learning residual, not merely a domain error.

## 9. Multi-perspective and multi-granularity selection

Coarse localization can retrieve candidate channels cheaply; finer geometry, native CCC evidence, and domain constraints can then qualify them. This is a candidate two-phase localization architecture. Coarse exclusion is safe only where the approximation is conservative for the target claim.

Different perspectives may expose complementary evidence. Independent marginal memberships do not imply joint membership. The system should preserve cross-perspective correspondence, report conflicting results, and return to native evidence where needed.

Granularity selection can be governed by expected information gain, uncertainty, cost, and the consequence of a wrong decision. These quantities require domain-specific definitions and calibration. A low-cost approximation should not be used as a substitute for required exact qualification.

## 10. Dynamic and multi-subject process decisions

In dynamic environments, a subject's available channels can change as other subjects act, resources change, or new evidence arrives. A qualified path is therefore scoped to a snapshot and a set of assumptions, not guaranteed to remain feasible indefinitely.

Candidate methods include receding-horizon reevaluation, event-triggered requalification, and bounded alternative-path search. A switching policy may account for switching cost, dwell time, and hysteresis to avoid unnecessary oscillation. Such stabilization must not override hard constraints or urgent invalidation of a path.

Multi-subject interaction should be modeled explicitly through state dependencies, shared resources, and evidence of intervention. Correlation between a subject's action and a channel residual is not sufficient to establish causality. This extension does not specify operational adversarial tactics.

## 11. Residual localization and CDE

| Residual | Candidate response |
|---|---|
| No relevant channel | Expand search or acquire observations |
| Geometric false acceptance | Refine region or change construction method |
| Failed transition guard | Discover missing condition or alternative path |
| Resource exhaustion | Replan with updated budget |
| Context drift | Requalify applicability or branch |
| Perspective disagreement | Inspect native evidence and correspondence |
| Repeated selection failure | Revise selection policy or capability boundary |
| Outcome discrepancy | Investigate model assumptions and causal alternatives |

Residuals trigger diagnosis, not automatic structural change. Candidate deltas may alter channel geometry, graph edges, perspective correspondence, or method policies. Stage changes against a pinned base snapshot, invalidate affected certificates, independently qualify, and publish atomically when supported. Retain lineage and rejected candidates. Rollback restores a versioned computational structure; it cannot undo external actions.

See [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md) and [EXT-002](EXT-002-Residual-Driven-Channel-Branching-Intelligence.md).

## 12. Growing selection and switching methods

A decision episode can be represented as a method trajectory: localization request → candidate retrieval → qualification → selection → observation → residual → candidate repair. Multiple qualified episodes may form a Method Channel, organized by task context and capability boundary.

Learning should distinguish experience growth (new domain observations), method growth (new selection or switching procedures), and meta-method growth (better procedures for discovering and qualifying methods). Active imitation can propose alternative paths or policies from another system or an LLM, but imported proposals must undergo target-specific qualification.

A method registry should record supported contexts, known counterexamples, unknown regions, resource contracts, and versioned evidence. Learning may revise these records without necessarily changing executable code. See [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md) and [EXT-003](EXT-003-Cross-section-and-Channel-Method-Learning.md).

## 13. Cross-domain engineering relay

| Domain | Candidate channel object | Independent qualification |
|---|---|---|
| Market Informetrics | Event and regime trajectories | Temporal validity, intervention, risk constraints |
| AI Geometrics | Historical observation and investigation trajectories | Geological evidence, observation uncertainty, feasibility |
| Engineering operations | Process and diagnostic trajectories | Physical constraints, operating procedures |
| Business decisions | Workflow and resource trajectories | Authority, policy, dependencies, outcomes |
| AI coding | Calling paths and repair trajectories | Tests, interface contracts, permissions |

These are candidate mappings, not validated domain deployments. The shared TCI core should preserve domain-specific metrics, state semantics, and authorization rather than impose one universal decision objective. Existing professional software may supply qualified transition models or candidate methods through adapters.

## 14. MVP protocol and evaluation

Start with a finite graph, deterministic guards, explicit state propagation, nonnegative additive resource consumption, and a fixed selection policy. Use exhaustive enumeration as a small-fixture oracle. Compare a membership-only baseline, unqualified graph reachability, forward qualified search, and forward plus reverse requirement discovery.

Measure false feasible-path acceptance, false rejection, goal satisfaction under replay, search cost, unresolved requirement detection, and switching frequency. Report denominators, budget exhaustion, and coverage separately. Use held-out graph families and contexts for any learned policy. For dynamic experiments, introduce controlled guard changes and measure requalification latency and stale-plan rejection.

Suggested conformance fixtures:

- Overlapping channels without a transition must not produce a qualified switch.
- Disjoint channels with a qualified connector may produce a feasible path.
- A locally feasible edge sequence with excessive cumulative resources must fail.
- A missing permit must remain unresolved or rejected according to policy, not silently satisfied.
- Reverse requirements must pass forward replay before selection.
- A stale snapshot must trigger requalification.
- Budget exhaustion must be distinguishable from proven infeasibility.
- Perspective and method switching must preserve independent audit records.
- Rejected candidate deltas must leave the active snapshot unchanged.

No new executable implementation or empirical evaluation is supplied by this extension. EX-007 provides the companion deterministic lab; integration and dynamic tests remain future work.

## 15. Testable hypotheses and competing explanations

**H-EXT1-A:** Qualified transition search reduces false feasible-path acceptance relative to membership-only and unqualified reachability baselines. Test on independently labeled graph fixtures; control for search budget.

**H-EXT1-B:** Reverse requirement discovery improves identification of missing prerequisites relative to forward-only search under matched computation. A competing explanation is simply greater search coverage; measure and control coverage.

**H-EXT1-C:** Multi-granularity localization reduces total computation while preserving required qualification accuracy. Index construction, memory, and update costs must be included.

**H-EXT1-D:** Residual-driven switching policy evolution improves held-out decision performance relative to a fixed policy. Control for additional observations, model capacity, and tuning budget; report regressions and abstention.

**H-EXT1-E:** Shared selection interfaces reduce cross-domain integration effort without degrading domain qualification. Compare adapter effort, maintenance cost, and correctness against domain-specific baselines.

A negative result should narrow the capability boundary rather than be discarded. These hypotheses do not establish novelty over planning, constrained graph search, hybrid systems, or adaptive control. A systematic related-work comparison remains open.

## 16. Open relay questions

How should channel identity persist through context changes? When should a connector be promoted to a channel in its own right? How can uncertainty in transition effects be propagated without confusing confidence with geometric distance? Which reverse requirements are necessary, sufficient, or merely useful? How should switching costs and observation value be learned? When does repeated method switching indicate a missing perspective or a new method family?

These questions are intentionally left open for incremental research and independent implementation. The MVP need not solve them before establishing the basic qualification contracts.

## 17. Conclusion

Trajectory Channel Intelligence extends historical experience organization into a candidate architecture for prospective decision intelligence. The essential transition is from asking whether a state belongs to an experience region to asking which qualified process path can achieve a goal, under what conditions, and with what evidence. Two-Ways CCC links forward possibilities to reverse requirements; typed Channel Graphs preserve transition semantics; residuals and CDE support controlled evolution. The longer-term research opportunity is to learn not only which channel to select, but how to discover, qualify, switch, and improve the methods of selection themselves.

## Internal reading map

- [TCI-007 — Channel Localization, Selection and Switching](../papers/TCI-007-Channel-Localization-Selection-and-Switching.md)
- [TCI-009 — Trajectory Channel Graph Intelligence](../papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md)
- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-006 — Channel Graph and Switching Interface](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md)
- [EX-007 — Channel Selection and Switching Lab](../examples/EX-007-Channel-Selection-and-Switching-Lab.md)
- [EX-008 — Residual-Driven Channel Branching Lab](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md)

All links refer to the planned TCI repository layout. External literature verification and cross-file schema reconciliation remain release-review tasks.
