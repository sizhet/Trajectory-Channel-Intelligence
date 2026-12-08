# TCI — Claims and Evidence

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

| Field | Value |
|---|---|
| Release | v0.1.0 |
| Document | Research claims and evidence assessment |
| Status | Specification-first research program |
| Scope | Computing primitives, channel intelligence, method learning, architectural migration and intelligence development |

## 1. Purpose and research boundary

TCI investigates how historical trajectories represented by CCC-based structural objects can be organized into computable, selectable and incrementally evolving channels. Its research program starts with geometric cross-section computation and extends toward process decisions, growing method intelligence and controlled intelligence development in language models.

This document separates what follows from mathematics, what is specified as an engineering design, what has limited computational support, and what remains a hypothesis. A specification, architecture figure, illustrative example or DOI release is not by itself evidence of implementation effectiveness, scientific novelty or empirical validity.

![TCI research framework](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

See [TCI-001](../papers/TCI-001-Overview-and-Research-Framework.md) for the overall architecture. The claim identifiers below are intended as stable cross-references for the companion structural claims registry and validation roadmap.

## 2. Evidence vocabulary

| Code | Evidence class | Interpretation |
|---|---|---|
| F | Established foundation | A standard mathematical or computational result under stated assumptions; not a TCI novelty claim. |
| S | Specification | An explicit proposed representation, interface or contract. |
| A | Analytical evidence | A derivation or manually checkable finite fixture. |
| C | Computational evidence | A recorded execution with identified workload, implementation and checks. |
| E | Empirical evidence | Controlled measurements on an independently defined evaluation population. |
| R | Replicated evidence | Independent reproduction or replication within a stated scope. |
| M | Mechanistic evidence | Evidence that a proposed internal mechanism causally contributes to behavior. |

These classes are not a universal ordinal scale. An analytical proof can establish a narrow invariant without empirical testing; an empirical performance gain does not establish an internal mechanism. Evidence must be matched to the proposition being assessed.

Use the dispositions `supported_within_scope`, `specified`, `partially_supported`, `open`, `contradicted`, and `superseded`. Missing evidence is not negative evidence. A claim may have several evidence records with different scopes and dispositions.

## 3. Claims at a glance

| ID | Research claim | Current basis | Release assessment |
|---|---|---|---|
| RC-01 | Generalized CCC-based trajectory representation | S, A | Specified; cross-domain adequacy open |
| RC-02 | Open cross-section computation plugin architecture | F, S, A | Specified; interoperability open |
| RC-03 | Variable-size block index and hybrid qualification | F, S, A, limited C | Narrow synthetic support; performance open |
| RC-04 | Trajectory channel selection and switching | S, A | Finite analytical support; operational efficacy open |
| RC-05 | Residual-driven channel evolution | S, A | Finite counterexamples motivate design; lifecycle efficacy open |
| RC-06 | Channel-based growing method intelligence | S, A | Proposed; autonomous learning open |
| RC-07 | AI-native process intelligence and architectural migration | S | Proposed; cross-domain economics open |
| RC-08 | Logical channel intelligence and active distillation | S, A | Hypothesis; model training and mechanism evidence open |

Discrete–continuous perspective unification is a cross-cutting research direction associated with RC-01, RC-03 and RC-06 rather than an additional assertion of mathematical equivalence.

## 4. RC-01 — Generalized CCC-based trajectory representation

**Proposition.** A shared structural representation can organize ordered occurrences, native evidence, context, metric perspectives, alignment correspondences, passages and channel versions while preserving domain-specific semantics.

**Basis.** Ordered sequences and coordinate representations are established foundations. The proposed contribution is their organization through CCC identities, evidence references and independently versioned perspectives. [TCI-002](../papers/TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md) and [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md) define the candidate contract. [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md) separates alignment from extraction.

**Analytical boundary.** For a polyline segment with endpoints a and b, signed plane offsets d_a and d_b of opposite sign yield intersection parameter lambda = d_a/(d_a-d_b). This establishes an intersection for the interpolated segment, not an observed physical crossing. Coplanar segments, multiple visits and missing samples require separate dispositions. Equal sample indices do not establish correspondence.

**Required evidence.** Round-trip preservation of identity, units, order, provenance, context and constraints; alignment error against known correspondences; independent adapters for market-like and geometrics-like processes; tests for loops and incomplete observations.

**Failure conditions.** Loss of decision-relevant semantics, systematic alignment bias, or domain adapters that must reconstruct the entire shared representation independently would limit the claim. Euclidean encoding is not presumed to preserve logical relations.

**Status:** specified. H-01 addresses cross-domain adequacy.

## 5. RC-02 — Open cross-section computation plugin architecture

**Proposition.** Construction and evaluation can be encapsulated behind a common contract while preserving algorithm-specific semantics, residual definitions and applicability boundaries.

The initial family comprises Algorithm 11 (centroid-radius), Algorithm 12 (passage union), Algorithm 13A (extended convex hull), Algorithm 13B (interpolated passage approximation), and an open family of additional plugins. These geometric techniques are not claimed as new mathematics.

For passages p_j in Euclidean space, Algorithm 11 constructs c = mean(p_j), R = max_j ||p_j-c|| and accepts x when ||x-c|| <= R+s, with s >= 0. Algorithm 12 accepts x when at least one ||x-p_j|| <= r_j. Algorithm 13A accepts x when dist(x,conv(P)) <= s. Algorithm 13B requires explicit approximation bounds and provenance for generated or derived passages.

For P = {(-2,0),(2,0)}, s = r_j = 0.5, the following are analytically checkable:

| Query | 11 | 12 | 13A |
|---|---|---|---|
| (0,0) | Yes | No | Yes |
| (0,1) | Yes | No | No |
| (3,0) | No | No | No |

These are different region definitions, not contradictory implementations of one region. A geometric Yes is not evidence of safety, causal validity or authorization.

**Required evidence.** Plugin conformance tests, independently implemented reference oracles, numerical boundary cases, empty and degenerate inputs, uncertainty and provenance checks, and comparisons under a common workload. A method-specific residual is not automatically a calibrated confidence score.

**Failure conditions.** Hidden semantic changes across plugins, inability to express unresolved evaluations, or excessive adapter overhead may defeat the proposed architecture.

**Status:** mathematical fixtures supported within scope; interface specified. See [TCI-004](../papers/TCI-004-Open-Cross-section-Computation-Algorithms.md), [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md) and EX-001 through EX-004. H-02 addresses capability boundaries.

## 6. RC-03 — Variable-size block index and hybrid qualification

**Proposition.** Conservative discrete indexing can accelerate qualification of a continuous region while preserving the membership semantics of its native evaluator.

For a region S and block B, certify INSIDE only when B is a subset of S; certify OUTSIDE only when B and S are disjoint. Otherwise mark UNRESOLVED and refine or invoke the native evaluator. A missing index entry is not an OUTSIDE certificate. These implications establish soundness conditional on correct certificates, version matching and correct fallback.

For a union of closed balls, coverage by one ball is sufficient but not necessary for INSIDE; disjointness from every ball is sufficient for OUTSIDE. Conservative bounds may therefore increase fallback without changing the correct answer. Finite-precision arithmetic requires separate safeguards.

![Hybrid qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

### 6.1 Limited computational evidence

[EX-005](../examples/EX-005-Variable-size-Block-Index-Lab.md) records a synthetic two-disk fixture with centers (-2,0) and (2,0), radii 0.5, a dyadic root [-4,4)^2 and 65,536 grid queries per depth. Its recorded reference execution compares adaptive tree descent and a finest-cell directory with the native membership evaluator.

| Depth | Tree leaves | Directory entries | Direct decisions | Fallbacks | Mismatches |
|---:|---:|---:|---:|---:|---:|
| 2 | 16 | 16 | 32,768 | 32,768 | 0 |
| 4 | 64 | 256 | 59,392 | 6,144 | 0 |
| 6 | 256 | 4,096 | 64,384 | 1,152 | 0 |
| 8 | 880 | 65,536 | 65,272 | 264 | 0 |

This is 262,144 query-depth combinations and 524,288 indexed membership evaluations across the two addressing strategies. The table is a report of the example's recorded execution, not a fresh benchmark performed for this document. Independent reproduction remains pending.

The workload is exterior-heavy; zero mismatches do not establish universal correctness. Directory entry counts are not measured memory bytes. No measured latency, throughput, or production update cost is asserted. Expected constant-time hash lookup after key formation is conditional on the addressing scheme and hash behavior; it is not a universal property of variable-size indexing.

### 6.2 Qualification plan

Compare native scanning, fixed-grid indexing, adaptive tree descent and direct directory addressing. Include boundary-heavy, clustered, high-dimensional and changing workloads. Measure build time, query latency distribution, peak memory, update cost, fallback fraction and oracle disagreement. Verify stale-certificate rejection and conservative numerical behavior.

**Failure conditions.** Any incorrect certified membership falsifies the soundness claim for that implementation and configuration. Excessive memory, fallback or rebuild cost can defeat the performance hypothesis without defeating soundness.

**Status:** narrow computational support; general performance open. See [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md). H-03 addresses cost; H-10 addresses hybrid perspective selection.

## 7. RC-04 — Channel localization, selection and switching

**Proposition.** Typed channel graphs with independently qualified transition edges can support prospective process decisions beyond passive membership tests.

Similarity, overlap, correspondence, refinement, lineage and dependency edges must not be interpreted as executable transitions. A transition requires explicit source state, target conditions, guards, resources and evidence. A path must be replayed with state updates; individually admissible edges do not guarantee a jointly admissible path.

An analytical fixture from [EX-007](../examples/EX-007-Channel-Selection-and-Switching-Lab.md) uses directed edges A→C (resource 2, cost 2), C→B (2,1), B→D (2,1), C→D (3,4), and A→B (1,1) guarded by a permit. Without the permit, budget 5 admits A→C→D at cost 6; budget 6 admits A→C→B→D at cost 4. With the permit and budget 3, A→B→D costs 2. These conclusions follow by enumerating the stated paths; they are not operational performance measurements.

Forward Two-Ways CCC explores consequences of candidate actions. Reverse Two-Ways CCC identifies missing prerequisites or observations for a desired claim; it is not necessarily an inverse function. Budget exhaustion must be distinguished from proven infeasibility.

**Required evidence.** Exhaustive finite-state oracle, guard and resource replay, comparison with unqualified reachability and ordinary constrained planning, missing-requirement detection, and independent outcome evaluation. Measure false-feasible paths, missed feasible paths, cost, search effort and switching instability.

**Failure conditions.** Unsound transitions, invalid path composition, or no measurable benefit relative to suitable planning baselines limit the claim.

**Status:** specified with analytical fixtures. See [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md) and [EXT-001](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md). H-06 addresses graph-based selection; H-04 addresses multi-perspective localization.

## 8. RC-05 — Residual-driven channel evolution

**Proposition.** Localizing residuals before selecting a structural change may preserve qualified experience better than unconditional expansion or indiscriminate branching.

Consider historical centers (0,0), (1,0) and a newly admitted center (3,0), with passage radius 0.6. The query (2,0) lies outside the union of the three disks but inside a centroid-radius envelope with extension 0.6. This counterexample shows that global expansion can introduce geometric acceptance absent from a local union. It does not establish that the union is always the correct domain model.

When the same position has incompatible domain labels in different contexts, no deterministic position-only membership function can distinguish them. A contextual branch or additional perspective may help if the distinguishing information is available and independently qualified. Noise, misalignment or missing evidence may instead call for repair, observation or no change.

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

CDE proposes isolated candidate deltas, dependency invalidation, independent qualification, atomic publication and versioned restoration. Restoring a computational snapshot does not reverse external actions. Historical evidence and rejected candidates should remain traceable subject to lawful retention requirements.

**Required evidence.** Compare static channels, unconditional expansion, full rebuild and residual-driven alternatives on time-ordered held-out trajectories. Measure false acceptance, false rejection, outcome loss, complexity, update cost and rollback consistency. Exercise stale bases, failed publication, overlapping regions, branch routing ambiguity and merge conditions.

**Failure conditions.** Harmful branch proliferation, leakage from evaluation data, incorrect invalidation, or failure to preserve qualified behavior may defeat the proposed evolution policy.

**Status:** analytical motivation; lifecycle implementation and comparative effectiveness open. See [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md) and [EXT-002](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md). H-05 addresses structural preservation.

## 9. RC-06 — Channel-based growing method intelligence

**Proposition.** Method episodes can be represented as trajectories, organized into channels and used to improve method discovery, selection, composition, transfer and evolution.

Distinguish experience learning (changing a channel), method learning (changing the method or its applicability policy), and meta-method learning (changing how methods are discovered and qualified). A stored execution trace is not itself a learned method. Repeated successful traces do not establish applicability outside their evaluated context.

A method object should carry identity, version, input/output contract, preconditions, resource limits, supporting evidence, counterexamples, unknown regions and lineage. A method trajectory should retain problem context, candidate alternatives, calls, intermediate states, qualification, cost and outcome. Channel organization must not create unqualified transitions by combining individually valid traces.

![Growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

**Required evidence.** Compare manual policies, flat episode retrieval, conventional algorithm selection and structured method channels under matched candidate methods, information and budgets. Hold out problem families and contexts. Test negative transfer, counterexample-driven repair and independent qualification. Bound recursive learning by resource budgets and termination conditions.

**Failure conditions.** No gain beyond flat retrieval, higher error or maintenance cost, or inability to recognize unsupported contexts would constrain the claim. Autonomous learning is not required for the first computing MVP.

**Status:** specified research direction; autonomous method and meta-method learning open. See [TCI-010](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md), [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md) and [EXT-003](../extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md).

## 10. RC-07 — AI-native process intelligence and architectural migration

**Proposition.** Existing professional algorithms and workflows may be inherited through explicit contracts and shared structural organization, reducing duplicated integration and supporting AI-assisted method orchestration.

The proposed migration proceeds through algorithm encapsulation, structural alignment, AI-assisted orchestration and growing method intelligence. It does not require replacement of existing professional software. Many existing systems already provide modular workflows, planning, optimization and verification. TCI must demonstrate an incremental benefit over those alternatives.

The candidate Structural Process Intermediate Representation (SPIR) retains native evidence, subject identity, events, context, goals, constraints, transitions and provenance. A common representation is not a common causal model or common domain decision rule.

MI-SESI and AI Geometrics are proposed complementary application relays. A shared core may support alignment, channel computation, indexing, qualification and method registries; domain adapters retain financial or geological semantics. Historical replay and shadow evaluation should precede consequential use.

**Required evidence.** Two independently integrated adapters, a shared core with measured reuse, comparisons with conventional modular implementations, integration effort, maintenance cost, semantic preservation and independent domain evaluation. Include migration and governance overhead, not only reused lines of code. Respect access rights, licenses and execution authority.

**Failure conditions.** Domain-specific reimplementation, semantic loss, excessive integration cost or unreliable orchestration may defeat the proposed engineering advantage.

**Status:** architectural proposal; no production migration or economic benefit established. See [TCI-012](../papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md) and [EXT-004](../extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md). H-07 addresses reuse economics.

## 11. RC-08 — Logical channel intelligence and active distillation

**Proposition.** Language learning may develop functional competence over families of logical trajectories, and explicit channel organization may support controlled development of that competence.

Language contains descriptions of problem-solving paths as well as facts. This motivates a hypothesis, not a conclusion about transformer internals. CoT distillation gains are compatible with trajectory learning but also with additional task information, supervision density, regularization, format effects and teacher quality. CoT is not universally superior, and a generated rationale need not faithfully describe the model's internal computation.

![Implicit logical channels](../figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

### 11.1 Controlled supervision

| Group | Supervision |
|---|---|
| G0 | Question and answer |
| G1 | Answer plus relevant knowledge |
| G2 | Single ordered valid CoT |
| G3 | Order-perturbed rationale control |
| G4 | Multiple valid CoTs, flat organization |
| G5 | Structured channel representation of matched paths |
| G6 | Channel plus boundaries, counterexamples and switching supervision |

The critical G4/G5 comparison must distinguish organization from additional relational information. Include a flat relation-matched control and a format control. Match base checkpoint, task distribution, knowledge, valid paths and training budgets as closely as possible; report unavoidable differences. Treat G6 as a combined intervention unless its components are separately ablated. Use independent symbolic verification and split by problem family and path structure to reduce leakage.

### 11.2 Evidence levels

- Behavioral: valid unseen paths, repair, boundary recognition, method selection and transfer under controlled evaluation.
- Representational: alignment, probing and clustering of internal states, with controls for token identity, length, layer and nuisance variables.
- Mechanistic: interventions on candidate representations with matched controls and evidence of selective causal effects.

Behavioral improvement does not prove internal CCC objects or explicit channel graphs. A successful probe does not establish causal use. A local causal intervention does not establish a universal model architecture.

**Required evidence.** Small open-weight model experiments, multiple seeds, uncertainty estimates, held-out tasks, independent oracle and reproducibility artifacts; subsequent mechanistic studies with appropriate controls. Distinguish inference-time external SI guidance from parameter updates.

**Failure conditions.** Gains disappearing after resource and information matching, failure to generalize to unseen paths, or causal results explained by nonspecific perturbation would weaken the relevant hypothesis. Negative results should be retained.

**Status:** open. No neural distillation, hidden-state analysis or causal intervention is established by this release assessment. See [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md) and [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md). H-08 and H-09 address functional learning and structured supervision.

## 12. Cross-cutting claim — Discrete–continuous perspective unification

Discrete and continuous representations can be complementary perspectives of a shared structural object for a specified task. TCI illustrates this through discrete passages, continuous regions, discrete indexes and local continuous qualification. This is a claim about organization and qualified transformation, not universal mathematical equivalence or lossless conversion.

A transformation contract should state preserved properties, approximation bounds where available, information loss, applicability, provenance, computational cost and fallback. Differential trees may organize refinement and coarsening. Logical truth must not be identified with continuous confidence, and embedding proximity must not be identified with semantic or causal equivalence.

![Discrete–continuous perspectives](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

Existing numerical analysis, computational geometry, adaptive meshes, hybrid dynamical systems and abstract interpretation provide important foundations and baselines. The open research question is whether selecting and evolving transformations as method objects yields additional benefit.

**Status:** supported as a narrow computing construction; broader learnable perspective intelligence open. See [TCI-011](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md). H-10 addresses adaptive transformation.

## 13. Hypothesis traceability

The following IDs are the proposed program-level hypothesis identifiers. Extension-local hypotheses refine them rather than replace them.

| ID | Testable direction | Claims | Primary comparison |
|---|---|---|---|
| H-01 | Shared trajectory organization preserves domain semantics | RC-01 | Shared adapters vs independent representations |
| H-02 | Algorithm-specific capability boundaries improve selection | RC-02, RC-06 | Boundary-aware vs fixed or boundary-blind selection |
| H-03 | Hybrid index reduces cost at matched membership correctness | RC-03 | Native scan vs indexed evaluation |
| H-04 | Multiple perspectives resolve single-view failures | RC-01, RC-04 | Single vs qualified multi-perspective evaluation |
| H-05 | Residual-driven branching preserves qualified experience | RC-05 | Local repair/branching vs unconditional expansion |
| H-06 | Typed graphs improve verifiable channel selection and switching | RC-04 | Qualified transitions vs unqualified reachability and planning baselines |
| H-07 | Reusable primitives reduce integration and maintenance cost | RC-07 | Shared core vs conventional modular implementations |
| H-08 | Language learning supports generalization over logical path families | RC-08 | Ordered and diverse path supervision vs matched controls |
| H-09 | Structured channel distillation has independent benefit | RC-08 | G5 vs G4 and relation-matched controls |
| H-10 | Learnable discrete–continuous transformations improve task tradeoffs | RC-03, RC-06 | Adaptive vs fixed transformation policies |

All ten program-level hypotheses remain open as general empirical propositions. Narrow analytical and computational support does not close them. Effect sizes, acceptance thresholds, sample sizes and statistical procedures should be registered before confirmatory experiments.

## 14. Evidence admission and reproducibility contract

Each evidence record should identify the precise claim, scope, source, method, version, assumptions, comparison, outcome and limitations. An illustrative record follows; it is not a newly executed test.

```yaml
record_id: TCI-EV-A-001
claim_ref: RC-02
hypothesis_refs: [H-02]
evidence_class: A
origin: derived
qualification: supported_within_scope
source_ref: papers/TCI-004-Open-Cross-section-Computation-Algorithms.md
fixture:
  metric: euclidean_2d
  centers: [[-2, 0], [2, 0]]
  radius_or_extension: 0.5
  query: [0, 0]
expected_membership:
  algorithm_11: 'yes'
  algorithm_12: 'no'
  algorithm_13A: 'yes'
execution_status: analytical_only
implementation_commit: null
independent_replication: not_performed
limitations:
  - region_semantics_differ
  - no_domain_outcome_evidence
```

For computational or empirical records add dataset identity and digest, code commit, environment, random seeds, configuration, hardware, split policy, oracle version, raw outputs, metrics and uncertainty. Record negative outcomes and deviations from protocol. Evidence origin (observed, derived, generated) is independent of qualification. Do not label a synthetic fixture as observed professional experience.

A result should be independently reviewable without relying on a model's narrative of its own success. Where raw data cannot be shared, state the access constraint and provide permissible reproduction materials; do not silently substitute a synthetic dataset as equivalent evidence.

## 15. Evaluation metrics and common controls

| Dimension | Measures and controls |
|---|---|
| Geometry | Oracle mismatch, false acceptance/rejection, boundary and alignment error |
| Index | Build/query/update time, latency distribution, memory, fallback fraction |
| Process | Feasible-path replay, goal attainment, constraint violations, resource use |
| Evolution | Retained valid behavior, regression, complexity, rollback consistency |
| Method learning | Selection regret, transfer success, negative transfer, qualification cost |
| Architecture | Integration effort, reuse, maintenance effort, domain semantic preservation |
| LLM development | Answer and path validity, unseen path generation, repair, transfer, causal specificity |

Define positive and negative populations explicitly. An undefined rate with zero denominator is not zero. Separate geometric membership labels from domain outcomes. Report uncertainty, workload composition and failures; avoid comparing aggregate accuracy across different task distributions. Use held-out trajectories or time windows rather than random splits of near-duplicate passages. For adaptive experiments, reserve a final evaluation set untouched by method selection.

## 16. Validation gates and release discipline

**Gate I — Computing foundation.** Independently implement and check alignment, three construction families, conservative indexing and qualification. Require oracle agreement within a documented numerical contract. No LLM is necessary.

**Gate II — Channel intelligence.** Validate typed graphs, resource-aware transitions, residual localization, candidate evolution and snapshot restoration against finite-state and rebuild oracles.

**Gate III — Method intelligence and applications.** Compare method selection and structured episode reuse, integrate two domain adapters, and measure engineering costs and domain outcomes. Human approval and independent domain checks remain separate from geometric qualification.

**Gate IV — Intelligence development.** Execute controlled small-model distillation, followed by representational and causal studies only where earlier evidence justifies the expense.

These are proposed gates, not completed milestones. A failed gate should trigger localization of the residual and revision, narrowing, deferral or rejection of the affected claim. CDE provides a candidate governance model for the research artifacts themselves: preserve previous versions and the reasons for changes.

## 17. Related-work and novelty discipline

TCI builds on established work in trajectory analysis, computational geometry, spatial indexes, adaptive discretization, constrained planning, workflow systems, algorithm selection, continual learning, knowledge distillation and mechanistic interpretability. No systematic literature review or priority search is asserted here. The proposed contribution lies in the integration and qualification of these mechanisms as reusable, evolving structural intelligence objects; even that integration requires comparison with existing systems.

Related SI research entry points include [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications), [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding) and [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence). These are research connections, not independent validation of TCI. External repository contents and release metadata have not been reverified for this document.

## 18. Release assessment and open relay

TCI v0.1.0 should be presented as a specification-first research program with mathematical foundations, analytical fixtures and limited recorded synthetic computational evidence. It should not be presented as a validated general-purpose decision system, an implemented autonomous method-learning engine or a demonstrated mechanism of LLM intelligence.

The strongest immediate engineering relay is to reproduce the computing fixtures, establish independent oracles, implement the plugin contracts and measure correctness and cost. The broader research relays should progress only with evidence appropriate to their claims.

Companion documents (planned repository paths):

- [TESTABLE-HYPOTHESES.md](TESTABLE-HYPOTHESES.md) — experimental hypotheses and falsification protocols.
- [OPEN-RESIDUALS-AND-RELAY.md](OPEN-RESIDUALS-AND-RELAY.md) — unresolved questions and research handoffs.
- [MVP-VALIDATION-ROADMAP.md](MVP-VALIDATION-ROADMAP.md) — staged implementation and qualification.
- [BASELINES-AND-RELATED-WORK.md](BASELINES-AND-RELATED-WORK.md) — comparison landscape.
- [STRUCTURAL-CLAIMS-REGISTRY.md](STRUCTURAL-CLAIMS-REGISTRY.md) — versioned claim identities and evidence references.

**Research principle:** A growing intelligence architecture must also support growing evidence about its own capability boundaries. Claims should evolve when evidence changes, not when architectural ambition increases.
