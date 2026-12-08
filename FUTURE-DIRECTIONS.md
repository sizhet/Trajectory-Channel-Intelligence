# Future Directions

## Trajectory Channel Intelligence (TCI)

*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Version:** v0.1.0 — Research outlook, not an implementation or validation report.

[README](README.md) · [Start Here](START-HERE.md) · [Contents](CONTENTS.md) · [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md)

## 1. From a computing primitive to a research program

TCI begins with a small question: given a family of historical trajectories, how can a cross-section of that family be constructed and queried at a corresponding position? The proposed answer combines CCC-based representation, alignment, open construction plugins, conservative spatial indexing and native evaluation.

The broader question is whether trajectory channels can become reusable intelligence objects: objects that can be localized, selected, compared, transformed, qualified and incrementally evolved. A further question is whether the methods responsible for these operations can themselves become objects of learning.

![TCI overview](figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

This outlook separates three kinds of work: established computational foundations to inherit, engineering architectures to implement and compare, and scientific hypotheses to test. None of the proposed future capabilities should be inferred merely from the existence of a specification or conceptual figure.

## 2. Research horizons

| Horizon | Main direction | Independent deliverable | Gate |
|---|---|---|---|
| A | Qualified computing primitives | Reproducible alignment, geometry and index library | I |
| B | Channel intelligence | Typed graph, selection and reversible evolution | II |
| C | Growing method intelligence | Qualified method registry and transfer experiments | III |
| D | AI-native process systems | Shared core with independent domain adapters | III |
| E | Intelligence development | Controlled logical-channel distillation experiments | IV |

Discrete–continuous perspective transformation cuts across all five horizons. The horizons are research dependencies, not calendar commitments. Gate IV can begin with independent symbolic experiments before the full engineering stack is complete.

## 3. Direction FD-01 — Generalized trajectory and cross-section computing

A trajectory is an ordered sequence of CCC occurrences. A channel organizes related trajectories under explicit correspondence, perspective and evidence semantics. The future objective is to preserve native domain meaning while making shared operations reusable.

Research should investigate partial and many-to-one correspondence, irregular sampling, repeated visits, missing observations, uncertain positions, non-Euclidean metrics and changing reference trajectories. Alignment by time, event, progress or spatial intersection must remain distinguishable. A shared index alone does not establish meaningful correspondence.

The initial plugin family should retain Algorithm 11 (centroid-radius), Algorithm 12 (passage union) and Algorithm 13 (convex construction). Direct convex hull evaluation and generated interior passage approximations should be compared under explicit approximation bounds. Generated passages must never silently become historical observations.

Future plugins may include anisotropic neighborhoods, density level sets, nonconvex region models and probabilistic envelopes. Each must declare its assumptions, output semantics, numerical limitations and evidence requirements. A probability threshold is not automatically equivalent to geometric membership.

**First experiment:** compare plugins on disconnected, convex, noisy and sparsely sampled synthetic families using independent membership oracles and held-out evidence. Measure false acceptance, false rejection, build cost, query cost and sensitivity to alignment.

**Traceability:** RC-01, RC-02; H-01, H-02; RP-001, RP-002. See [alignment](papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md) and [plugin contract](specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md).

## 4. Direction FD-02 — Adaptive hybrid computation

![Hybrid qualification](figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

The Variable-size Block Index provides a concrete interface between continuous geometry and discrete addressing. A block may be certified INSIDE, OUTSIDE or UNRESOLVED. Unresolved blocks require refinement or native evaluation; an absent index entry is not a negative membership certificate.

Future work should compare hierarchical traversal, multi-level hashing, direct finest-cell directories and conventional spatial indexes. The cost of obtaining a key, memory growth, update invalidation and boundary fallback must be included in comparisons. Expected constant-time dictionary lookup does not establish constant-time end-to-end evaluation for every variable-size index.

A promising extension is a learned refinement policy that allocates computation to regions where residuals, uncertainty or workload justify it. Such a policy must not weaken conservative certification. A safe fallback must remain available when the learned policy encounters unfamiliar geometry.

**First experiment:** extend [EX-005](examples/EX-005-Variable-size-Block-Index-Lab.md) with measured latency, memory, construction and update costs across different query distributions and dimensions. Compare matched correctness against strong conventional baselines. The existing limited fixture is not evidence of universal speedup.

**Traceability:** RC-03; H-03, H-10; RP-003, RP-008.

## 5. Direction FD-03 — Multi-granularity and multi-perspective intelligence

![Multiple perspectives](figures/Fig-006-Multi-Granularity-and-Multi-Perspective-Channels.png)

A channel can have multiple representations: temporal, spatial, event-based, metric or domain-specific. Granularity can range from whole-process summaries to local CCC occurrences. These representations should share traceable identities without assuming that their distances, boundaries or qualification semantics are interchangeable.

Future research should investigate perspective discovery, cross-plane correspondence, coarse-to-fine localization, conflict resolution and perspective retirement. A perspective should be retained because it provides qualified information or computational benefit, not merely because it adds another view.

Differential trees offer a candidate organization for local refinement. Multi-plane organization may permit weak evidence to accumulate across views while preserving the origin of each contribution. Correlated evidence must not be counted as independent confirmation.

**First experiment:** construct tasks in which a single perspective is insufficient, compare qualified multi-perspective evaluation with single-view and conventional fusion baselines, and include tasks where additional perspectives are redundant or misleading.

**Traceability:** RC-01, RC-04; H-04; RP-004. See [TCI-006](papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md).

## 6. Direction FD-04 — Channel graphs and active process intelligence

![Channel graph](figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

Channel intelligence extends beyond passive membership. A process system may need to choose a channel, identify a feasible transition, prepare missing conditions, or defer a decision when evidence is insufficient.

The proposed typed graph distinguishes similarity, overlap, correspondence, refinement, lineage, dependency and transition. Only independently qualified transition edges may support executable transition proposals. Geometric overlap is not proof of reachability. Path qualification must account for accumulated resources, state changes, constraints and context, not merely the validity of individual edges.

Two-Ways CCC provides a research direction for forward exploration of candidate consequences and reverse localization of prerequisites for a desired outcome. Reverse reasoning is a search for conditions, not an assumed inverse of a process.

Future work should investigate active observation, conditional planning, switching costs, competing objectives, dynamic dependencies and bounded search. An unresolved search must remain distinguishable from a proven infeasible target. External execution authorization is separate from computational qualification.

**First experiment:** compare typed, state-aware channel graphs with conventional constrained planning and unqualified graph reachability on reproducible process fixtures. Measure feasible-path discovery, invalid proposals, resource use and abstention quality.

**Traceability:** RC-04; H-06; RP-005. See [EXT-001](extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md) and [SPEC-006](specs/SPEC-006-Channel-Graph-and-Switching-Interface.md).

## 7. Direction FD-05 — Residual-driven structural evolution

![Channel evolution](figures/Fig-008-Residual-Driven-Channel-Evolution.png)

A residual can reveal a geometric discrepancy, alignment error, domain conflict, invalid transition, changed context, numerical failure or limitation of the selected method. It is not automatically a reason to enlarge a channel and is not a calibrated confidence score.

The research objective is to localize the residual before selecting a structural delta. Candidate operations include repair, refinement, coarsening, expansion, contraction, splitting, contextual forking, merging, perspective replacement, method replacement, retirement and no change.

CDE provides a candidate governance model: stage isolated deltas, qualify them against independent evidence and hard constraints, publish versioned snapshots atomically and preserve lineage. Rollback restores a qualified computational configuration through a new version; it does not undo external actions or erase historical evidence.

Future research should investigate persistent versus transient residuals, branch routing, dependency invalidation, change detection, forgetting, long-tail preservation and the cost of maintaining alternative structures. Branch proliferation is itself a residual requiring investigation.

**First experiment:** compare unconditional expansion, periodic rebuilding, local repair and contextual branching on controlled drift and counterexample streams. Track historical regression, new-context accuracy, complexity and update cost. Reserve independent evidence for candidate selection and final qualification.

**Traceability:** RC-05; H-05; RP-006. See [EXT-002](extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md) and [SPEC-007](specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md).

## 8. Direction FD-06 — Channels for growing method intelligence

![Growing method intelligence](figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

There are two complementary research directions: learning methods that construct and operate on channels, and using channels to organize families of problem-solving methods.

A method episode can record a problem state, calling path, intermediate observations, transformations, decisions, constraints, outcomes and evidence. Related episodes may form a method channel. Such organization could support localization of reusable method fragments, alternative paths, capability boundaries and conditions for transfer.

Three learning levels should remain distinct:

- Experience learning changes the represented experiences or channel structure.
- Method learning changes the selection, construction, composition or transfer of methods.
- Meta-method learning changes how candidate methods are discovered and qualified.

A registry should record method identity, version, input/output contract, applicability, resources, side effects, evidence and known failures. An LLM may propose candidate methods, but a plausible proposal does not establish a qualified method.

Future work should explore active imitation, counterexample-driven localization, method composition, negative transfer and method-channel branching. The system should be able to preserve a specialized method rather than forcing every method into a universal representation.

**First experiment:** compare fixed selection, conventional algorithm selection, flat episode retrieval and structured method-channel retrieval using matched evidence and held-out tasks. Evaluate transfer success, failure detection, adaptation cost and reproducibility.

**Traceability:** RC-02, RC-06; H-02, H-10; RP-007. See [EXT-003](extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md) and [SPEC-008](specs/SPEC-008-Method-Selection-and-Learning-Interface.md).

## 9. Direction FD-07 — Inheritance-based migration to AI-native architecture

![Architectural migration](figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

Existing professional software contains valuable algorithms, domain constraints, numerical expertise, workflow knowledge and operational experience. TCI proposes inheritance-based migration rather than wholesale replacement. Many existing systems are already modular, adaptive and capable of automated search; they are serious comparison baselines.

A candidate migration sequence is:

1. Encapsulate existing algorithms with explicit capability and evidence contracts.
2. Align structural identities and process representations without discarding native semantics.
3. Introduce AI-assisted orchestration of qualified methods and workflows.
4. Investigate residual-driven method discovery, transfer and evolution.

The proposed structural process intermediate representation must preserve time, subjects, causality where supported, state transitions, constraints, goals and provenance. It should be treated as a research hypothesis rather than a universal interchange standard.

Software access, licensing, observability, integration cost and security constrain migration. A black-box tool may expose a useful contract without revealing its internal methods. Method extraction must respect permissions and intellectual property.

**First experiment:** implement the same bounded workflow using conventional modular software, workflow orchestration and a TCI-based adapter. Compare correctness, integration effort, maintenance, change cost and operational reliability at matched capability.

**Traceability:** RC-07; H-07; RP-009. See [EXT-004](extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md).

## 10. Direction FD-08 — Two cross-domain graduation projects

The Market Informetrics (MI-SESI) and AI Geometrics (RDI) projects provide candidate testbeds for shared TCI primitives. They should retain independent domain qualification and should not be treated as interchangeable merely because both contain trajectories.

| Shared primitive | Market Informetrics | AI Geometrics |
|---|---|---|
| CCC sequence | Time-indexed market events | Spatial and historical observation events |
| Alignment | Event or process progress | Spatial, geological or exploration context |
| Channel | Candidate pattern family | Candidate experience or observation family |
| Residual | Pattern failure or regime change | Evidence conflict or missing observation |
| Reverse localization | Conditions for a candidate scenario | Evidence needed to distinguish hypotheses |
| Domain qualification | Leakage-aware out-of-sample evaluation, costs and risk | Geological constraints, sampling quality and independent observations |

The first joint milestone should be a small shared library with two independent adapters and reproducible synthetic fixtures. Subsequent studies should use appropriately authorized domain data. Market evaluation must account for temporal leakage, transaction costs and changing conditions; geological evaluation must account for spatial dependence, sampling bias and uncertainty. Neither a channel membership result nor a model proposal constitutes investment advice or a confirmed geological discovery.

The engineering question is whether shared computation reduces duplicated implementation and maintenance without weakening domain-specific correctness. Negative transfer and adapter complexity must be measured, not hidden.

**Traceability:** RC-07; H-01, H-07; RP-009. See [TCI-012](papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md) and [EX-009](examples/EX-009-Cross-Domain-Method-Selection-Lab.md).

## 11. Direction FD-09 — Implicit logical trajectory channels in LLMs

![Logical channel hypothesis](figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

Language records not only facts but also families of human problem-solving paths. Large-scale language learning may therefore develop functional capabilities resembling implicit logical trajectory channel intelligence. This is a hypothesis, not an established description of transformer internals.

A useful research hierarchy distinguishes knowledge, individual logical trajectories, families of logical trajectories, relationships among families, methods for using those families, and methods for learning such methods. CoT generation alone does not establish method learning.

Language Scaling can be investigated through knowledge coverage, trajectory diversity, channel coverage, resolution, connectivity, boundary evidence and transfer. These are proposed explanatory dimensions, not replacements for established empirical scaling laws.

Competing explanations include additional knowledge supervision, token-level pattern learning, memorization, formatting effects and general optimization improvements. Behavioral success must be distinguished from internal representational evidence and causal evidence. Hidden-state clustering alone does not establish a causal channel mechanism.

**First experiment:** test generalization to unseen valid logical paths, invalid-path detection, intermediate perturbations and cross-task transfer using controlled symbolic problems. Follow with open-weight representation studies and causal interventions only when justified by behavioral evidence.

**Traceability:** RC-08; H-08; RP-010, RP-012. See [EXT-005](extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md).

## 12. Direction FD-10 — Active trajectory channel distillation

![Active distillation](figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

Distillation offers an experimental route to investigate whether explicit organization of logical path families provides benefits beyond individual rationales. The key question is not whether CoT can help, but whether channel structure has an independently measurable contribution.

| Group | Proposed supervision |
|---|---|
| G0 | Question and answer |
| G1 | Answer plus relevant knowledge |
| G2 | Single ordered CoT |
| G3 | Shuffled CoT control |
| G4 | Multiple valid CoTs, flat organization |
| G5 | Explicitly structured logical channel |
| G6 | Structured channel plus counterexamples and switching conditions |

G4 versus G5 is central. Match knowledge, valid paths, token and compute budgets, and include relation-matched flat and formatting controls. G6 introduces additional information and therefore requires separate ablations. Compare multiple seeds and independent held-out path families.

Active experiments may vary path density, diversity, coverage, resolution, connectivity and boundary evidence. Transfer is an evaluation target as well as a possible intervention dimension when the training task mix is controlled. Measure unseen-path generation, validity, repair, switching and cross-domain generalization, not answer accuracy alone.

A teacher LLM may propose candidate paths; an independent symbolic or domain oracle should qualify them. SI may organize those paths and expose missing coverage. A student model may receive the resulting supervision through controlled training. External organization or prompting does not automatically modify model parameters.

**First experiment:** use the symbolic fixture in [EX-010](examples/EX-010-Active-Logical-Channel-Distillation-Lab.md) to verify equivalent information across representations before undertaking small-model training. No training benefit is asserted by this roadmap.

**Traceability:** RC-08; H-09; RP-011, RP-012. See [EXT-006](extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

## 13. Direction FD-11 — Discrete–continuous perspective intelligence

![Discrete and continuous perspectives](figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

Discrete and continuous computation already interact in numerical analysis, computational geometry, hybrid systems, adaptive meshes and abstract interpretation. TCI investigates whether their selection and transformation can become explicit objects of method learning around shared structural identities.

A representative cycle is discrete CCC occurrences, continuous cross-section construction, discrete block indexing, native continuous boundary evaluation and discrete residual-driven structural updates. This is a computational cooperation pattern, not a claim that discrete and continuous mathematics are universally equivalent.

Future research should distinguish discrete-to-continuous, continuous-to-discrete, within-perspective and hybrid-to-hybrid transformations. Each transformation should declare information loss, approximation bounds where available, domain invariants, reversibility limits and evidence requirements. Embedding distance does not automatically preserve logical validity; confidence is not truth.

**First experiment:** compare fixed transformations, conventional adaptive methods, manually designed hybrid policies and learned policies under matched correctness and resource constraints. Include discontinuities, sparse observations and out-of-distribution inputs. Preserve a conservative fallback when transformation quality is unresolved.

**Traceability:** RC-01, RC-03, RC-06; H-10; RP-008. See [TCI-011](papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 14. Direction FD-12 — Growing scientific intelligence and collective learning

The research program itself can be organized as versioned claims, hypotheses, evidence, residuals and independent relays. A new counterexample may narrow a claim, expose a missing assumption or motivate a competing method. It should not disappear when the claim is revised.

Forward research queries can locate evidence and capability boundaries for a claim. Reverse research queries can identify missing experiments and conditions needed for a desired qualification. This is a proposed application of Two-Ways CCC to research governance, not a substitute for independent scientific judgment.

Future work should investigate machine-readable claim registries, reproducible experiment manifests, provenance, typed dependencies and independent replication. Automated tools may assist literature discovery and consistency checking, but should not fabricate references or promote unverified claims.

**First experiment:** independently reproduce a small computational fixture, register both agreement and disagreement, and test whether the registry preserves evidence and version lineage through a claim revision.

**Traceability:** RP-013; cross-cutting across RC-01–RC-08. See [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) and [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md).

## 15. Research direction and hypothesis matrix

| Direction | Hypotheses | Candidate relay |
|---|---|---|
| FD-01 | H-01, H-02 | RP-001, RP-002 |
| FD-02 | H-03, H-10 | RP-003, RP-008 |
| FD-03 | H-04 | RP-004 |
| FD-04 | H-06 | RP-005 |
| FD-05 | H-05 | RP-006 |
| FD-06 | H-02, H-10 | RP-007 |
| FD-07 | H-07 | RP-009 |
| FD-08 | H-01, H-07 | RP-009 |
| FD-09 | H-08 | RP-010, RP-012 |
| FD-10 | H-09 | RP-011, RP-012 |
| FD-11 | H-10 | RP-008 |
| FD-12 | Cross-cutting | RP-013 |

FD identifiers are navigation labels introduced in this outlook. They do not replace the established RC, H, OR or RP identifiers. Candidate RP entries do not imply that corresponding relay directories have been created.

## 16. Resource discipline and implementation priorities

The smallest useful implementation should remain independent of LLMs, autonomous method learning and production domain integration. Prioritize deterministic fixtures, independent oracles, versioned contracts and measured computational costs. Introduce advanced capabilities only when their prerequisites and qualification methods are available.

A small team can contribute by making a research problem precise, publishing a reproducible fixture or identifying a capability boundary. It need not implement every future direction. Independent research groups may investigate later horizons in parallel, provided they state which assumptions and dependencies they use.

A failed experiment can be a valuable result. A research direction may be retained, narrowed, branched, deferred or retired. The decision should depend on evidence and opportunity cost rather than the ambition of the architecture.

## 17. Evidence and release discipline

For each future study, record the claim version, hypothesis, baseline, data provenance, independent oracle, configuration, resource budget, evaluation endpoints, uncertainty, failure conditions and replication status. Pre-register meaningful effect thresholds before confirmatory evaluation. Report negative results and distinguish exploratory tuning from held-out qualification.

Conceptual diagrams in this document express intended relationships, not measured outcomes. The v0.1.0 program does not establish general superiority over existing geometry, indexing, planning, software architecture or LLM learning methods. No new experiments are reported here. A systematic literature review, independent replication and assembled-repository link and figure review remain future tasks.

For implementation priorities consult the [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md). For precise experiments consult [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md). For contribution boundaries consult [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) and [Relay Invitation](RELAY-INVITATION.md).

## 18. Closing perspective

A trajectory records a path. A channel organizes a family of paths. A qualified channel graph makes relationships and candidate transitions explicit. Method intelligence investigates how the methods that construct, select and transform those channels can themselves grow.

The long-term opportunity is not to replace mature computational disciplines with a new vocabulary, but to investigate whether their qualified organization and cooperation can support reusable, evolving intelligence across domains.

**Build the smallest qualified computation first. Preserve the residuals. Let independent evidence determine the next intelligence to grow.**
