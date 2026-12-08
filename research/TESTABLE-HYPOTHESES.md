# TCI — Testable Hypotheses

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

- Version: v0.1.0
- Status: Specification-first research protocol; prospective, not a report of completed experiments
- Companion: [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- Implementation roadmap: [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md)

## 1. Purpose and research boundary

TCI investigates whether historical CCC trajectories can be organized into computable, selectable, and incrementally evolving channels, and whether the methods that construct and use those channels can themselves become learning objects. This document translates the eight program-level research claims into ten falsifiable hypotheses. Mathematical correctness, engineering advantage, transfer, and intelligence development are distinct questions. A successful geometric fixture does not establish autonomous method learning or an internal mechanism in an LLM.

![TCI research architecture](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

The hypotheses are prospective. Numerical acceptance margins below are proposed pilot design choices, not observed effects or universal requirements. Freeze or revise them using pilot data before opening a held-out evaluation set; record every revision. A failed or inconclusive hypothesis is a legitimate research result and a source of residuals.

## 2. Traceability and evidence vocabulary

| Hypothesis | Primary claims | Research object | Initial validation phase |
|---|---|---|---|
| H-01 | RC-01 | CCC trajectory representation | I |
| H-02 | RC-02, RC-06 | Open computation plugins and capability boundaries | I |
| H-03 | RC-03 | Variable-size block indexing | I |
| H-04 | RC-01, RC-04 | Multi-perspective localization | II |
| H-05 | RC-05 | Residual-driven evolution | II |
| H-06 | RC-04 | Channel graph selection and switching | II |
| H-07 | RC-07 | Cross-domain architectural migration | III |
| H-08 | RC-08 | Implicit logical trajectory channels | IV |
| H-09 | RC-08 | Active structured channel distillation | IV |
| H-10 | RC-03, RC-06 | Learnable discrete–continuous transformations | III–IV |

Evidence classes follow [Claims and Evidence](CLAIMS-AND-EVIDENCE.md): F (established foundation), S (specification), A (analytical), C (executed computation), E (empirical), R (replication), M (mechanistic). These are categories, not a universal ordinal scale. Evidence must identify its exact claim, scope, assumptions, source and version. An experiment design is not empirical evidence.

## 3. Common experimental protocol

1. Freeze the task, data provenance, domain constraints, permitted observations, and evaluation unit.
2. Register the candidate and baseline versions, resource budgets, random seeds, primary endpoint, minimum meaningful effect, and stopping rule.
3. Separate development, calibration and held-out evaluation by trajectory, source, subject, time, or task family as appropriate. Do not split correlated points from one trajectory across partitions merely to increase sample count.
4. Use an independent oracle where possible. Where expert judgment is necessary, record disagreement and adjudication; do not treat a model's own explanation as ground truth.
5. Evaluate hard correctness and authorization constraints before performance objectives. Report abstention, unresolved cases and resource exhaustion separately from rejection.
6. Report effect sizes, uncertainty, all planned endpoints, negative results, and deviations. For stochastic experiments use multiple independent seeds; for clustered observations use cluster-aware intervals. Predeclare multiplicity handling for confirmatory comparisons.
7. Preserve immutable artifacts and the candidate/base lineage. A changed method is a new version requiring qualification.

For deterministic fixtures, exact expected results and reproducible execution may suffice. For comparative empirical claims, a suggested decision rule is a confidence interval for the paired improvement whose lower bound exceeds a predeclared practical margin, with hard constraints satisfied. A confidence interval crossing that margin is inconclusive, not evidence of equivalence. Equivalence requires its own margins and design. Pilot margins in this document are illustrative and must be calibrated to domain consequences and statistical power.

## 4. H-01 — Generalized CCC-based trajectory representation

**Proposition.** A shared CCC-based trajectory contract can represent and support equivalent core operations over multiple process domains while retaining native evidence, occurrence identity, context, and domain-specific constraints.

**Null / competing explanation.** Shared fields provide only superficial syntactic interoperability; essential semantics are lost or domain-specific logic must be duplicated in the core.

**Independent variables.** Representation (native-only, generic event sequence, CCC-based contract); domain; alignment perspective; granularity.

**Design.** Construct two adapters: a market-event sequence and a historical spatial-observation sequence. Use the same occurrence, trajectory, alignment, passage and qualification interfaces. Preserve native records and explicit references. Include repeated events, missing observations, conflicting contexts, nonuniform sampling and corrections. Test round-trip preservation of declared invariants rather than demanding lossless reconstruction from an embedding alone.

**Baselines.** Native domain pipeline; conventional typed event schema with adapters; generic sequence representation with equivalent metadata.

**Primary endpoint.** Fraction of predeclared semantic invariants preserved and independently checked. Secondary: shared operation coverage, adapter-specific code and integration effort, unresolved alignment rate.

**Qualification.** All mandatory identity, provenance and constraint invariants must pass. Demonstrate the same core operation on both domains without silently changing its semantics. Compare integration effort only after equivalent functionality is achieved.

**Failure / limitation.** A necessary native constraint is discarded, two distinct occurrences are conflated, or the shared core requires hidden domain-specific exceptions. Such a result narrows the contract or motivates a new perspective, rather than proving all structural representation impossible.

**Evidence status.** S/A; cross-domain implementation and empirical reuse remain pending.

**Trace:** [TCI-002](../papers/TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md), [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md), [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md).

## 5. H-02 — Open cross-section computation and method capability boundaries

**Proposition.** Explicit plugin interfaces and capability boundaries permit interchangeable construction/evaluation methods and improve selection over a fixed method across heterogeneous cross-section families.

**Null.** A fixed method or ordinary modular interface achieves equivalent accuracy and integration cost; the proposed capability metadata adds no useful selection information.

**Variables.** Algorithm 11 (centroid-radius), 12 (passage union), 13A (direct convex region with extension), 13B (qualified approximation); sample density; outliers; shape topology; selection policy; resource limits.

**Design.** Use known synthetic target regions: disk, elongated convex corridor, separated disks, nonconvex L and ring with hole. Generate training passages and independent positive/negative query sets. Include boundary points and unsupported dimensions. Compare fixed methods, a conventional plugin registry, manual capability-based selection and a learned selector only after the manual version is qualified. Hold out shape families or parameter ranges for transfer tests. Separate geometric membership from domain qualification.

**Endpoints.** False acceptance rate (FAR), false rejection rate (FRR), unresolved coverage, build/query cost, integration changes, and selection regret relative to the best feasible registered method on the test task. Oracle selection is an upper-bound comparator, not a deployable baseline.

**Qualification.** All supported deterministic interface cases pass; unsupported cases are explicit. At matched constraints and coverage, capability-based selection should improve a predeclared error/cost objective relative to the strongest fixed baseline. Pilot target: at least 10% relative reduction in selection regret where the baseline regret is nonzero; otherwise use an absolute margin.

**Failure.** Plugin substitution changes membership semantics without disclosure, capability boundaries fail on held-out cases, or metadata overhead outweighs benefit. Convex interpolation must not be relabeled as observed evidence.

**Evidence status.** F/S/A; comparative selection benefit not established.

**Trace:** [TCI-004](../papers/TCI-004-Open-Cross-section-Computation-Algorithms.md), [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md), [EX-001](../examples/EX-001-Centroid-Radius-Channel-Lab.md), [EX-004](../examples/EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md), [EXT-003](../extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md).

## 6. H-03 — Variable-size block indexing and hybrid qualification

![Hybrid qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

**Proposition.** Conservative block certification with native fallback can preserve membership semantics and reduce total query cost for suitable workloads relative to native evaluation alone.

**Null.** Certification and addressing overhead eliminate the advantage, or the index introduces membership errors.

**Variables.** Depth, block geometry, addressing scheme, number of passages, dimension, boundary concentration, query distribution, update frequency and memory budget.

**Design.** Reproduce EX-005 using two radius-0.5 disks centered at (-2,0) and (2,0), then extend to overlapping disks, thin regions and boundary-heavy queries. Compare native scan, uniform grid, adaptive tree traversal, level-key hash lookup and direct finest-cell directory. Include an appropriate spatial index baseline. Certify INSIDE only when the whole block is covered, OUTSIDE only when disjointness is established, otherwise use UNRESOLVED and native fallback. Missing keys and stale versions are not negative membership evidence.

**Existing limited evidence.** EX-005 previously recorded 65,536 queries at each of depths 2, 4, 6 and 8, totaling 262,144 query-depth combinations and 524,288 indexed membership evaluations across two addressing implementations. Recorded mismatches were zero. Fallback counts were 32,768; 6,144; 1,152; and 264 respectively. This document does not rerun those results. The fixture is exterior-heavy; directory entries are not measured memory bytes and fallback counts are not latency measurements.

**Endpoints.** Membership mismatches against native oracle; p50/p95 latency; build/update time; peak and resident memory; fallback rate; amortized cost per query over declared workload lifetime.

**Qualification.** Zero mismatches on exact deterministic fixtures and conservative handling of numerical uncertainty. For the performance claim, compare actual measured end-to-end cost at matched correctness and memory budget; a proposed pilot target is 20% lower amortized query cost. Report break-even query volume. No universal constant-time claim is made for variable-size addressing.

**Failure.** Any unsound certificate defeats the correctness claim in that scope. No speed advantage under a workload defeats the performance claim for that workload, even if correctness holds.

**Evidence status.** F/S/A/C (limited synthetic correctness); performance and independent replication pending.

**Trace:** [TCI-005](../papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md), [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md), [EX-005](../examples/EX-005-Variable-size-Block-Index-Lab.md).

## 7. H-04 — Multi-perspective localization

**Proposition.** Qualified combinations of perspectives reduce localization failures caused by information loss in a single perspective.

**Null.** Additional perspectives are redundant, introduce incompatible evidence, or improve apparent accuracy only by reducing coverage.

**Variables.** Time, spatial, progress, event and context perspectives; resolution; fusion policy; observation cost; projection distortion.

**Design.** Construct trajectories whose marginal projections overlap while their joint states differ. For example, admissible pairs (0,0) and (1,1) do not imply admissibility of (0,1). Compare individual projections, naive independent intersection, joint native evaluation, and qualified multi-perspective localization with native drill-down. Include missing and contradictory observations. Evaluate candidate recall before final qualification separately from final acceptance.

**Endpoints.** Candidate recall, candidate-set size, final FAR/FRR, abstention, native drill-down cost and information-loss residuals.

**Qualification.** Preserve joint constraints and provenance; improve final error at matched coverage and observation budget, or reduce candidate workload without losing required recall. Pilot margin: five percentage points lower error on a predeclared ambiguity-heavy subset, with no degradation beyond a declared noninferiority margin on the full set.

**Failure.** Marginal membership is mistaken for joint qualification, contradictory views are silently averaged, or benefit disappears under equal evidence and budget.

**Evidence status.** S/A; comparative empirical validation pending.

**Trace:** [TCI-006](../papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md), [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md), [EX-006](../examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md).

## 8. H-05 — Residual-driven channel evolution

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

**Proposition.** Localizing residuals and qualifying competing structural deltas can preserve valid experience and reject invalid generalization more effectively than unconditional expansion.

**Null.** A static model, periodic rebuild, or simple parameter update achieves equivalent results with less complexity.

**Variables.** Evolution policy; residual source; context drift; evidence quality; update budget; branch penalty; retention policy.

**Design.** Begin with passages at (0,0) and (1,0), radius 0.6. Admit independently qualified new passage (3,0) and retain negative witness (2,0). A global centroid-radius envelope covering all three centers includes the negative witness; a union of local radius-0.6 disks excludes it. This analytical example illustrates an operator difference, not general superiority. Add a second fixture where identical geometric positions have conflicting context-dependent labels, so geometry alone cannot resolve the conflict. Include noise, alignment errors, retractions and genuine regime change. Compare no change, unconditional expansion, full rebuild, local update, context fork and residual-driven operator selection.

**Endpoints.** Retained valid coverage, FAR/FRR, update cost, structural complexity, stale-certificate errors, rollback integrity, and branch routing coverage.

**Qualification.** No unauthorized publication; independent qualification bound to candidate version; rollback restores declared structural state without claiming to undo external actions. Comparative policy should reduce held-out error or update cost at matched complexity and coverage. Pilot target: 10% lower weighted error with weights frozen before evaluation.

**Failure.** Residuals trigger indiscriminate branching, known negatives are absorbed, old valid cases are forgotten, or branch routing is unsupported. Include no-change and defer as legitimate operators.

**Evidence status.** S/A; general incremental engine and comparative policy validation pending.

**Trace:** [TCI-008](../papers/TCI-008-Residual-Driven-Channel-Evolution.md), [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md), [EX-008](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md), [EXT-002](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md).

## 9. H-06 — Channel graph selection and switching

**Proposition.** Typed channel graphs with independently qualified transitions and stateful replay support verifiable prospective selection and switching; reverse requirements may improve preparation under incomplete conditions.

**Null.** Ordinary state-space planning with equivalent constraints provides the same functionality and efficiency; TCI organization adds no measurable benefit.

**Variables.** Edge semantics, graph size, state-dependent guards, resource budget, reverse requirement search, missing evidence.

**Design.** Use a finite graph with A→B requiring a permit (resource 1, cost 1), A→C (2,2), C→B (2,1), B→D (2,1), C→D (3,4). Without permit, budget 5 permits A-C-D at cost 6; budget 6 permits A-C-B-D at cost 4. With permit and budget 3, A-B-D costs 2. Enumerate feasible paths with an independent oracle. Include overlap edges that are not transitions, disjoint regions with qualified connectors, stale guards and path-dependent resource depletion. Compare membership-only selection, untyped reachability, conventional constrained planning, typed forward search and forward plus reverse requirement search.

**Endpoints.** False-feasible paths, missed feasible paths, optimality gap, search cost, correctly identified missing requirements, unresolved coverage.

**Qualification.** Every accepted deterministic path must replay successfully; exact search must match oracle within its declared scope. Budget exhaustion is unresolved, not proof of infeasibility. Test reverse search benefit at matched search budget, with a proposed 10% reduction in missed feasible opportunities or preparation cost.

**Failure.** Geometric overlap is treated as authorization, edge-local checks replace path replay, or reverse reasoning invents sufficient conditions. Conventional planning parity limits novelty claims but does not invalidate interoperability.

**Evidence status.** S/A; comparative implementation pending.

**Trace:** [TCI-007](../papers/TCI-007-Channel-Localization-Selection-and-Switching.md), [TCI-009](../papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md), [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md), [EX-007](../examples/EX-007-Channel-Selection-and-Switching-Lab.md), [EXT-001](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md).

## 10. H-07 — Cross-domain reuse and inheritance-based migration

![Migration architecture](../figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

**Proposition.** Encapsulating existing algorithms and aligning process structures can reduce repeated integration and maintenance effort across domains while preserving professional semantics and qualification.

**Null.** Conventional modular architecture, workflow engines or domain adapters achieve equal or better lifecycle cost; structural alignment adds unnecessary abstraction.

**Variables.** Architecture, migration stage, domain, developer familiarity, task complexity, LLM assistance, change frequency.

**Design.** Implement comparable bounded tasks in Market Informetrics (MI-SESI) and AI Geometrics (RDI): historical replay, localization, candidate method selection and evidence-guided next observation. Reuse the CCC/trajectory/channel/plugin contracts while keeping market and geological qualification separate. Compare native modular implementations, conventional workflow orchestration, SI without LLM, LLM orchestration without SI, and LLM+SI where feasible. Use equivalent requirements and counterbalanced implementation order; record human review and debugging time. Begin with historical replay and shadow operation, not autonomous real-world decisions.

**Endpoints.** Person-hours, changed code and tests, shared-core reuse, adapter effort, integration defects, semantic conformance, maintenance cost under standardized change requests, inference cost and human review burden.

**Qualification.** All domain invariants and authorization constraints pass. Proposed pilot target: 15% lower total effort for the second domain or a standardized change suite, including initial abstraction and verification costs. Report sensitivity to expected number of domains and changes; do not count lines reused as economic benefit by themselves.

**Failure.** Native semantics are weakened, hidden manual work dominates, or the shared core creates more maintenance coupling than it removes. A negative result may justify a narrower reusable primitive rather than a universal intermediate representation.

**Evidence status.** S; actual cross-domain migration and economic benefit pending.

**Trace:** [TCI-012](../papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md), [EX-009](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md), [EXT-004](../extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md).

## 11. H-08 — Implicit logical trajectory channel intelligence in LLMs

![Implicit logical channels](../figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

**Proposition.** Language-trained models may exhibit functional organization of families of valid logical trajectories, beyond memorization of individual solutions. A stronger, separate hypothesis is that internal representations and causal computations support such organization.

**Null / alternatives.** Knowledge retrieval, template memorization, local token prediction, generic search, task familiarity or output-format effects explain observed behavior without requiring a channel-like mechanism.

**Variables.** Task family, surface form, path diversity, held-out valid path, intermediate perturbation, context constraints, model checkpoint and inference budget.

**Design.** Generate finite symbolic tasks with independent transition rules and multiple valid solution paths. Hold out path compositions and task families; prevent template and answer leakage. Test paraphrases, novel valid paths, invalid intermediate states, repair and switching under changed constraints. Compare retrieval/template baselines, symbolic search, and model variants with matched inference resources. Score executable state transitions, not merely persuasive explanations. For open-weight models, examine aligned hidden-state trajectories across layers and token positions; use held-out probes and controls for lexical similarity, position, length and answer identity. Test causal interventions with matched random/control directions and monitor nonspecific degradation.

**Endpoints.** Valid unseen-path rate, invalid-path rejection, repair success, switching success, transfer, calibrated abstention; separately, out-of-sample representational prediction and intervention-specific causal effect.

**Qualification.** Functional support requires robust improvement over predeclared alternatives on held-out tasks, with matched knowledge and resources where possible. Representational support requires generalization beyond confounds. Mechanistic support requires intervention evidence with specificity and replication. Behavioral success alone does not establish literal CCC or channel data structures inside a model.

**Failure.** Gains vanish after leakage controls, representations track surface form only, or interventions produce only general performance degradation. Report each evidence level independently.

**Evidence status.** Research hypothesis; no TCI LLM training or mechanistic evidence admitted in this release.

**Trace:** [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

## 12. H-09 — Active structured trajectory channel distillation

![Active distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

**Proposition.** Explicit channel organization of qualified reasoning trajectories may improve student generalization and method selection beyond flat multi-CoT supervision, under controlled information and training budgets.

**Null.** Any gain is explained by extra tokens, knowledge, path diversity, relation labels, formatting or optimization differences rather than channel organization.

| Group | Supervision |
|---|---|
| G0 | Question and answer |
| G1 | Answer plus relevant knowledge |
| G2 | Single qualified CoT |
| G3 | Shuffled rationale control |
| G4 | Multiple qualified CoTs, flat representation |
| G5 | Same valid paths, explicitly organized channel |
| G6 | Channel plus qualified boundaries, counterexamples and switching supervision |

**Design.** Use EX-010 as symbolic foundation, not as evidence of trained-model improvement. Start with small open-weight students and a frozen base checkpoint. Generate teacher proposals and independently qualify paths using a symbolic oracle. Split by task family and path composition. Match training tokens, update count, optimizer, compute and inference budget as closely as feasible; report unavoidable differences. G3 is a diagnostic control, not guaranteed equivalent semantic content. The primary comparison is G5 versus G4. Add flat relation-label and formatting controls to separate graph organization from additional relational information. G6 versus G5 tests additional supervision, not organization alone. Use multiple seeds and preregister primary comparisons.

**Controlled variables.** Channel density, diversity, coverage, resolution, connectivity, boundary coverage and transfer coverage. Vary one factor or use a preregistered factorial design; preserve valid path identity and guard semantics.

**Endpoints.** Valid unseen-path generation (primary), path validity, counterexample detection, repair, switching, cross-domain transfer, answer accuracy, calibration, training and inference cost.

**Qualification.** Proposed pilot margin: five percentage points higher valid unseen-path rate for G5 over G4, with uncertainty and no material regression on ordinary answer accuracy. Confirm only if the preregistered effect criterion survives relation-information and formatting controls. If matching information and resources is impossible, narrow the causal claim accordingly.

**Failure.** No meaningful advantage over G4, gains disappear with matched controls, or structured supervision increases invalid path composition. CoT distillation is not assumed universally superior and is not proof of implicit channels.

**Evidence status.** S/A for symbolic design; neural training, statistical comparison and replication pending.

**Trace:** [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

## 13. H-10 — Learnable discrete–continuous perspective transformation

![Discrete–continuous perspectives](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

**Proposition.** Selecting and adapting qualified transformations between discrete and continuous perspectives can improve the accuracy–cost–generalization trade-off relative to fixed transformations.

**Null.** Fixed hybrid methods, adaptive numerical methods or conventional algorithm selection achieve equivalent results; learning introduces overhead or unsafe approximation.

**Variables.** Transformation family, resolution, workload, distortion, residual localization, selection policy, resource budget.

**Design.** Use discrete passages → continuous region → discrete block index → native boundary evaluation as a controlled fixture. Compare fixed depth, conventional adaptive refinement, manually selected hybrid policy and learned policy. Test changed dimensions, boundary density, update frequency and held-out shape families. Record transformation identity, preserved invariants, approximation bound or unknown status, native evidence references and fallback policy. Extend only after qualification to logical/semantic embeddings where Euclidean distance need not preserve logical relations.

**Endpoints.** Constraint violations, membership error, measured latency/memory, approximation error, transformation selection regret and transfer performance. For method-channel organization compare flat retrieval with structured retrieval using the same historical episodes and candidate methods.

**Qualification.** Preserve declared hard invariants; uncertain transformations must trigger fallback or abstention. At matched error and coverage, proposed pilot target: 10% lower total cost or selection regret on held-out workloads, including learning overhead. Compare against strong conventional adaptive baselines.

**Failure.** Learned switching hides representation loss, exceeds resource budgets, or offers no improvement over fixed/adaptive alternatives. No universal equivalence between discrete and continuous mathematics is asserted.

**Evidence status.** F/S/A and limited C for the underlying indexing fixture; learned transformation selection not validated.

**Trace:** [TCI-010](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md), [TCI-011](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md), [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md), [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 14. Shared measurement and qualification contract

Let TP, TN, FP and FN be counts among resolved cases against an independent reference. Report FAR = FP/(FP+TN), FRR = FN/(FN+TP), and coverage = resolved/eligible. A zero denominator is undefined, not zero error. Also report unresolved positive and negative cases separately when oracle labels exist, and worst-case error bounds treating unresolved cases as errors. Never improve reported error by silently dropping hard cases.

For a workload with Q queries and U updates, an illustrative amortized cost is (build_cost + sum(update_cost) + sum(query_cost) + qualification_cost)/Q, for Q > 0. Use consistent units; report memory separately unless a justified cost conversion is registered. Include training, inference and human review costs where relevant. For path search, regret is candidate cost minus oracle optimal feasible cost only when both are defined; infeasible or unresolved outputs have separate categories.

Hard constraints precede optimization. A lower latency or higher confidence cannot compensate for an invalid transition, unsound block certificate, or unauthorized action. Residuals are diagnostic quantities with explicit sign, units and perspective; they are not automatically calibrated probabilities. Compare residual magnitudes across methods only after justified normalization.

## 15. Experiment manifest and evidence admission

```yaml
experiment_id: TCI-H09-PILOT-001
hypothesis_ref: H-09
status: planned
protocol_version: 0.1.0
claim_refs: [RC-08]
primary_comparison: [G5, G4]
primary_endpoint: valid_unseen_path_rate
minimum_effect:
  value: 0.05
  unit: absolute_fraction
  status: proposed_pilot_margin
controls:
  - matched_valid_paths
  - matched_training_resources
  - flat_relation_information_control
  - formatting_control
split_unit: task_family_and_path_composition
oracle_ref: null
artifact_digest: null
model_checkpoint: null
seeds: []
analysis_plan_ref: null
results: null
qualification_status: not_evaluated
evidence_classes: [S]
limitations:
  - no_training_run_admitted
```

A result record must additionally identify dataset and code digests, environment, hardware, actual resources, excluded observations with reasons, raw outputs, uncertainty estimates, deviations, evaluator identity or version, and the exact claim scope. Admission states are planned, executed_unreviewed, qualified, rejected or inconclusive. Qualification is claim-specific. Store failed runs and negative evidence; never overwrite a previous result to make a new method appear retrospectively successful.

## 16. Four-phase validation gates

| Gate | Hypotheses | Minimum deliverable | Exit condition |
|---|---|---|---|
| I — Computing foundation | H-01–H-03 | Alignment, three construction families, native oracle, conservative index | Deterministic conformance; measured workload benchmark |
| II — Channel intelligence | H-04–H-06 | Multi-perspective fixture, typed graph, isolated CDE deltas | Replay and rollback integrity; held-out comparative results |
| III — Method intelligence and applications | H-07, H-10 | Two domain adapters, method registry, adaptive selection | Equivalent domain semantics; measured reuse and selection costs |
| IV — Intelligence development | H-08–H-10 | Symbolic oracle, controlled student training, optional mechanistic study | Preregistered behavioral comparisons; separately qualified representation and causal evidence |

Gate completion is not implied by publication of a specification. Earlier gates can be independently useful even when later hypotheses fail. Phase IV is not a dependency of the basic TCI MVP.

## 17. Open residuals and decision rules

- **R-H01:** What semantic invariants are shared across domains without flattening native constraints?
- **R-H02/H03:** Which shape, dimension and workload regimes favor each method and addressing scheme?
- **R-H04:** When does another perspective supply independent information rather than duplicate evidence?
- **R-H05:** How should branch complexity, retention and changing context be balanced?
- **R-H06:** What advantage remains after comparison with mature constrained planning?
- **R-H07:** At what scale does inheritance-based migration repay its abstraction cost?
- **R-H08/H09:** Can logical channel effects be separated from memorization, extra supervision and generic search?
- **R-H10:** Which transformation invariants and loss bounds are learnable, and which require explicit guarantees?

A negative result may motivate narrower capability boundaries, a repaired experiment, a competing method, or retirement of a claim. Use CDE to version research protocols and candidate methods, but never use a revised hypothesis to retroactively qualify the data that motivated it. Confirm revised hypotheses on fresh evidence. See [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) and [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md).

## 18. Conclusion

TCI is a research program rather than a declaration that all proposed intelligence has already been realized. Its immediate engineering opportunity is the qualification of lightweight trajectory-channel computing primitives. Its broader opportunity is to investigate whether experience organization, method selection, perspective transformation and active distillation can support growing intelligence.

The ten hypotheses deliberately separate those opportunities into independently testable questions. Existing mathematical techniques, conventional software architecture, constrained planning, adaptive computation and knowledge distillation must be treated as serious baselines. A systematic literature comparison remains open; see [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md).

**A hypothesis becomes a useful intelligence asset when its capability boundary, evidence requirements, and possible failure are as explicit as its proposed benefit.**
