# TCI-010 — Channel-Based Growing Method Intelligence

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Version:** v0.1.0 · Specification-first research paper  
**Status:** Proposed architecture and testable hypotheses; implementation and empirical qualification pending.

## Abstract

Trajectory Channel Intelligence organizes historical process experience into computable, selectable and evolving structural objects. This paper applies that organization recursively to the processes by which problems are solved. Method executions become CCC-based trajectories; families of related executions become Method Channels; qualified relations between these families become Method Channel Graphs. The resulting architecture separates learning domain experience from learning how to construct, select, execute, repair and evolve methods. It integrates Two-Ways CCC, differential localization, constrained delta evolution (CDE), active imitation and independent qualification. An open plugin ecology provides a practical starting point: manually registered methods, explicit capability boundaries, reproducible execution traces and controlled comparison. Autonomous method discovery and meta-method learning remain research extensions rather than prerequisites. The central hypothesis is that explicit organization of method-path variation, including counterexamples and transition conditions, can improve transfer and repair beyond storage of isolated successful paths. This hypothesis requires controlled evaluation against conventional retrieval, planning and algorithm-selection baselines.

**Keywords:** Structural Intelligence; CCC; Method Learning; Trajectory Channel; Calling Path; CDE; Two-Ways CCC; active imitation; method transfer; residual-driven evolution.

## 1. Research question

TCI-004 through TCI-009 establish cross-section computation, indexing, perspective organization, channel selection, evolution and graph intelligence. A recurring question remains: which method should perform each operation, under which conditions, and how should that choice improve with experience?

A system can accumulate a million domain observations while continuing to use the same inadequate construction algorithm. Conversely, it can improve its construction algorithm without adding new domain observations. These are distinct learning processes.

TCI proposes to treat the method execution itself as a process subject to structural observation. The aim is not merely to collect successful algorithms but to organize their applicability, variations, failures, composition and evolution into reusable intelligence objects.

![Fig-010 — Channel-based growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

*Figure 10. Proposed recursive organization of domain and method experience, coupled through execution, residual diagnosis and independent qualification. Conceptual architecture, not a measured result.*

## 2. Three learning levels

| Level | Learning object | Typical update | Qualification target |
|---|---|---|---|
| Experience learning | Domain channel | Add qualified passage; revise region | Domain membership and outcome |
| Method learning | Method or Method Channel | Revise applicability; add alternative path | Method correctness, cost and transfer |
| Meta-method learning | Method-selection or evolution procedure | Revise search, probing or qualification strategy | Improvement under controlled evaluation |

The levels are roles, not necessarily separate physical modules. A method at one level may be the domain object of the next. Recursion must nevertheless terminate in an executable primitive, an externally supplied decision, or an explicit resource limit. There is no assumption of unlimited self-improvement.

A parameter update can implement any of these levels. The distinction concerns what is learned and how it is qualified, not a categorical opposition between parameter learning and method learning.

## 3. Method as a structural object

A method is a versioned object with an intended operation, input and output contracts, capability boundary, executable implementation or procedure, resource requirements, and qualification evidence. Its identity must not be reduced to its name or embedding.

For a problem instance $q$, context $c$, and method version $m$, an execution trace is represented as

$$\tau_m(q,c)=(z_0,a_0,z_1,a_1,\ldots,a_{n-1},z_n).$$

Each $z_i$ references a CCC-based state; each $a_i$ references a called operation, its arguments or argument references, and execution evidence. The trace also records outcome, termination status and resource use. A trace can include failed attempts, deferred decisions and rollback events. It need not be a natural-language chain of thought.

The native record is retained even when a perspective maps states to numerical features. The proposed fields supplement rather than redefine CCC or UTN. A method trace is a record of observed or explicitly generated operations, not an assertion about unobservable internal reasoning.

## 4. From Method Trajectories to Method Channels

Let $D_m$ be a set of traces organized under a specified method family and context policy. Let $A_P$ align traces under perspective $P$, for example by operation role, milestone or state transition. Let $B_P$ construct a channel from aligned passages. Then

$$M_P=B_P(A_P(D_m)).$$

The Method Channel $M_P$ is a qualified, versioned representation of execution variation. It may contain a continuous region, a discrete grammar, a graph, or a hybrid representation. A cross-section at stage $u$ can represent alternative valid intermediate states or operations rather than physical positions.

Three distinctions are essential:

- A single successful execution is evidence for a path, not a general method capability.
- A bundle of executions is not automatically a qualified Method Channel.
- Membership in a Method Channel does not establish correctness of a new execution.

Generated intermediate states, interpolated representations and proposed paths retain their provenance. A discrete operation cannot be made executable by interpolating its embedding. Every proposed operation must satisfy its native type and execution contracts.

## 5. Method Channel Graphs

A Method Channel Graph is a typed directed multigraph $G_M=(V_M,E_M)$ whose vertices reference Method Channels. Edges may represent similarity, refinement, correspondence, dependency, lineage or qualified transition. Only qualified transition edges participate in executable switching.

An executable transition records source and destination versions, state mapping, guards, required resources, connector method, evidence and invalidation conditions. Graph search returns candidate plans; native execution checks determine whether those plans are feasible.

A graph path may be promoted to a higher-level Method Trajectory when its operation identities, state transitions and evidence remain recoverable. This enables recursive composition without assuming that a graph path is already a reusable method.

Domain graphs and method graphs are coupled but distinct. A domain transition may require a method selected from a method graph; the outcome of that method may change the domain graph. Method graph revisions must not silently rewrite historical domain evidence.

## 6. Two-Ways CCC for method localization

Forward organization starts with the current problem, context and available resources. It retrieves methods with matching input contracts and proposes their possible outcomes. Reverse organization starts with desired outcomes and constraints and retrieves methods or compositions that could satisfy them, together with required prerequisites.

For a finite registry, define candidate sets $F(q,c)$ and $R(g,c)$ for forward and reverse retrieval. Their intersection is a useful initial candidate set when both retrieval procedures are conservative. If either retrieval is incomplete, an empty intersection is not proof of infeasibility. The system should retain uncertainty and allow alternative search.

Reverse reasoning is not necessarily inversion of an executable function. It may use symbolic preconditions, constraint solving, historical retrieval or a qualified proposal generator. Both directions preserve native CCC references and expose missing evidence.

A practical two-phase implementation uses low-cost UTN, metadata and metric retrieval followed by contract checks, local execution or replay. Embedding proximity alone never establishes applicability.

## 7. Method selection and switching

Selection is constrained decision-making. For candidate method $m$, define an applicability predicate $A(m,q,c)$ with outcomes pass, fail or unresolved. Among passing candidates, a policy may minimize an estimated loss

$$J(m)=w_e\widehat{L}(m)+w_t\widehat{T}(m)+w_r\widehat{R}(m),$$

where the terms represent normalized expected task loss, execution cost and resource consumption. Weights, normalization and uncertainty are explicit configuration. Hard constraints are not traded away through a favorable score. If estimates are unavailable, the policy can use a fixed baseline or defer.

Switching requires more than a better score. The current execution state must be transferable, the new method's preconditions must hold, and the cost of transition and potential loss of intermediate work must be included. Some methods require restarting from a checkpoint. Others permit a qualified state adapter.

Selection among known methods is the MVP. Learning a selection policy is a subsequent experiment. Discovery of new executable methods is a further extension.

## 8. Residuals as sources of method intelligence

| Residual | Diagnostic question | Candidate response |
|---|---|---|
| Applicability | Was the method selected outside its capability boundary? | Revise guard or selection policy |
| Alignment | Were method stages incorrectly matched? | Change alignment perspective |
| Representation | Did an encoding omit a decisive relation? | Recover native evidence or add perspective |
| Execution | Did an operation fail its contract? | Repair implementation or switch |
| Outcome | Did the qualified prediction differ from observation? | Diagnose domain model or method |
| Efficiency | Was the result correct but unnecessarily costly? | Probe alternative granularity or algorithm |
| Transfer | Did a method fail in a new context? | Localize context difference; adapt or reject |
| Qualification | Did a validator accept an invalid result? | Revise validator and requalify dependents |

A residual is not an instruction to modify a method. It is a structured difference with provenance, uncertainty, scope and competing explanations. Diagnosis must distinguish a domain-model failure from a method failure, and a method failure from a measurement or validator failure.

## 9. CDE and reversible method growth

The proposed lifecycle is base version → residual → candidate delta → independent qualification → publication or rejection. Candidate deltas may alter guards, parameters, alignment, operation order, adapters, composition, selection policy or implementation. A new method family may be forked when contexts cannot be reconciled without loss of useful capability.

The base remains available while candidates are evaluated in isolation. Qualification includes regression tests, counterexamples, resource limits and held-out contexts. Publication records dependencies, evidence, version and rollback target. A rollback restores a previously qualified configuration; it does not erase observations or undo external effects. Irreversible operations require separate authorization and recovery planning.

CDE is used here as an architectural discipline for controlled change, not as a guarantee that a generated delta is correct. Concurrent updates require conflict detection and dependency requalification.

## 10. Active imitation and method transfer

IBMT motivates a controlled alternative to passive accumulation: deliberately reproduce a candidate method in a bounded environment, vary the input and observe the capability boundary. The teacher may be a professional algorithm, human demonstration, simulator or LLM proposal. Its outputs are evidence or candidates, not automatic ground truth.

A transfer experiment should record source context, target context, shared invariants, differences, adaptation delta, and independent outcome checks. GRMI-style rule growth can organize recurring guards and counterexamples. Boolean combinations of multiple CCC conditions may express applicability more faithfully than a single similarity score.

Active probing can prioritize cases where candidate methods disagree, where confidence is poorly calibrated, or where a proposed boundary has little evidence. Probing must respect a fixed budget and domain restrictions. Failure to transfer is informative and should remain in the method record.

## 11. Calling Paths, CoT and logical channels

A Calling Path records a particular sequence of invoked operations. A Method Channel represents a family of variations with shared structure and qualified boundaries. Learning one path does not establish the ability to generate, repair or select other valid paths.

LLMs may provide candidate methods, stage alignments, alternative paths and explanations. Their language-generated reasoning traces are not necessarily faithful descriptions of internal computation. The hypothesis that LLMs acquire implicit logical trajectory channels is investigated separately in EXT-005 and EXT-006. CoT distillation may motivate this hypothesis but does not prove it.

A controlled comparison should distinguish answer supervision, single-path supervision, diverse-path supervision, explicit channel organization and channel organization with counterexamples. Equalize training and information budgets as far as practical. Evaluate unseen valid paths, invalid path rejection, repair and transfer rather than answer accuracy alone.

## 12. Worked synthetic example: selecting a cross-section method

Consider a two-dimensional cross-section with observed passages at $(0,0)$ and $(4,0)$. The specified local influence radius is 0.5. A synthetic oracle defines the valid region as the union of the two closed radius-0.5 disks. This oracle is a test fixture, not a claim about real-world validity.

Method A uses centroid-radius construction with extension 0.5. Its center is $(2,0)$ and radius is 2.5. Method B uses the observed passage union. Method C uses the convex hull with extension 0.5.

| Probe | Oracle | A | B | C |
|---|---|---|---|---|
| (0,0) | Yes | Yes | Yes | Yes |
| (4,0) | Yes | Yes | Yes | Yes |
| (2,0) | No | Yes | No | Yes |
| (0,0.4) | Yes | Yes | Yes | Yes |
| (2,1) | No | Yes | No | No |
| (5,0) | No | No | No | No |

On these six probes, A has two false acceptances, B has none, and C has one. This follows directly from the stipulated geometry; it is not a benchmark or evidence of general superiority. In a second fixture whose oracle is the extended convex hull, C would match the oracle by construction while B would reject the midpoint.

The useful method-learning object is therefore not the rule “always use B.” It is a candidate applicability distinction between disconnected local support and justified convex interpolation. Such a distinction must be independently tested on new contexts. A can still be useful as a conservative outer filter when it encloses the intended region; its Yes result then means candidate, not final acceptance.

A Method Trajectory for the first fixture might be: retrieve passages → test candidate construction → observe disagreement → retrieve counterexample → propose B → validate → publish a context-specific selection rule. Repeated qualified variants of this trajectory can motivate a Method Channel. One trace alone cannot establish that channel.

## 13. Proposed method record and interfaces

The following illustrative record is a TCI-level proposal; SPEC-008 will define the normative interface.

```yaml
method_id: tci.cross_section.passage_union
version: 0.1.0
operation: cross_section.build_and_evaluate
input_contract: aligned_passages_and_configuration
output_contract: versioned_section_and_membership_result
capability:
  geometry: euclidean_ball_union
  boundary: closed
  applicability: candidate
  constraints: [nonnegative_radii, compatible_coordinate_frame]
qualification:
  status: untested
  evidence_refs: []
trace_policy:
  preserve_native_ccc_refs: true
  record_failures: true
lineage:
  parent_version: null
```

```text
propose(problem, context, goal, registry_snapshot) -> CandidateSet
qualify(candidate, evidence, constraints, budget) -> QualificationResult
select(qualified_candidates, policy) -> Decision
execute(decision, state, budget) -> OutcomeAndTrace
observe(trace, expected_outcome, actual_outcome) -> ResidualSet
generate_delta(base_version, residuals, budget) -> CandidateDeltaSet
validate_delta(delta, independent_suite) -> ValidationReport
publish(delta, report, expected_base_version) -> VersionOrConflict
```

Results distinguish pass, fail and unresolved. Every decision references the registry and domain versions used. A method may be qualified for one operation and unqualified for another. A validator cannot certify its own proposed revision solely by its own output.

## 14. Bounded learning loop

```text
freeze registry and domain snapshot
retrieve forward and reverse candidates
check native contracts and constraints
if no qualified candidate: defer or request evidence
else select under declared policy and budget
execute in authorized environment
record trace, outcome and residuals
localize residuals and propose bounded deltas
validate deltas on independent and regression cases
publish only qualified changes; otherwise retain base
```

The loop can run with manual method proposals and fixed policies. Automatic proposal generation is optional. Termination conditions include exhausted budget, no qualified candidate, unresolved evidence, repeated failure or explicit human stop. This avoids assuming that a recursive method learner must always find an improvement.

## 15. MVP and evaluation roadmap

**Phase I — instrumented method registry.** Register Algorithms 11–13, implement common contracts, log construction and evaluation traces, and compare against direct geometric baselines. Use EX-001 through EX-006.

**Phase II — context-dependent selection and evolution.** Add explicit guards, competing methods, synthetic counterexamples, isolated CDE deltas and rollback. Use EX-007 through EX-009. Keep method selection interpretable and deterministic initially.

**Phase III — method channels and transfer.** Align traces by role, organize valid variations, test held-out contexts and compare path retrieval with channel-based retrieval. Introduce active imitation and LLM proposals only under controlled qualification. EX-010 explores the separate distillation hypothesis.

Baseline families include fixed algorithm selection, hand-written rules, nearest-neighbor trace retrieval, conventional algorithm selection, case-based reasoning and graph planning. Where applicable, compare against portfolio methods with equivalent access to evidence and compute.

Metrics include false acceptance/rejection, task success, unresolved rate, selection regret against a declared oracle or best tested candidate, query and update cost, transfer success, regression rate, rollback success and evidence retrieval completeness. Report denominators, uncertainty, hardware and dataset versions. Split by problem family or context, not merely random traces, to reduce leakage. Freeze test sets before tuning; use separate development data for residual-driven updates.

## 16. Testable hypotheses

| ID | Hypothesis | Potential falsifier |
|---|---|---|
| H-010-1 | Context-aware selection improves the accuracy–cost trade-off over a fixed method. | No improvement under matched budgets on held-out contexts. |
| H-010-2 | Method Channels improve repair or transfer over isolated trace retrieval. | Equivalent or worse performance with matched evidence and compute. |
| H-010-3 | Counterexample-driven guard revision reduces false applicability without excessive loss of coverage. | Regression or coverage loss exceeds predefined limits. |
| H-010-4 | Active imitation identifies capability boundaries more efficiently than passive sampling. | No gain per probe or unit cost. |
| H-010-5 | Versioned CDE improves recoverability and limits regression during method evolution. | Comparable or worse recovery and regression under matched update workloads. |

These local hypotheses refine the repository-level research program. None is established by the synthetic example. Thresholds, sample sizes and acceptance criteria must be preregistered for each experiment.

## 17. Contribution boundaries and open research

Algorithm selection, automated planning, program synthesis, case-based reasoning, meta-learning, hierarchical reinforcement learning and software versioning already address substantial parts of this problem. TCI does not claim to originate these fields. Its proposed contribution is a common structural organization linking native CCC evidence, trajectory families, typed transitions, two-way localization, residual diagnosis and qualified reversible growth. A systematic related-work review is still required.

Open questions include how to align variable-length method executions without erasing decisive differences; how to define a useful metric for logical stages; how to separate method capability from dataset bias; how to learn a selector without feedback loops that suppress alternatives; how to validate generated code and prevent correlated validator errors; and how to bound recursive meta-method learning. The discrete–continuous transformation problem is developed in TCI-011. Cross-domain reuse is developed in TCI-012.

## 18. Research navigation

- [TCI-001 — Overview and Research Framework](TCI-001-Overview-and-Research-Framework.md)
- [TCI-007 — Channel Localization, Selection and Switching](TCI-007-Channel-Localization-Selection-and-Switching.md)
- [TCI-008 — Residual-Driven Channel Evolution](TCI-008-Residual-Driven-Channel-Evolution.md)
- [TCI-009 — Trajectory Channel Graph Intelligence](TCI-009-Trajectory-Channel-Graph-Intelligence.md)
- [TCI-011 — Discrete–Continuous Hybrid Structural Computation](TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md)
- [SPEC-008 — Method Selection and Learning Interface](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EXT-003 — Cross-section and Channel Method Learning](../extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md)
- [EXT-005 — Implicit Logical Trajectory Channel Intelligence in LLMs](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md)
- [EXT-006 — Active Trajectory Channel Distillation and Validation](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md)
- [EX-009 — Cross-Domain Method Selection Lab](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Related SI research directions include [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer) and [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence). These links identify conceptual dependencies; release versions and bibliographic metadata should be verified before publication.

## 19. Conclusion

The proposed recursive step of TCI is to organize not only the trajectories of the world but also the trajectories of solving problems about the world. A qualified Method Channel is more than a collection of successful paths: it represents structured variation, applicability boundaries and evidence that can support selection, repair and transfer. A Method Channel Graph adds explicit relations and qualified transitions. CDE provides a discipline for controlled evolution, while active imitation and counterexamples provide opportunities to discover limitations.

The practical starting point remains modest: three cross-section algorithms, a common interface, trace recording, independent qualification and reproducible comparisons. The larger research question is whether this foundation can grow into intelligence that learns how to improve its own methods without losing evidence, correctness or control. That question remains open to implementation, falsification and collective research relay.
