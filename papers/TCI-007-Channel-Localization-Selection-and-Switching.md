# TCI-007 — Channel Localization, Selection and Switching

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*  
Version: v0.1.0 | Status: Specification-first research proposal

## Abstract

A computable trajectory channel is more than a region against which a historical or candidate trajectory can be tested. It can become an addressable object of process decision intelligence. This paper separates channel localization, prospective selection and qualified switching, and proposes an evidence-preserving computational architecture connecting these operations. Cross-section computation provides geometric evidence; native CCC objects, transition models, goals and domain constraints determine whether that evidence supports a decision. Two-Ways CCC supplies a proposed forward–reverse organization of candidate generation and prerequisite discovery. The architecture retains competing candidates, unresolved residuals and versioned decision records as potential inputs to growing method intelligence. The initial MVP uses manually specified policies and verifiable transition models rather than assuming autonomous method discovery.

## 1. From recognition to prospective decision

TCI-001 through TCI-006 establish structural representation, alignment, cross-section construction, hybrid qualification and multi-perspective organization. Their outputs can answer whether a position belongs to a modeled region. A process decision requires additional questions: which channels explain the present state, which are compatible with a desired future, and which transitions can actually be executed?

![Channel localization, selection and switching](../figures/Fig-007-Channel-Localization-Selection-and-Switching.png)

*Figure 7. Native CCC evidence supports candidate localization, prospective selection and transition qualification. Forward and reverse queries meet at explicit prerequisites and residuals; execution feedback returns to the evidence store. Conceptual architecture, not experimental results.*

A channel is neither a policy nor a guarantee of success. It summarizes a family of trajectories under a declared perspective and construction method. A policy chooses actions; a transition model predicts or verifies their consequences. These roles must remain separately addressable.

## 2. Structural objects and decision context

Let a trajectory be an ordered sequence of CCC objects $T=(c_0,\ldots,c_n)$, with a position component $p(c)$ under a specified perspective. Other CCC components retain identity, context, constraints and evidence references. This is a TCI interface convention, not a redefinition of the upstream CCC ontology.

Represent a versioned channel as $C=(I,P,A,S,E,V)$, where $I$ is identity, $P$ is perspective, $A$ is alignment contract, $S$ is a family of cross-sections indexed by shared coordinate $u$, $E$ is provenance and $V$ is version. A channel can have disconnected sections or multiple admissible alignment candidates.

A decision context $D=(z,G,H,B,M)$ contains native state $z$, goal predicate $G$, hard constraints $H$, resource budget $B$, and available transition methods $M$. The state includes process stage and any history required by the domain model. It is not necessarily Markovian in the projected position alone.

The decision context and channel snapshot must be recorded together. Two queries at identical coordinates can legitimately return different decisions when their subjects, resources, histories or goals differ.

## 3. Channel localization

Localization returns a candidate set rather than necessarily a unique channel. For each candidate alignment $(C,u)$, evaluate $p_P(z)$ against $S_C(u)$ using the channel's own plugin. Alignment ambiguity is retained, not silently resolved by choosing the nearest section.

### 3.1 Two-phase localization

1. Retrieve candidate channels and sections through coarse envelopes, indexes, event keys or other admissible retrieval methods.
2. Perform in-situ geometric evaluation, native CCC evidence retrieval and domain qualification for each retained candidate.

A conservative retrieval envelope may discard a candidate only when exclusion is justified under the declared query semantics. Approximate retrieval is allowed but must report its possible recall loss. An absent index entry is not automatically evidence of non-membership.

### 3.2 Independent result axes

| Axis | Example values | Meaning |
|---|---|---|
| Geometric membership | Yes / No / Unresolved | Position relative to modeled section |
| Alignment | Resolved / Ambiguous / Missing | Whether the section coordinate is justified |
| Domain qualification | Pass / Fail / Unknown | Satisfaction of declared native constraints |
| Evidence status | Observed / Derived / Generated | Origin of supporting passage evidence |
| Decision eligibility | Eligible / Rejected / Pending | Result under a specified decision policy |

Evidence origin is not a qualification label. A generated passage can be independently qualified; an observed passage can be irrelevant or invalid for a new context. Unknown must not be encoded as a verified No, even when an operational policy declines to proceed.

## 4. Residuals and candidate organization

For a centroid-radius plugin, one possible geometric residual is $r=\|p-C_0\|-(R+s)$. For a passage union it is $r=\min_j(\|p-p_j\|-r_j)$. The sign indicates membership under the respective exact mathematical model. The latter is not necessarily the signed distance to the union boundary inside overlapping balls.

Keep a residual vector with separately typed components: alignment error, geometric residual, perspective disagreement, constraint violations, missing evidence and prediction error. Units, sign conventions and plugin versions are mandatory. Do not sum heterogeneous residuals without an explicit normalization and interpretation contract.

Candidates may be organized by shared channel identity, granularity, perspective or process stage. A differential tree can refine ambiguous groups. Such refinement must distinguish a more accurate computation of the same predicate from a semantic change to the predicate itself.

## 5. Channel selection

Selection is prospective. A channel containing the present state may be undesirable for the future goal; a channel not containing the present state may be desirable but require a transition.

Define a candidate plan $\pi$ as a finite sequence of domain actions and channel references. Let $F(D)$ be the set of plans satisfying all mandatory constraints, including qualified transitions and budget limits. For a finite nonempty candidate set, a simple MVP policy is

$$\pi^*\in\arg\max_{\pi\in F(D)} U(\pi;D).$$

An illustrative utility is $U=w_g g-w_c c-w_r r-w_t t$, where goal progress, resource cost, risk estimate and duration are normalized using declared scales. Risk is not interchangeable with geometric residual. The weights are policy inputs, not learned facts. Hard constraints are applied before utility ranking and cannot be compensated by a high score.

For uncertain forecasts, report assumptions, uncertainty intervals or scenarios. A conservative policy may require a lower bound on utility or a robust feasibility test. If no feasible plan exists, return No Qualified Plan Found, with search scope and residuals; do not claim global impossibility unless the search is complete under a proven model.

### 5.1 Selection is not classification

Classification asks which known channel best explains an observation. Selection asks which channel or sequence of channels supports an objective. The two may share retrieval methods but differ in their evidence requirements and loss functions.

### 5.2 Multiple perspectives

A spatial channel, temporal channel and logical-stage channel can describe the same process. Candidate selection may use a cheap projection followed by joint qualification. Independent positive projections do not establish joint feasibility. The native CCC relationships and mandatory cross-perspective constraints must be checked before committing a decision.

## 6. Channel switching

A switch is a qualified transition from one channel context to another. It is not merely a change of label or an intersection between geometric regions.

Represent a directed switch candidate as

$$e=(C_a,u_a,C_b,u_b,m,g_e,f_e,k_e,E_e,V_e),$$

where $m$ is a transition method, $g_e$ a guard, $f_e$ a transition relation or model, $k_e$ a cost contract, and $E_e,V_e$ evidence and version references. The source and target may have different coordinate systems; a declared mapping is required when their coordinates are compared.

For a deterministic transition $z'=f_e(z,a)$, qualification requires source compatibility, a satisfied guard, an admissible action $a$, target compatibility of $z'$, and satisfaction of constraints along the transition. For a nondeterministic model, the policy must specify whether all possible outcomes, a certified subset, or a probability bound is required. Probabilistic claims need an independently justified model.

Geometric overlap can suggest switch candidates. It is neither sufficient for a physical transition nor necessary when an admissible connecting trajectory exists. The absence of overlap cannot exclude all possible connectors.

### 6.1 Three distinct changes

| Change | What changes | Required qualification |
|---|---|---|
| Channel switch | Process membership or intended path | Transition feasibility |
| Perspective switch | Representation or computation view | Mapping validity and information loss |
| Method switch | Algorithm or policy used | Capability, compatibility and validation |

These changes can occur together, but must not be conflated. Changing a metric does not move the physical process. Replacing a cross-section plugin does not establish a new feasible action.

### 6.2 Switching stability

Noisy observations near overlapping boundaries may cause repeated switching. A policy can use hysteresis, a minimum dwell interval, explicit switching cost or confidence requirements. Such measures are optional and must never override hard constraints or urgent domain-defined stop conditions. Their effect on responsiveness and missed transitions must be measured.

## 7. Two-Ways CCC: forward and reverse organization

TCI proposes to use the upstream Two-Ways CCC idea as an organizational principle for process decisions. The following contracts are local to TCI and do not assert a universal inverse algorithm.

**Forward query:** Given native state, admissible methods and constraints, generate candidate successor states, trajectories and reachable channel contexts.

**Reverse query:** Given a desired channel context or goal predicate, retrieve or derive candidate prerequisites, predecessor contexts and methods that could satisfy them.

A reverse result is a set of conditions or candidates, not proof that a unique inverse exists. Noninvertible transitions, incomplete evidence and multiple predecessors are expected. Boolean combinations of prerequisites may be represented explicitly, for example $(A\land B)\lor(C\land D)$, while retaining the provenance and scope of each predicate.

Forward–reverse agreement is useful for localization and search pruning only under justified contracts. A candidate found by both directions still requires independent transition qualification. An empty intersection may reflect incomplete search or model mismatch rather than impossibility.

```text
Current native CCC state --> Forward method proposals --> Candidate successors
                                                            |
                                               Qualified candidate matching
                                                            |
Desired goal/channel -----> Reverse prerequisites ----> Candidate predecessors
                                                            |
                                      Native constraints + evidence + residuals
                                                            |
                                             Select / defer / reject / replan
```

This organization connects process search with method learning: repeated failures of a forward method to satisfy reverse prerequisites become structured residuals.

## 8. Channel graph interface

A channel graph is a directed, potentially multi-edge graph whose nodes reference versioned channel contexts and whose edges reference transition candidates. Distinct methods can connect the same pair of nodes. Edges may be proposed, qualified within a scope, rejected, expired or unresolved.

A graph path is a sequence of candidate transitions, not automatically an executable plan. Edge feasibility can depend on resources consumed by earlier edges, accumulated history and time. Graph search must therefore carry the necessary native state or use an explicitly justified state abstraction.

A static shortest-path algorithm is a useful baseline when edge costs are additive, nonnegative and state independent. Otherwise use an appropriate constrained search or dynamic state-space formulation. TCI-009 develops the graph intelligence layer further.

## 9. Worked synthetic example: engineering process routing

Consider a simulated manufacturing process with state $(u,x,b,q)$: normalized progress, a measured process coordinate, remaining resource budget and a Boolean inspection flag. The example is dimensionless and does not prescribe a real industrial procedure.

At $u=0.4$, channel A has section $[1,3]$, B has $[2,4]$, and C has $[5,6]$. The current state is $(0.4,2.5,4,\mathrm{false})$. Localization returns A and B as geometric Yes, C as No. Assume alignment and native state identity are known.

| Candidate | Transition contract | Goal progress | Cost | Eligibility |
|---|---|---:|---:|---|
| Continue A | Validated synthetic stay action | 0.60 | 1 | Eligible |
| Switch to B | Requires inspection flag true | 0.90 | 1 | Rejected now |
| Connect to C | Connector sets x=5.5; cost 3; intermediate constraints pass | 0.95 | 3 | Eligible |

The B guard fails despite geometric overlap. C is reachable in the synthetic model despite disjoint sections. Assume all listed eligible actions meet the remaining constraints, and utility is $g-0.1c$. Continuing A scores 0.50; connecting to C scores 0.65. The policy selects C. These scores are illustrative, not empirical performance measurements.

Suppose a separate inspection action costs one unit and sets the flag true without violating other constraints. Reverse querying B reveals the inspection prerequisite. The two-action plan inspection then B has total cost 2 and assumed goal progress 0.90, giving utility 0.70. With that additional qualified candidate, the selected plan changes to B. This demonstrates why selection depends on the candidate method set, not just the current channel geometry.

If inspection evidence is missing, the plan remains pending until the prerequisite is verified. If the connector's intermediate constraints are unknown, the C plan likewise remains pending. Endpoint membership alone is insufficient.

## 10. Proposed computational contract

```text
localize(native_state, channel_snapshot, query_policy) -> CandidateSet
propose_forward(native_state, methods, decision_context) -> TransitionCandidates
propose_reverse(goal, channel_snapshot, decision_context) -> PrerequisiteCandidates
qualify_switch(candidate, native_state, constraints, evidence) -> TransitionResult
select(qualified_plans, decision_policy) -> DecisionRecord
observe(decision_id, actual_outcome) -> OutcomeResidual
```

These operations may be composed in a single caller but preserve distinct contracts. The initial implementation can use pure functions over immutable snapshots and a deterministic simulator.

```yaml
decision_id: decision-007-example
status: selected
snapshot: synthetic-v1
source_channel: A
candidate_plan:
  - method: inspection
  - method: switch-to-B
    target_channel: B
qualification:
  geometry: yes
  alignment: resolved
  domain: pass
  transition: pass
  scope: synthetic-model-v1
  evidence_refs: [synthetic-guard-1, synthetic-transition-2]
policy:
  id: utility-example-v1
  score: 0.70
  budget_used: 2
  budget_available: 4
execution_status: not_executed
alternatives: [continue-A, connect-to-C]
```

A selected decision is not an executed decision. Execution, observation and outcome qualification require their own records. The example identifiers are local synthetic references, not claims of external evidence.

## 11. Decision loop and failure handling

```text
snapshot = pin_versions(channels, methods, constraints, policy)
candidates = localize(state, snapshot, query_policy)
forward = propose_forward(state, methods, context)
reverse = propose_reverse(goal, snapshot, context)
plans = compose_candidates(candidates, forward, reverse)
qualified = []
for plan in plans:
    result = qualify_plan(plan, state, snapshot)
    retain_evidence_and_residuals(plan, result)
    if result.all_mandatory_checks_pass:
        qualified.append(plan)
if not qualified:
    return defer_with_search_scope_and_residuals()
return select(qualified, policy)
```

Candidate composition is domain dependent and may be bounded by depth, cost or time. Unknown checks remain pending. Before execution, revalidate time-sensitive guards and snapshot compatibility. On a version conflict, recompute affected qualifications rather than mixing stale and current evidence.

If the actual outcome deviates from the prediction, record the discrepancy and invoke the domain's authorized recovery policy. Rollback of a computational decision record does not imply reversibility of a physical action. External actions require their own authorization and recovery semantics.

## 12. Residual-driven branching and method learning

Repeated selection or switching failures may reveal several distinct problems:

- Localization residual: the relevant channel was not retrieved.
- Alignment residual: the wrong stage or coordinate was used.
- Representation residual: a projected view omitted a decisive CCC relationship.
- Transition residual: the guard or successor model was incomplete.
- Policy residual: feasible plans were ranked poorly against independently assessed outcomes.
- Coverage residual: a qualified new experience lies outside existing channel families.

The response should target the source of the residual. A failed transition must not automatically expand a geometric channel. A successful novel trajectory may justify a candidate branch, but requires evidence qualification and comparison against existing structures.

Channel experience learning updates passages, sections and transition evidence. Method learning updates how candidates are retrieved, composed, qualified, ranked or repaired. Keep these two learning targets independently versioned. A proposed policy change can be tested on held-out episodes, compared with a baseline and rolled back in the computational system.

The MVP uses fixed human-authored methods. Future work may use LLM proposals, imitation, counterexamples and controlled transfer to generate candidate methods. LLM output is a proposal rather than a feasibility certificate. TCI-008 and TCI-010 develop evolution and method learning; EXT-001 expands selection and switching intelligence.

## 13. Complexity and implementation boundaries

For $K$ candidate sections, localization cost is retrieval cost plus the sum of plugin evaluation costs. A block index may reduce typical evaluation work, but variable-size addressing and boundary checks prevent a universal constant-time claim. If $N$ finite plans are already enumerated, scoring them is linear in $N$ times the scoring cost; generating them can be combinatorial. With branching factor $b$ and depth bound $h$, an unpruned tree can contain $\sum_{i=0}^{h}b^i$ nodes.

Reverse queries can reduce search effort when prerequisites are selective and cheaply computable. They can also add overhead or exclude valid plans if the reverse model is unsound. Measure retrieval, proposal generation, qualification, ranking and feedback costs separately.

## 14. Cross-domain interpretation

| Domain | Channel | Selection | Switching qualification |
|---|---|---|---|
| Engineering workflow | Qualified process histories | Choose process route | State, resource and inspection guards |
| Market informetrics | Historical event/trajectory patterns | Rank research hypotheses | Regime evidence, uncertainty and constraints |
| AI geometrics | Historical investigation sequences | Choose next observation | Evidence availability, budget and domain rules |
| Software engineering | Calling-path families | Choose implementation method | Preconditions, tests and interface compatibility |
| Logical reasoning | Families of derivations | Choose proof strategy | Rule validity and preserved assumptions |

These are proposed mappings, not demonstrations of equivalent dynamics. Historical market patterns do not establish predictive profitability or causality. In investigation and reasoning, channel membership cannot replace independent evidence or logical validity. The shared architecture concerns organization and qualification, while domain methods remain specialized.

## 15. MVP validation plan

Use a small deterministic simulator with known feasible transitions and a finite plan horizon. Generate training and held-out episodes containing overlap, disjoint connectors, missing guards, noisy boundaries, resource constraints and conflicting perspectives. Preserve ground truth separately from channel construction data.

| Baseline | Purpose |
|---|---|
| Nearest-channel classifier | Measure localization without decision semantics |
| Geometry-only switching | Expose false feasibility from overlap |
| Forward-only constrained search | Compare reverse-query contribution |
| Exhaustive finite-horizon search | Reference feasibility and optimal utility under the synthetic model |
| Fixed-policy hybrid TCI | Evaluate the proposed architecture |

Use equal candidate budgets where relevant; also report unrestricted reference results separately. Record candidate recall, false acceptance and rejection, unresolved rate, feasible-plan rate, utility regret relative to the reference, transition failures, query latency, memory, and search expansions. Report coverage and uncertainty alongside conditional accuracy. Test sensitivity to alignment noise, branching factor and evidence availability.

### Testable hypotheses

- H7.1: Explicit transition guards reduce false feasible switches relative to geometry-only switching on overlap cases.
- H7.2: Forward–reverse organization reduces search expansions or qualification cost at matched feasible-plan recall on tasks with selective prerequisites.
- H7.3: Native joint qualification reduces false acceptance relative to independent projection aggregation on constructed correlation-loss cases.
- H7.4: A stability policy reduces unnecessary switching under boundary noise without unacceptable missed valid transitions.
- H7.5: Typed residual records improve diagnosis and subsequent method revision relative to undifferentiated failure labels, measured on held-out episodes with known failure causes.

These are local hypothesis identifiers; the repository-level registry should map them to the overarching TCI hypotheses. None is reported as validated. Negative results, including reverse-query overhead and poor transfer, are legitimate outcomes.

## 16. Contribution boundaries and open research

State estimation, classification, constrained planning, hybrid automata, reachability analysis, motion planning, graph search and decision theory already address many constituent problems. TCI does not claim their invention. Its proposed contribution is a shared CCC-based organization of experience channels, cross-section plugins, multi-perspective localization, qualified transitions and residual-driven method evolution. Comparative novelty and practical advantages require a systematic literature review and experiments.

Open research questions include how to learn alignment-aware retrieval policies, certify abstract transitions against native models, compose uncertainty across multiple switches, choose useful reverse prerequisites, discover new channel families without overgeneralization, and transfer selection methods across domains without transferring invalid assumptions.

## 17. Repository navigation

- [TCI-002 — CCC-Based Trajectory and Channel Representation](TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)
- [TCI-006 — Multi-Granularity and Multi-Perspective Channels](TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md)
- [TCI-008 — Residual-Driven Channel Evolution](TCI-008-Residual-Driven-Channel-Evolution.md)
- [TCI-009 — Trajectory Channel Graph Intelligence](TCI-009-Trajectory-Channel-Graph-Intelligence.md)
- [TCI-010 — Channel-Based Growing Method Intelligence](TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-006 — Channel Graph and Switching Interface](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md)
- [EX-007 — Channel Selection and Switching Lab](../examples/EX-007-Channel-Selection-and-Switching-Lab.md)
- [EXT-001 — Selection and Channel Switching Intelligence](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links refer to the planned repository structure and may remain unresolved until the corresponding assets are created.

## 18. Conclusion

Localization discovers where a process may be. Selection determines which qualified future is preferable under a declared objective. Switching establishes whether a transition between channel contexts is admissible. Their separation makes historical experience useful without confusing geometric similarity with reachability or desirability.

The proposed TCI architecture combines inexpensive candidate retrieval with native qualification, forward–reverse method organization, versioned decisions and residual feedback. The next research step is to determine whether these objects and interfaces improve decision reliability, reuse and method evolution in independently implemented systems.

**A channel is an organized experience object; a qualified transition is a decision-enabling relation; learning how to discover and use both is a candidate form of growing method intelligence.**
