# EXT-003 — Cross-section and Channel Method Learning

**Trajectory Channel Intelligence (TCI) — Research Extension**  
**Version:** v0.1.0  
**Status:** Specification-first research proposal; open engineering relay

## Abstract

Trajectory Channel Intelligence (TCI) provides an open family of methods for organizing historical CCC trajectories into computable experience regions. This extension investigates a reciprocal relationship: methods can learn to construct and govern trajectory channels, while trajectories and channels can themselves organize the experience of solving problems and evolving methods. We propose a versioned Method Registry, explicit capability boundaries, residual localization, active imitation, bidirectional CCC computation, and constrained delta evolution (CDE) as the basis of this reciprocal learning loop. The central hypothesis is that qualified method trajectories, organized into reusable method channels, can improve method selection, adaptation, composition, and transfer beyond parameter tuning alone. This is a research proposal, not a claim of implemented autonomous method learning.

## 1. Motivation and scope

The first TCI computing primitives answer whether a position belongs to a historical cross-section. The next layers answer which channel to select, whether a transition is feasible, and how a channel should evolve. Each question admits competing methods. Consequently, choosing the method becomes a computational problem in its own right.

The proposed extension has two complementary directions:

- **Method Learning for Trajectory Channels:** learn which alignment, extraction, construction, indexing, qualification, selection, switching, and evolution methods are appropriate.
- **Trajectory Channels for Method Learning:** represent the experience of solving these problems as ordered method trajectories, and organize qualified variations into method channels.

The second direction does not require all logical processes to have Euclidean geometry. A method channel may be a typed graph, a constrained sequence family, a metric region, or a hybrid structural object. A cross-section may represent a common decision stage rather than a physical plane.

![Channel-based growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

## 2. Three levels of learning

| Level | Learning object | Example | Qualification |
|---|---|---|---|
| Experience learning | Channel state and evidence | Add a qualified passage | Membership and domain replay |
| Method learning | Method, configuration, or selection policy | Replace a global envelope with a local union | Independent comparison on held-out cases |
| Meta-method learning | Procedure for discovering and improving methods | Learn when to imitate, search, branch, or defer | Improvement across independent method-learning episodes |

These levels are roles, not mutually exclusive implementation modules. Parameter adjustment may be part of method learning, but changing a radius alone does not establish that a system has learned how to choose or invent methods. Meta-method learning is bounded by explicit budgets and termination policies; recursion is not a requirement for unbounded self-modification.

## 3. Method families and compositional boundaries

| Family | Inputs | Outputs | Representative residual |
|---|---|---|---|
| Alignment | Native trajectories, coordinate perspective | Partial correspondences | Incorrect stage matching |
| Extraction | Correspondences, section definition | Passage occurrences | Ambiguous crossing |
| Construction | Qualified passages, configuration | Cross-section representation | False acceptance |
| Indexing | Region, resolution, budget | Certified blocks and lookup structure | Excessive fallback or stale certificate |
| Qualification | Claim, evidence, constraints | Qualified/rejected/indeterminate | Missing evidence |
| Selection | State, goal, candidate channels | Ranked qualified candidates or abstention | Poor applicability |
| Switching | Source state, typed transition | Candidate target state and obligations | Guard failure |
| Evolution | Residual, snapshot, candidate delta | Qualified new snapshot or no change | Regression |

The families should have independently versioned interfaces. Composition requires compatible coordinate semantics, units, provenance, evidence policy, resource constraints, and output contracts. A successful component does not certify the entire pipeline.

## 4. Method Registry and capability boundaries

A method record references its implementation, version, family, input/output contracts, configuration, applicability predicates, evidence, resource requirements, side effects, and lineage. See [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md) for the proposed interface.

A capability boundary distinguishes:

1. Hard preconditions that must hold before use.
2. Empirically supported operating conditions, with evidence scope.
3. Known counterexamples and failure modes.
4. Unexplored conditions and uncertainty.
5. Resource and authorization limitations.

Capability is not a single scalar confidence. A method may be accurate in a known context but too expensive for an in-situ query, or geometrically valid but unsuitable for a domain decision. Unknown applicability is not a positive qualification.

A registry can retain competing methods without forcing an immediate winner. Registration is distinct from qualification, and qualification is distinct from deployment authorization.

## 5. Method trajectories as CCC sequences

Let a method episode be an ordered sequence of CCC-based occurrences:

`T_m = (c_0, c_1, ..., c_n)`.

Each occurrence may reference a problem state, goal, context, method call, configuration, evidence, result, residual, and resource consumption. Native evidence and occurrence identity are preserved. The same method name at two different stages does not imply the same state.

A typical episode is:

`Observe → Localize → Propose → Stage → Qualify → Publish or Reject → Observe Outcome`.

Failed episodes are retained with their failure status; they must not be silently converted into successful demonstrations. A method trajectory may include a search tree, alternative branches, or a deferred decision, represented by references to associated structures rather than an artificially linear history.

## 6. From method trajectories to method channels

A method channel organizes related episodes under an explicit perspective and qualification scope. It may capture shared stages, alternative subpaths, optional operations, guards, and known invalid combinations. For example, several successful repairs of false acceptance may share residual localization and independent replay, but differ in whether they contract a radius, replace a construction plugin, or branch by context.

A common stage coordinate can be defined by a semantic event or a typed state transition. Alignment must not simply equate the third step of one episode with the third step of another. The common coordinate is itself a candidate method subject to validation.

Method-channel membership indicates compatibility with an organized family under a specified perspective. It does not prove that an episode is correct, that a proposed next action is executable, or that a recombined path is valid. Recombined paths require independent replay with full state and guards.

The organization can be recursive: a qualified path through a method-channel graph may become a higher-level method trajectory. Recursion must preserve references to native evidence and respect a finite computational budget.

## 7. Two-Ways CCC for method selection

Forward computation starts with the current problem, available evidence, and resource budget. It localizes candidate methods, checks hard preconditions, predicts or estimates outcomes, and evaluates qualified candidates.

Reverse computation starts with a desired result and constraints. It identifies required capabilities, missing evidence, admissible parameter ranges, and possible prerequisite methods. It may return alternative requirement sets rather than a unique inverse.

For example, a query policy requiring both low false acceptance and bounded memory can exclude a global envelope on accuracy grounds and a dense direct directory on resource grounds. Reverse CCC may propose an adaptive index with exact boundary fallback, but its actual performance must be measured before qualification.

Forward and reverse results meet at independent qualification. Missing conditions may trigger active observation or preparation; they cannot be marked satisfied merely because they were inferred.

## 8. Residual localization before method evolution

| Residual | Candidate localization | Candidate response |
|---|---|---|
| Incorrect correspondence | Alignment | Repair coordinate mapping |
| Missing observations | Evidence acquisition | Request additional evidence |
| False acceptance in a gap | Construction | Compare union, contraction, or branching |
| Incorrect block answer | Index/numerical implementation | Repair certificate or fallback |
| Excessive latency | Index or orchestration | Refine, coarsen, or switch addressing |
| Context-dependent contradiction | Perspective/domain representation | Add a qualified contextual branch |
| Repeated failed transfer | Method applicability | Narrow capability boundary or adapt |
| Poor method proposals | Meta-method | Compare alternative discovery procedures |

A residual is evidence of a discrepancy, not a diagnosis. Competing explanations should be retained until discriminating evidence is available. Changing the construction method to hide an alignment defect is an example of harmful mislocalization.

## 9. Active imitation and transfer

Active imitation, as explored in IBMT, can supply candidate methods from professional software, human demonstrations, other SI units, or LLM-generated proposals. A teacher's success is evidence for proposing a method, not a transferable certificate.

A controlled transfer protocol is:

1. Identify the source method and its evidence scope.
2. Extract a typed calling path and explicit assumptions.
3. Map source CCC roles to target roles while preserving differences.
4. Identify unsupported target conditions using reverse CCC.
5. Stage the adapted method in isolation.
6. Compare with target baselines and independent held-out evidence.
7. Publish only within the qualified target scope; retain negative transfer evidence.

LLM proposals can be useful for candidate generation, explanation, and interface adaptation. They are not independent validators of their own claims. Where possible, use deterministic replay, professional constraints, or independently obtained labels.

## 10. CDE and reversible method evolution

Method evolution may tune configuration, replace a plugin, compose methods, split applicability by context, merge redundant methods, or retire a method. No change and defer are legitimate decisions.

Each candidate delta references a base snapshot, affected method and channel versions, evidence, preconditions, dependencies, and qualification policy. Candidate evaluation occurs in isolation. Publication requires independent qualification and a current base version. A stale candidate must be rebased and requalified.

A rollback creates a new manifest referencing a previously qualified structure where appropriate. Current context and dependencies must be checked again. Rollback does not erase evidence or undo external actions. See [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md).

## 11. Analytical fixture: choosing a construction method

Consider observed centers `(-2,0)` and `(2,0)` with extension or local radius `0.5`. Compare three methods: centroid-radius (11), passage union (12), and extended convex hull (13A). The centroid is `(0,0)` and its radius is `2.5`. The hull is the segment between the centers, extended by a disk of radius `0.5`.

| Query | Method 11 | Method 12 | Method 13A | Separated-regime label | Continuous-corridor label |
|---|---|---|---|---|---|
| (-2,0) | Yes | Yes | Yes | Yes | Yes |
| (2,0) | Yes | Yes | Yes | Yes | Yes |
| (0,0) | Yes | No | Yes | No | Yes |
| (0,1) | Yes | No | No | No | No |
| (3,0) | No | No | No | No | No |

Analytical error counts (false acceptances / false rejections):

| Method | Separated regime | Continuous corridor |
|---|---|---|
| 11 | 2 / 0 | 1 / 0 |
| 12 | 0 / 0 | 0 / 1 |
| 13A | 1 / 0 | 0 / 0 |

The labels are stipulated synthetic domain requirements, not inferred from the two observations. The fixture demonstrates why method applicability cannot be determined from the centers alone. The zero-error methods differ by context. The results are analytical, not new executed benchmarks. See [EX-009](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md) for the companion laboratory.

A further method-learning question is whether previous qualified episodes can predict which construction method should be tried first on a new task, while retaining independent qualification. This requires a larger, independently partitioned task distribution.

## 12. Multi-granularity and discrete–continuous method learning

A method may transform discrete passages into continuous regions, then into discrete certified blocks, and return to exact continuous computation at unresolved boundaries. The choice of representation, resolution, and transformation is itself a method object.

Differential trees can localize where additional resolution or evidence is needed. However, geometric refinement does not necessarily improve semantic resolution. A finer block index cannot correct an incorrect region model.

The proposed learning objective is to select the least costly qualified representation and computation for a given task, not to maximize granularity indiscriminately. See [TCI-011](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 13. Method selection policy and evidence contract

Hard constraints precede ranking. Among qualified candidates, compare an explicit objective vector including false acceptance, false rejection, domain outcome loss, construction cost, query cost, memory, update cost, and structural complexity. The policy may use lexicographic priorities, Pareto selection, or domain-specific utility, but must disclose the choice. Undefined metrics are not zero.

An illustrative record (not a normative schema):

```yaml
method_episode_id: demo-separated-regime-001
base_snapshot: demo-v0
problem_family: cross_section_construction
context: separated_regime
residual:
  kind: false_acceptance
  query: [0, 0]
  reference_label: 'no'
candidate_methods: [algorithm_11, algorithm_12, algorithm_13A]
selected_method: algorithm_12
selection_policy: minimize_fixture_errors_then_complexity
qualification:
  status: qualified
  scope: stipulated_analytical_fixture_only
  evidence_kind: analytical
  false_acceptances: 0
  false_rejections: 0
execution_authorization: not_evaluated
lineage: [demo-v0]
```

The record deliberately does not claim production qualification. In a real system, evidence references, implementation versions, policy versions, and snapshot digests must be resolvable.

## 14. Cross-domain engineering relay

Market Informetrics (MI-SESI) and AI Geometrics provide candidate testbeds for a shared TCI core. Market event trajectories may require regime and subject-intervention constraints; geological observation trajectories may require spatial support, measurement uncertainty, and geological continuity constraints. Neither domain should inherit the other's labels or transition permissions.

The transferable assets are typed method interfaces, qualified computation primitives, method-discovery procedures, evidence contracts, and evolution mechanisms. Domain adapters retain specialized metrics, constraints, and professional validation.

Existing professional software may serve as a source of reusable methods through authorized interfaces. Encapsulation and structural alignment should precede replacement. The engineering benefit of this migration remains a hypothesis to be measured against conventional integration.

## 15. MVP and experimental roadmap

**Phase I — Explicit registry and manual selection.** Register algorithms 11–13, alignment and indexing methods; record capability boundaries and compare against independent reference queries. No LLM is required.

**Phase II — Residual-driven candidate selection.** Record method episodes, localize residuals, compare candidate deltas, and support versioned publication and rollback. Begin with deterministic rules and a bounded search.

**Phase III — Method-channel organization.** Align episodes by typed stages, retain alternatives and counterexamples, and compare retrieval from method channels with flat episode retrieval. Test held-out task families and path replay.

**Phase IV — Active imitation and meta-method learning.** Introduce teacher proposals, target adaptation, and competing method-discovery policies. Evaluate transfer and cost under matched budgets. Keep deployment authorization separate from experimental qualification.

Partition data by task family, source, and time where appropriate. Prevent leakage of held-out labels through method records, teacher prompts, or repeated tuning. Compare manual selection, fixed heuristics, flat retrieval, and channel-organized retrieval with matched candidate pools and compute. Report uncertainty across tasks and seeds, negative results, and resource costs.

## 16. Testable hypotheses

| ID | Hypothesis | Comparator and failure condition |
|---|---|---|
| H-EXT3-A | Explicit capability boundaries improve method selection | Fixed method or ungated selection; fails if held-out errors do not improve at comparable cost |
| H-EXT3-B | Residual localization improves evolution decisions | Unlocalized candidate search; fails if qualification success or total cost does not improve |
| H-EXT3-C | Method-channel organization improves reuse beyond flat retrieval | Same episodes and budget, flat retrieval; fails if no independent gain in valid path generation or selection |
| H-EXT3-D | Active imitation with target qualification reduces negative transfer | Direct transfer and target-only search; fails if error or adaptation cost is not improved |
| H-EXT3-E | Learning discovery policies improves method-learning efficiency | Fixed discovery policy; fails if held-out task performance or total cost deteriorates |

Pre-register primary metrics, practical effect thresholds, and evaluation budgets before running comparative experiments. These hypotheses are not established results.

## 17. Open residuals and relay invitation

- How should logical stage alignment handle loops, optional stages, and nested calls?
- Which metric or structural perspectives preserve meaningful method similarity without collapsing incompatible states?
- How can a system distinguish missing evidence from a genuine capability boundary?
- When does channel organization justify its construction and maintenance cost over flat retrieval?
- How should negative transfer and failed methods be retained without unbounded registry growth?
- Can bounded meta-method learning discover useful new operators without bypassing qualification?
- How can implicit LLM method intelligence be elicited and independently evaluated? See [EXT-005](EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) and [EXT-006](EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

Related research areas include algorithm selection, automated configuration, case-based reasoning, program synthesis, meta-learning, hierarchical planning, and experience replay. Their relationship to the proposed TCI organization requires a systematic literature comparison; this extension does not claim priority over these established areas.

## 18. Conclusion

TCI proposes a reciprocal architecture in which methods govern channels and channels organize method experience. The research opportunity is not merely to learn better parameters, but to learn when a method applies, how it should be composed, how failures should be localized, and how qualified alternatives should evolve. Method trajectories and method channels provide candidate structural carriers for this experience. Two-Ways CCC, independent qualification, and CDE provide the proposed governance mechanisms.

The immediate engineering goal is a small, auditable registry and reproducible selection experiments. Autonomous growing method intelligence remains an open research objective.

### Internal reading path

- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [SPEC-008 — Method Selection and Learning Interface](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EXT-001 — Selection and Channel Switching Intelligence](EXT-001-Selection-and-Channel-Switching-Intelligence.md)
- [EXT-002 — Residual-Driven Channel Branching Intelligence](EXT-002-Residual-Driven-Channel-Branching-Intelligence.md)
- [EXT-004 — From Domain Software to AI-Native Structural Process Intelligence](EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md)
- [EX-008 — Residual-Driven Channel Branching Lab](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md)
- [EX-009 — Cross-Domain Method Selection Lab](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md)
