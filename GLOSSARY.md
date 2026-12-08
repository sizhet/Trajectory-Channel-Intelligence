# TCI Glossary

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*  
Version: v0.1.0 | Specification-first terminology reference

## 1. Purpose and interpretation

This glossary defines the local usage of terms in TCI. It is a semantic navigation aid, not a replacement for the normative contracts in `specs/`. Established mathematical terms retain their ordinary meanings. Proposed SI constructs and hypotheses are identified as such; naming a construct does not establish its empirical validity.

Read [README](README.md), [START-HERE](START-HERE.md), and [CONTENTS](CONTENTS.md) for architectural context and navigation. The proposed terminology inherits CCC, UTN, Two-Ways CCC, differential trees and CDE from the wider Structural Intelligence research program rather than redefining their upstream semantics.

## 2. Structural representation and trajectory organization

| Term | Definition and boundary |
|---|---|
| CCC | An inherited SI structural expression used here to represent an addressable object with position and other relevant components. The local trajectory projection does not exhaust the upstream CCC semantics. |
| CCC component | A constituent of a CCC expression, such as a position, event, constraint, context or evidence reference. Components need not all be numerical. |
| UTN | Universal Type and Name: the inherited SI approach to identifying and organizing typed objects. TCI proposes compatible identifiers, not a completed universal naming registry. |
| Structural object | An identifiable object whose components, relations, context and evidence can be addressed and interpreted. |
| Native evidence | Source observations or records retained with provenance and original semantics, before task-specific projection or abstraction. |
| Position | A coordinate in a declared space and perspective. A position may be physical or encoded; numerical proximity alone does not establish semantic equivalence. |
| Metric space | A set equipped with a distance satisfying the metric axioms. A similarity score or arbitrary embedding dissimilarity is not necessarily a metric. |
| Euclidean space | A coordinate space with the ordinary Euclidean distance; one supported setting for initial TCI geometric computation. |
| Trajectory | An ordered sequence of CCC occurrences, possibly accompanied by an interpolation or transition model. Ordering and repeated occurrences are retained. |
| Trajectory occurrence | A particular visit or state occurrence on a trajectory, distinct from the identity of its underlying object or coordinate. |
| Trajectory channel | An organized family of related trajectories under declared context, perspective, alignment and construction semantics. It need not be a single connected geometric tube. |
| Channel instance | A versioned realization of a channel, including its evidence, section models, applicable configuration and lineage. |
| Channel coordinate | A common parameter used to identify comparable locations along trajectories, such as time, arc length, progress or event stage. |
| Reference trajectory | A selected path used to define a coordinate or section frame. Its choice is a modeling decision rather than an intrinsic property of every trajectory family. |
| Trajectory alignment | Establishment of partial correspondences between native trajectory occurrences and a common channel coordinate. |
| Cross-section | A local channel region at a declared coordinate or section frame, constructed by a specified method. A geometric hyperplane is one possible frame, not the only definition. |
| Cross-section extraction | Obtaining passage occurrences from trajectories using a declared alignment and section rule. Distinct visits must not be collapsed merely because their positions coincide. |
| Passage | A trajectory occurrence associated with a section, including position and provenance. |
| Observed passage | A passage directly supported by a native observation. |
| Derived passage | A passage computed from evidence, for example by interpolation between recorded samples. Its derivation and assumptions remain explicit. |
| Generated passage | A hypothetical or synthetic passage introduced by a construction or proposal method. It must not be relabeled as historical observation. |
| Qualified passage | A passage admitted for a specified claim or use by an explicit qualification policy. Qualification is independent of evidence origin. |
| Alignment ambiguity | Multiple plausible correspondences or crossings for which the available evidence does not establish a unique interpretation. |
| Interpolation | A declared method for estimating intermediate positions or states. It introduces assumptions and does not create new observations. |
| Continuous containment | Membership of an entire continuous trajectory segment in an admissible region. Membership at finitely many sampled sections does not establish it without additional bounds or assumptions. |

Primary references: [TCI-002](papers/TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md), [TCI-003](papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md), [SPEC-001](specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md), [SPEC-002](specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md).

![CCC trajectory and channel representation](figures/Fig-002-CCC-Trajectory-and-Channel-Representation.png)

## 3. Cross-section computation and indexing

| Term | Definition and boundary |
|---|---|
| TCC | Trajectory Channel Cross-section Computation: the foundational construction and membership-evaluation primitive within TCI. |
| Cross-section plugin | A replaceable method implementing declared construction and evaluation contracts, optionally supporting update, certification and explanation. |
| Algorithm 11 | Centroid-radius construction: center is the mean of passage positions, radius is the maximum distance from that center plus a nonnegative extension. |
| Algorithm 12 | Passage-union construction: the union of local influence regions around admitted passages. |
| Algorithm 13A | Direct convex construction: the convex hull of passage positions, optionally extended by a Minkowski sum with a ball. |
| Algorithm 13B | Convex-region approximation using generated interior passages and passage-union computation. Coverage and approximation error must be assessed. |
| Algorithm 14+ | Open extension point for additional cross-section algorithms; not a particular implemented algorithm. |
| Centroid | Arithmetic mean of a finite set or multiset of positions under the declared weighting convention. |
| Influence radius | Local geometric extent assigned to a passage. It is a model parameter, not automatically a statistical confidence interval. |
| Convex hull | The smallest convex set containing the input positions. Its interior may include unobserved or inadmissible states. |
| Minkowski extension | Set addition of a region and an extension set; a ball extension is one way to express geometric tolerance. |
| Passage union | Boolean union of local regions. It may preserve disconnected components and nonconvex structure depending on sampling and radius. |
| Native evaluation | Evaluation against the declared region model without relying solely on an approximate index. Numerical implementation still requires an error policy. |
| Variable-size Block Index | An adaptive spatial organization using blocks of different sizes to support local membership decisions and refinement. |
| Differential tree | An inherited SI hierarchical organization supporting localization and variable granularity of differences. A spatial subdivision tree is one possible realization, not its complete definition. |
| Block certificate | Evidence that a block is entirely inside or entirely outside a region under a particular model version and numerical policy. |
| INSIDE | A certified block wholly contained in the region. |
| OUTSIDE | A certified block disjoint from the region. |
| UNRESOLVED | A block for which neither certificate has been established. It is not a negative membership result. |
| Boundary fallback | Native evaluation or further subdivision when a block certificate is insufficient. |
| Hybrid qualification | Combining discrete indexing with native geometric evaluation while preserving declared membership semantics. |
| Direct directory | A mapping from finest-resolution cell addresses to adaptive leaf records. Expected constant-time hash lookup may trade memory for query cost. |
| Break-even query volume | The workload size at which index construction and maintenance costs are offset by query savings, under measured workload assumptions. |

For passage positions $p_j$, Algorithm 11 uses $c=\frac{1}{m}\sum_j p_j$ and $R=\max_j\|p_j-c\|+s$. Algorithm 12 uses $S=\bigcup_j B(p_j,r_j)$. Algorithm 13A uses $S=\operatorname{conv}(P)\oplus B(0,s)$. These are established geometric operations organized under proposed TCI contracts, not claims of new mathematical discoveries. Empty input, invalid radii, dimensional mismatch and numerical uncertainty require explicit handling.

![Cross-section algorithms](figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

Primary references: [TCI-004](papers/TCI-004-Open-Cross-section-Computation-Algorithms.md), [TCI-005](papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md), [SPEC-003](specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md), [SPEC-004](specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md).

## 4. Perspective, localization and qualification

| Term | Definition and boundary |
|---|---|
| Perspective | A declared view of a structural object, including relevant representation, metric, context, constraints and purpose. |
| Granularity | Resolution or level of detail at which an object is represented or evaluated. |
| Multi-granularity | Organization of related representations at multiple resolutions, with explicit refinement and abstraction relations. |
| Multi-perspective | Organization of complementary views of shared objects. Different views may disagree or omit different information. |
| Multi-plane organization | An inherited SI research direction organizing related objects across multiple structural planes, with explicit correspondence and evidence. |
| Localization | Identifying candidate objects, channels, sections or methods relevant to a query. It does not by itself establish qualification. |
| Two-phase localization | Coarse candidate retrieval followed by finer evaluation using relevant native evidence and constraints. |
| Membership | A geometric or otherwise explicitly defined set-membership judgment. |
| Qualification | Evaluation of a specific claim against declared evidence, constraints and acceptance criteria. |
| Domain qualification | Evaluation of domain-specific validity, distinct from geometric membership. |
| Execution authorization | Permission to execute an action under applicable policy, authority and safety constraints. |
| Outcome observation | Evidence of what occurred after an action or decision, distinct from its predicted result. |
| Indeterminate | A judgment for which available evidence or computation does not establish acceptance or rejection. |
| Abstention | Explicit decision not to select or assert a result when required qualification is unavailable. |
| Residual | A discrepancy, conflict, insufficiency or unexplained difference relative to a declared model, expectation or requirement. |
| Geometric residual | A model-specific numerical discrepancy, such as distance to a center minus radius. It is not necessarily the exact signed distance to the region boundary. |
| Confidence | A separately defined assessment of support or uncertainty; probabilistic interpretations require calibration. |
| False acceptance | Acceptance of a case that the independent reference judgment rejects. |
| False rejection | Rejection of a case that the independent reference judgment accepts. |
| Independent oracle | A reference procedure or adjudication independent enough to detect errors in the method under test. |
| Capability boundary | Conditions, assumptions, resource limits and known failure modes under which a method's claims are applicable. |

A valid geometric result is not automatically a valid decision. Missing evidence, an unresolved index block and an explicit negative judgment must remain distinguishable. Residual magnitude must not be interpreted as confidence without an independently justified mapping.

Primary references: [TCI-006](papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md), [SPEC-005](specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md).

## 5. Channel graph and process intelligence

| Term | Definition and boundary |
|---|---|
| Channel graph | A typed, versioned graph organizing channels and their relations, including candidate transitions. |
| Similarity edge | A relation expressing similarity under a declared measure. |
| Overlap edge | A relation expressing intersection of regions or shared coverage. |
| Correspondence edge | A relation aligning objects or occurrences across representations or contexts. |
| Refinement edge | A relation connecting coarse and finer representations. |
| Lineage edge | A relation recording derivation or evolution history. |
| Dependency edge | A relation recording reliance on another object, method or condition. |
| Transition edge | A directed candidate state or channel change with guards, effects and qualification requirements. Only independently qualified transitions may be considered for authorized execution. |
| Channel selection | Choosing among candidate channels according to goals, evidence, constraints and costs, with abstention permitted. |
| Channel switching | Moving between channels through an applicable, qualified transition. Geometric overlap alone is insufficient. |
| Guard | A predicate or condition that must hold for a transition to be applicable. |
| Path qualification | Evaluating a sequence of transitions with accumulated state, resources and constraints. Individual edge qualification does not necessarily establish whole-path feasibility. |
| Two-Ways CCC | Inherited SI forward and reverse structural computation. Here, forward computation explores candidate consequences; reverse computation identifies candidate requirements for a desired claim or state. Reverse computation is not assumed to be a unique mathematical inverse. |
| Active process preparation | Identifying missing observations, prerequisites or resources needed to make a candidate transition qualifiable. |
| Search budget | A bound on computation or exploration. Exhausting it does not prove that no feasible path exists. |
| Subject intervention | An action by a relevant subject that may change the observed process or its conditions. Causal attribution requires evidence beyond trajectory association. |

![Channel graph intelligence](figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

Primary references: [TCI-007](papers/TCI-007-Channel-Localization-Selection-and-Switching.md), [TCI-009](papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md), [SPEC-006](specs/SPEC-006-Channel-Graph-and-Switching-Interface.md), [EXT-001](extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md).

## 6. Evolution and growing method intelligence

| Term | Definition and boundary |
|---|---|
| CDE | Constrained Delta Evolution: inherited SI organization of proposed changes, isolated evaluation, qualification and versioned integration. |
| Delta | An explicit candidate change to a declared base version. A residual may motivate a delta but is not itself a delta. |
| Residual localization | Identifying the object, assumption, representation, method or evidence responsible for a discrepancy before choosing a repair. |
| Expansion / contraction | Increasing / decreasing the represented region under declared semantics. Neither operation is automatically justified by new evidence. |
| Refinement / coarsening | Increasing / decreasing representational resolution while evaluating preservation of required semantics. |
| Split | Dividing an existing channel into separately organized components. |
| Fork | Creating a distinct candidate branch, potentially with different context, perspective or method, while preserving lineage. |
| Merge | Combining compatible objects after checking semantic, evidence and qualification requirements. |
| No change | An explicit permissible evolution decision when proposed changes are unnecessary or insufficiently supported. |
| Snapshot | A consistent versioned set of object references and associated evidence, methods and qualification records. |
| Rollback | Publishing a new snapshot restoring selected historical references subject to current requirements. It does not erase evidence or reverse external actions. |
| Requalification | Re-evaluating a claim or object after relevant evidence, context, configuration or dependencies change. |
| Experience learning | Growth or revision of represented observations, channels and qualified experience. |
| Method | A reusable procedure with declared inputs, outputs, applicability, costs, evidence and limitations. |
| Method registry | A versioned organization of methods and their capability boundaries, evidence and lineage. |
| Method selection | Choosing an applicable method for a task; selection may initially be manual or rule-based. |
| Method trajectory | An ordered sequence of method-related operations or decisions in a problem-solving episode. |
| Method channel | A family of related method trajectories organized by relevant structure and context. |
| Method learning | Acquisition or revision of reusable methods, including their applicability and qualification; more than accumulating successful outputs. |
| Growing Method Intelligence | Proposed SI capability to discover, select, compose, qualify, transfer and evolve methods under evidence constraints. |
| Meta-method | A method operating on methods, such as a procedure for selecting or repairing a method. |
| Active imitation | Controlled elicitation and reproduction of candidate behavior or methods, followed by independent qualification. |
| Method transfer | Applying or adapting a method in a new context; source qualification does not automatically transfer. |
| Negative transfer | Degradation caused by transferring a method or representation outside its useful capability boundary. |

![Residual-driven channel evolution](figures/Fig-008-Residual-Driven-Channel-Evolution.png)

Primary references: [TCI-008](papers/TCI-008-Residual-Driven-Channel-Evolution.md), [TCI-010](papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md), [SPEC-007](specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md), [SPEC-008](specs/SPEC-008-Method-Selection-and-Learning-Interface.md).

## 7. Discrete–continuous perspective transformation

| Term | Definition and boundary |
|---|---|
| Discrete representation | Representation using distinguishable states, symbols, cells, nodes or relations. |
| Continuous representation | Representation using continuous coordinates, fields, functions or regions. |
| Hybrid computation | Coordinated use of discrete and continuous operations under explicit interfaces and semantics. |
| Perspective transformation | Mapping between representations or views for a declared task, with preservation requirements and possible information loss. |
| Discrete–Continuous Perspective Unification | TCI research direction treating discrete and continuous representations as potentially complementary perspectives of shared structural objects. It does not assert universal mathematical equivalence or lossless conversion. |
| Quantization | Mapping values into discrete bins or representatives, potentially introducing error. |
| Embedding | Mapping objects into a representation space, potentially distorting distances or relations. |
| Conservative abstraction | An abstraction preserving specified one-sided guarantees, such as an outer approximation containing all admissible states. |
| Inner / outer approximation | A subset / superset of a target region, under declared semantics. |
| Transformation residual | Discrepancy or lost information introduced by a transformation, measured relative to the intended preservation contract. |
| Perspective Switching Intelligence | Proposed ability to select and qualify useful representations or transformations according to task, evidence and resource constraints. |

The four candidate transformation families are discrete-to-continuous, continuous-to-discrete, within-representation and hybrid-to-hybrid. The appropriate choice is a research and engineering question, not a predetermined preference for either mathematical tradition.

![Discrete–continuous perspectives](figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

Primary references: [TCI-011](papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md), [EXT-007](extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 8. AI-native architecture and applications

| Term | Definition and boundary |
|---|---|
| AI-native process intelligence | Proposed architecture in which AI-assisted method orchestration and qualified structural computation are integrated into process analysis and evolution. It does not require replacing reliable conventional software. |
| Inheritance-based migration | Incremental migration that preserves existing professional algorithms, data and domain expertise through encapsulation, alignment, orchestration and qualified method growth. |
| Algorithm encapsulation | Exposing a method through a declared interface while retaining its implementation and capability boundaries. |
| Structural alignment | Establishing correspondences among domain objects, methods, representations and shared structural contracts. |
| Structural Process Intermediate Representation (SPIR) | Proposed common representation for process objects, trajectories, channels and relations, retaining domain-specific semantics through adapters. |
| Domain adapter | Component translating between native domain records and shared structural contracts while preserving required provenance and constraints. |
| Intelligence Residual Source | A source of unresolved capability gaps, counterexamples or reusable expertise that may motivate further intelligence development. |
| MI-SESI | Market Informetrics and Structural Intelligence: a related application research program involving temporal events, market patterns and growing methods. |
| AI Geometrics / RDI | Related application direction involving historical spatial and event evidence, localization, active observation and next-step guidance. The upstream expansion of RDI is not redefined here. |
| SI | Structural Intelligence: the broader research program within which TCI is proposed. |
| LLM + SI | Complementary use of language-model capabilities and explicit structural computation, evidence organization and qualification. |

Primary references: [TCI-012](papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md), [EXT-004](extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md).

## 9. Logical trajectories and active distillation

| Term | Definition and boundary |
|---|---|
| LLM | Large language model. |
| CoT | Chain of Thought: a sequence of expressed reasoning steps. A generated rationale is not necessarily a faithful record of internal computation. |
| Logical trajectory | A sequence of reasoning or problem-solving states under a declared representation. Observable traces and internal model states must be distinguished. |
| Logical trajectory channel | A proposed organization of related logical trajectories sharing relevant constraints, structure or methods. |
| Implicit Logical Trajectory Channel Intelligence | Hypothesis that language learning may develop capabilities functionally analogous to organizing and using logical path families. The existence of a corresponding internal mechanism is not established. |
| Language Scaling | SI research perspective on the growth of language-mediated knowledge, path diversity, coverage, connectivity and method capabilities. It is not a replacement for established empirical scaling laws. |
| Knowledge distillation | Transfer of information or behavior from a teacher to a student model through a specified learning objective. |
| CoT distillation | Distillation using reasoning traces or rationales as supervision. Its benefit depends on task, model and training conditions. |
| Multi-CoT distillation | Distillation using multiple reasoning traces per task. |
| Active Trajectory Channel Distillation (ATCD) | Proposed controlled elicitation, organization, qualification and transfer of logical path families, including variation, constraints and counterexamples. External channel extraction alone is not evidence of student-model learning. |
| Channel distillation | Proposed supervision using structured relationships among paths rather than only isolated traces. |
| Method intelligence distillation | Proposed transfer of capabilities for selecting, repairing, switching or generating methods, subject to independent evaluation. |
| Behavioral evidence | Evidence from observable model performance or outputs. |
| Representational evidence | Evidence concerning internal model states or representations, where access is available. |
| Causal evidence | Evidence from interventions supporting a specified causal mechanism, beyond correlation or clustering. |
| Relation-matched control | A comparison condition containing equivalent relational information without the target channel organization, intended to isolate structural benefit. |
| Format control | A comparison condition designed to separate presentation-format effects from structural information effects. |

The proposed G0–G6 experiment families are: G0 answer supervision; G1 answer plus relevant knowledge; G2 single CoT; G3 shuffled CoT; G4 multiple valid CoTs; G5 structured channel; G6 structured channel plus counterexamples and switching supervision. G4 versus G5, together with relation-matched and format controls, is central to H-09. These are experimental proposals, not reported training outcomes.

![Active channel distillation](figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

Primary references: [EXT-005](extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md), [EX-010](examples/EX-010-Active-Logical-Channel-Distillation-Lab.md).

## 10. Research governance and evidence

| Term | Definition |
|---|---|
| Structural claim | An addressable, versioned research proposition with explicit scope, evidence and qualification requirements. |
| Testable hypothesis | A proposition operationalized through a comparison or experiment capable of producing evidence against it. |
| Baseline | An independent comparison method or condition, selected to make a proposed contribution meaningfully testable. |
| Open residual | A documented unresolved research or engineering issue, with its scope and next qualification step. |
| Relay Piece | A bounded research contribution that can be independently undertaken, qualified and integrated. |
| Collective Learning | Distributed research and engineering contributions with traceable evidence, independent qualification and preserved lineage. |
| MVP | Minimum Viable Product: here, the smallest useful independently testable computing core, not the entire proposed research architecture. |
| Validation gate | A set of acceptance requirements for a defined implementation or research stage. |
| Replication | Independent repetition of a reported procedure to assess reproducibility within its stated scope. |
| Evidence origin | Observed, derived or generated provenance classification, separate from qualification. |
| Evidence class | Registry classification of the kind of support available, not an ordinal confidence score. |

Evidence classes used in the research documents: **F** established foundation; **S** specification; **A** analytical; **C** computational; **E** empirical; **R** replicated; **M** mechanistic. A class alone does not determine whether a claim is supported. Registry dispositions include `supported_within_scope`, `specified`, `partially_supported`, `open`, `contradicted`, and `superseded`.

Primary references: [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md).

## 11. Critical semantic distinctions

| Do not equate | Reason |
|---|---|
| Trajectory and channel | A path occurrence sequence is not a family-level organization. |
| Observed and generated passage | Construction assumptions are not historical observations. |
| Membership and qualification | Geometry is only one possible judgment layer. |
| Overlap and switchability | Transitions require state, guards, resources and domain evidence. |
| Missing evidence and negative evidence | Absence of support does not establish rejection. |
| Residual and confidence | Discrepancy and calibrated uncertainty are different quantities. |
| Experience learning and method learning | Changing stored experience does not necessarily change the procedure that uses it. |
| CoT and method learning | A trace can express a particular path without establishing reusable method capability. |
| Channel extraction and model distillation | External organization does not demonstrate changed student-model capabilities. |
| Behavioral analogy and internal mechanism | Functional evidence does not prove a particular internal representation. |
| Perspective unification and mathematical equivalence | Useful mappings may be partial, lossy or task-dependent. |
| Rollback and undoing real-world effects | Restoring computational state does not reverse external events. |
| Specification and implementation | A declared interface does not establish working code. |
| Implementation and scientific validation | Working code does not establish general empirical advantage. |

## 12. Stable identifiers and glossary maintenance

Use the established repository identifiers TCI-001–012, SPEC-001–008, EX-001–010, EXT-001–007, RC-01–08 and H-01–10. `X-DCP` denotes the cross-cutting discrete–continuous research direction, not a ninth core claim. Candidate Relay identifiers do not imply implemented directories.

For future terminology updates, retain the canonical term, aliases, scope, upstream source, local definition, version and reason for change. If a meaning changes materially, preserve the previous definition and identify affected specifications and experiments. Avoid introducing an acronym merely because a figure uses one; descriptive labels in figures are not automatically normative identifiers. In case of conflict, reconcile the figure and glossary with the applicable specification before release.

This glossary is a proposed v0.1.0 semantic reference. It reports no new experiments and does not establish a completed UTN registry. Relative links follow the planned repository layout and require a final assembled-repository check.

---

*A useful intelligence vocabulary makes objects addressable, distinctions explicit, capability boundaries visible, and future evolution traceable.*
