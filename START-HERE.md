# Start Here — Trajectory Channel Intelligence (TCI)

> From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems

**Version:** v0.1.0 · Specification-first research program and open engineering relay

[Overview](README.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [Figure index](FIGURE-INDEX.md) · [Relay invitation](RELAY-INVITATION.md)

## 1. What is TCI?

TCI investigates how historical trajectories, represented as sequences of CCC-based structural objects, can be organized into computable, selectable and incrementally evolving trajectory channels. It begins with a small geometric question: given a candidate position and a collection of historical passages through an aligned cross-section, does the position belong to the region constructed by a specified method?

The research then asks how channels can be localized, selected, connected, switched, qualified and evolved; how the methods performing these operations can themselves be learned; and how the resulting computing primitives can be inherited by professional software and AI-native process decision systems.

![TCI overview](figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

TCI is a proposed architecture and research program, not a claim that a complete autonomous learning system has been implemented. Read the evidence and capability boundaries alongside the architecture.

## 2. A five-minute introduction

1. A **trajectory** records a sequence of CCC objects, retaining position or metric representation together with relevant context, identity, evidence and constraints.
2. A **channel** organizes a family of trajectories under a declared perspective and alignment coordinate.
3. A **cross-section** represents a local region constructed from passages through a common coordinate or geometric section.
4. A **plugin** defines how that region is constructed and how membership is evaluated.
5. A **qualified channel graph** distinguishes structural relationships from feasible transitions.
6. A **residual** identifies a discrepancy requiring investigation; it does not automatically authorize an update.
7. **Growing method intelligence** investigates how construction, selection, transformation and qualification methods can themselves evolve.

Start with [TCI-001](papers/TCI-001-Overview-and-Research-Framework.md) for the conceptual framework and [TCI-002](papers/TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md) for the data model.

![CCC trajectory and channel representation](figures/Fig-002-CCC-Trajectory-and-Channel-Representation.png)

## 3. Choose a reading path

| Reader or goal | Recommended entry | Continue with |
|---|---|---|
| New reader | README, TCI-001, TCI-002 | TCI-004, TCI-007 |
| Computational geometry engineer | TCI-003, TCI-004, TCI-005 | SPEC-002–005, EX-001–006 |
| Process decision engineer | TCI-007, TCI-009 | SPEC-006, EX-007, EXT-001 |
| Continual learning researcher | TCI-008, TCI-010 | SPEC-007–008, EX-008–009, EXT-002–003 |
| Professional software architect | TCI-012, EXT-004 | EX-009, H-07 |
| LLM researcher | EXT-005, EXT-006 | EX-010, H-08–09 |
| Hybrid computation researcher | TCI-011, EXT-007 | EX-005, H-10 |
| Reviewer or independent replicator | CLAIMS-AND-EVIDENCE, TESTABLE-HYPOTHESES | BASELINES-AND-RELATED-WORK, STRUCTURAL-CLAIMS-REGISTRY |

All identifiers can be resolved through [CONTENTS.md](CONTENTS.md). These paths are recommendations rather than prerequisites for every contribution.

## 4. Path A — Build the smallest computing core

Read in this order:

- [TCI-003 — Alignment and extraction](papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md)
- [TCI-004 — Cross-section algorithms](papers/TCI-004-Open-Cross-section-Computation-Algorithms.md)
- [TCI-005 — Indexing and hybrid qualification](papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md)
- [SPEC-001 — Data model](specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md)
- [SPEC-002 — Alignment interface](specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md)
- [SPEC-003 — Plugin interface](specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [SPEC-004 — Block index](specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md)
- [SPEC-005 — Qualification contract](specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)

![Three construction algorithms](figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

### A small analytical fixture

Use two passages at (-2, 0) and (2, 0), with radius or extension 0.5. The centroid-radius construction has center (0, 0) and radius 2.5. The observed-passage union consists of two closed disks of radius 0.5. The extended convex construction is the line segment between the passages expanded by a disk of radius 0.5.

| Query | Centroid-radius | Passage union | Extended convex hull |
|---|---|---|---|
| (0, 0) | Yes | No | Yes |
| (0, 1) | Yes | No | No |
| (3, 0) | No | No | No |

These are analytical expectations, not newly executed benchmark results. The differences illustrate model assumptions, not a universal ranking of algorithms. Generated convex interior passages must not be represented as historical observations.

### Run the example sequence

1. [EX-001 — Centroid-radius](examples/EX-001-Centroid-Radius-Channel-Lab.md)
2. [EX-002 — Observed passage union](examples/EX-002-Observed-Passage-Union-Lab.md)
3. [EX-003 — Convex construction](examples/EX-003-Convex-Channel-Construction-Lab.md)
4. [EX-004 — Non-convex and multi-center channels](examples/EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md)
5. [EX-005 — Variable-size block index](examples/EX-005-Variable-size-Block-Index-Lab.md)
6. [EX-006 — Unaligned trajectories](examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md)

The example documents are laboratory entry points; consult each document for its execution status and dependencies. Do not assume that a described experiment has already been executed.

### First implementation milestone

Implement immutable input records, a common alignment coordinate, passage extraction, three construction plugins and a native membership oracle. Add conservative block certificates only after native evaluation is correct. A block fully contained in the region can return Yes; a disjoint block can return No; an unresolved block requires refinement or native evaluation. Missing index entries are not negative evidence.

![Hybrid qualification](figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

The minimal core needs neither an LLM nor autonomous method learning. See [implementation/README.md](implementation/README.md) and the [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md).

## 5. Path B — From membership to process decisions

Read [TCI-006](papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md), [TCI-007](papers/TCI-007-Channel-Localization-Selection-and-Switching.md), [TCI-009](papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md) and [SPEC-006](specs/SPEC-006-Channel-Graph-and-Switching-Interface.md).

![Channel selection and switching](figures/Fig-007-Channel-Localization-Selection-and-Switching.png)

Move from passive membership to active candidate-path evaluation. Similarity, overlap, correspondence, refinement, lineage and dependency edges are not executable transitions. Only independently qualified transition edges may support a feasible path, subject to current state, guards, resources and authorization.

Forward reasoning asks what paths are feasible from the current state. Reverse reasoning asks what conditions are required to reach a desired state. Reverse reasoning is not necessarily an inverse function. A search that exhausts its budget does not establish infeasibility.

Start with [EX-007](examples/EX-007-Channel-Selection-and-Switching-Lab.md) and [EXT-001](extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md).

## 6. Path C — Grow channels and methods

Read [TCI-008](papers/TCI-008-Residual-Driven-Channel-Evolution.md), [TCI-010](papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md), [SPEC-007](specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md) and [SPEC-008](specs/SPEC-008-Method-Selection-and-Learning-Interface.md).

![Residual-driven evolution](figures/Fig-008-Residual-Driven-Channel-Evolution.png)

Keep three levels distinct:

- Experience learning changes the channel or its representation using qualified evidence.
- Method learning changes the methods used to construct, select or transform channels.
- Meta-method learning changes the procedures used to discover and qualify methods.

Use CDE (Constrained Delta Evolution) to stage candidate changes, qualify them independently and publish versioned snapshots. Expansion is only one option; local repair, contraction, branching, merging, refinement, deferral and no change may be preferable. Rollback restores a qualified computational state subject to current constraints; it does not undo external actions.

Try [EX-008](examples/EX-008-Residual-Driven-Channel-Branching-Lab.md) and [EX-009](examples/EX-009-Cross-Domain-Method-Selection-Lab.md). Continue with [EXT-002](extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md) and [EXT-003](extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md).

## 7. Path D — Cross-domain engineering and architectural migration

Read [TCI-012](papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md) and [EXT-004](extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md).

![Architectural migration](figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

The proposed migration is inheritance-based: encapsulate existing algorithms, align structural interfaces, introduce AI-assisted orchestration and investigate qualified method growth. Existing professional software remains a source of mature algorithms and domain knowledge. TCI does not require replacing it wholesale.

Two proposed application programs provide complementary tests:

| Program | Native evidence | Candidate use of shared TCI core |
|---|---|---|
| MI-SESI / Market Informetrics | Temporal events, market observations, subject interventions | Pattern localization, regime comparison and qualified decision support |
| AI Geometrics / RDI | Spatial observations, historical events and exploration records | Historical experience retrieval, missing-evidence discovery and next-observation proposals |

Each domain retains its own constraints, evidence semantics and independent outcome evaluation. Shared geometry alone cannot establish profitability, geological validity or execution safety. Compare integration and maintenance costs against strong conventional modular baselines.

## 8. Path E — LLM intelligence development

Read [EXT-005](extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md) and [EX-010](examples/EX-010-Active-Logical-Channel-Distillation-Lab.md).

![Hypothesized logical trajectory channels](figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

The research hypothesis is that large-scale language learning may support generalization over families of logical problem-solving paths. A generated chain of thought is an observable trace, not direct proof of the model's internal causal mechanism. CoT supervision may help for several competing reasons.

The proposed controlled comparison includes answer-only, knowledge-matched, single-CoT, shuffled-CoT, flat multi-CoT, structured channel and structured channel with counterexamples and switching supervision. Match data, compute, path coverage and relation information where possible. Compare G4 and G5 with relation-matched and format controls to isolate the potential effect of channel organization.

![Active channel distillation](figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

Begin with a symbolic oracle and held-out valid paths before training a small model. Separate behavioral evidence, representational evidence and causal evidence. These figures describe research proposals, not established internal LLM mechanisms or measured distillation gains.

## 9. Path F — Discrete and continuous perspectives

Read [TCI-011](papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

![Discrete–continuous perspectives](figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

A discrete set of passages may support a continuous region; that region may be indexed by discrete blocks; unresolved blocks may return to continuous native evaluation. These transformations illustrate complementary perspectives of a shared structural object, not universal mathematical equivalence. Preserve identity, assumptions, provenance, approximation bounds and task-relevant semantics. Investigate whether choosing the transformation itself can become a learned method.

## 10. Four validation gates

| Gate | Scope | Main hypotheses | Exit evidence |
|---|---|---|---|
| I | Computing foundation | H-01–03 | Correctness, reproducibility, measured resource costs |
| II | Channel intelligence | H-04–06 | Qualified multi-view decisions, transitions and reversible evolution |
| III | Method intelligence and applications | H-07, H-10; further H-02 | Comparative transfer, integration and transformation results |
| IV | Intelligence development | H-08–09; further H-10 | Controlled behavioral studies, then representational and causal tests |

These gates are proposed milestones, not completed certifications. They need not be pursued by the same team or on a single schedule. Gate IV hypotheses are not prerequisites for the independent usefulness of Gate I.

## 11. Path G — Review the science before extending it

The six research documents have distinct roles:

| Document | Purpose |
|---|---|
| [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md) | Eight research claims and their evidence boundaries |
| [Testable hypotheses](research/TESTABLE-HYPOTHESES.md) | Ten falsifiable research hypotheses |
| [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md) | Open questions and candidate research relays |
| [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md) | Implementation and validation gates |
| [Baselines and related work](research/BASELINES-AND-RELATED-WORK.md) | Established methods and comparative baselines |
| [Structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) | Claim identities, dependencies, evidence and evolution |

Do not treat a specification, conceptual figure, analytical fixture and replicated empirical result as interchangeable evidence. Record negative results, unsupported cases and unresolved judgments. Established geometry, indexing, planning and learning algorithms are inherited foundations; the comparative benefit of their proposed TCI organization remains an empirical question.

## 12. Contribute a small independent relay

A useful contribution need not implement the whole architecture. It may supply a counterexample, an alternative plugin, an alignment fixture, a benchmark, a domain adapter, a literature correction or a reproducible negative result.

A minimal relay record should identify:

- The target claim, hypothesis, specification or residual.
- The native evidence and assumptions.
- The proposed method or change, including its capability boundary.
- The baseline, oracle and evaluation protocol.
- The result, execution status, limitations and reproduction instructions.
- The next unresolved question.

See [RELAY-INVITATION.md](RELAY-INVITATION.md), [relay/README.md](relay/README.md) and [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md). Candidate relay identifiers are planning references, not evidence that corresponding implementation directories already exist.

## 13. Common interpretation errors

| Do not infer | Instead |
|---|---|
| Matching sample indices imply aligned sections | Declare and validate a common coordinate |
| Inside a channel means a correct or safe action | Qualify domain constraints and authorization separately |
| Outside a channel means invalid experience | Investigate novelty, alignment and model limitations |
| Geometric overlap permits switching | Require independently qualified transitions |
| Residual magnitude equals confidence | Calibrate confidence independently |
| A hash lookup is always constant time end-to-end | Include addressing, memory and boundary fallback costs |
| More CoT supervision proves an internal channel mechanism | Test competing explanations and causal evidence |
| A unified perspective implies lossless conversion | Record transformation assumptions and information loss |

## 14. Where to go next

For a first engineering session, choose Path A and reproduce a small fixture. For a first research session, select one hypothesis and specify its strongest competing explanation. For a first application session, choose one domain adapter and preserve its native evidence semantics.

Use [GLOSSARY.md](GLOSSARY.md) for terminology, [FIGURE-INDEX.md](FIGURE-INDEX.md) for illustrations, [CHANGELOG.md](CHANGELOG.md) for release history and [CITATION.cff](CITATION.cff) for citation metadata. Consult [LICENSE](LICENSE) for reuse terms. No DOI is asserted here before registration.

---

**Start with a small qualified computation. Let its residuals identify the next intelligence to grow.**
