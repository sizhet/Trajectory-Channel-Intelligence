# Baselines and Related Work

**Trajectory Channel Intelligence (TCI) — v0.1.0**  
**Status:** Specification-first research program; selective literature map and proposed comparative evaluation protocol.  
**Scope:** Computing primitives, process intelligence, growing methods, and controlled intelligence development.

## 1. Purpose and novelty discipline

TCI investigates the organization of historical CCC trajectories into computable, selectable and evolving channels. Its proposed contribution is an architecture connecting existing computational methods to explicit evidence, capability boundaries, method selection and reversible structural evolution. It does not claim invention of trajectory alignment, convex hulls, unions of balls, spatial indexing, graph search, hybrid computation or knowledge distillation.

![TCI overview](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

This document is a selective starting point, not a systematic review or a priority claim. References marked **checked** were consulted through their public abstract or publication record during preparation; **candidate** references are bibliographic leads for subsequent verification. No comparative benchmark is reported as newly executed here. A related method may be both a component of TCI and a strong independent baseline.

## 2. Comparative research map

| Area | Established or candidate baseline family | TCI research question | Claim / hypothesis |
|---|---|---|---|
| Representation | Event logs, attributed graphs, native trajectory records | Does a shared CCC contract preserve native semantics while enabling reuse? | RC-01 / H-01 |
| Alignment | Time alignment, arc length, DTW, Fréchet | Which correspondence is appropriate to a particular task? | RC-01 / H-01 |
| Region construction | Bounding balls, ball unions, convex hulls, density models | Can explicit capability boundaries guide model selection? | RC-02 / H-02 |
| Indexing | Uniform grid, quadtree, R-tree, exact scan | Can conservative hybrid qualification improve cost without changing semantics? | RC-03 / H-03 |
| Multiple views | Feature fusion, ensembles, joint representations | Does qualified cross-perspective cooperation help? | RC-01, RC-04 / H-04 |
| Evolution | Online learning, adaptive clustering, rebuild, versioned state | Does residual localization improve structural updates? | RC-05 / H-05 |
| Process decisions | Graph search, planning, process mining, hybrid reachability | Can qualified channel transitions support useful decisions? | RC-04 / H-06 |
| Methods | Algorithm selection, portfolios, case-based reasoning, AutoML | Does organizing method trajectories improve selection and transfer? | RC-06 / H-02, H-10 |
| Migration | Modular software, workflow engines, service orchestration | Does a shared structural core reduce integration cost? | RC-07 / H-07 |
| LLMs | Answer distillation, rationale supervision, multi-CoT, graph supervision | Does channel organization provide independent learning benefit? | RC-08 / H-08, H-09 |
| Hybrid perspectives | Abstract interpretation, adaptive meshes, hybrid systems | Can transformation selection itself be learned and qualified? | RC-03, RC-06 / H-10 |

## 3. Trajectory representation and alignment

A trajectory is an ordered collection of occurrences, not merely a set of positions. Existing movement analytics and time-series research already distinguish alignment, similarity, clustering and prediction. Tao et al. [R01] compare DTW, EDR, LCSS and continuous and discrete Fréchet distances; the choice of metric can affect similarity ordering. De Sousa et al. [R02] survey vehicle trajectory similarity. These are useful starting points for choosing alignment and retrieval baselines.

TCI separates native evidence, coordinate correspondence, cross-section extraction and region construction. Similarity alone does not establish common stage semantics. A warping path may align geometrically similar events that are causally or operationally different. Conversely, a common event stage may be meaningful even when geometric distance is large.

**B-ALIGN-01:** exact common timestamps or stage labels. **B-ALIGN-02:** normalized progress or arc length. **B-ALIGN-03:** DTW with declared local cost and warping constraints. **B-ALIGN-04:** Fréchet-based matching where appropriate. **B-ALIGN-05:** domain-specific expert correspondence. Compare against independently annotated matches, crossing locations and ambiguity labels. Do not score missing observations as negative passages. Separate correspondence error from interpolation error and region model error. Use held-out trajectories, not random samples from the same trajectory.

See [TCI-003](../papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md), [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md) and [EX-006](../examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md).

## 4. Cross-section construction and statistical region models

![Three construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

For passages P = {p_j} in a common Euclidean section, TCI's initial plugins are deliberately simple:

- B-GEO-11: centroid C and radius max_j ||p_j-C|| + s. This is not necessarily the minimum enclosing ball.
- B-GEO-12: union of closed balls B(p_j,r_j). This can preserve disconnected support and holes, but its topology depends on sampling and radii.
- B-GEO-13: convex hull of P with optional Minkowski dilation by a ball of radius s. Generated interior samples are derived or generated evidence, not additional historical observations.

Additional baselines: minimum enclosing ball; axis-aligned and oriented bounding boxes; covariance ellipsoid with regularization; nearest-neighbor distance threshold; kernel density level sets; alpha shapes; one-class classification; domain-specific confidence or prediction regions. These are different models, not interchangeable definitions of truth. A statistical prediction region requires an explicit coverage target and calibration protocol; a geometric envelope has no automatic probabilistic meaning.

Use convex, elongated, multimodal, ring-shaped, sparse, noisy and outlier-contaminated fixtures. Report false acceptance and false rejection relative to independent task labels, boundary error relative to a known synthetic region, build cost, query cost and memory. For empirical data with incomplete labels, report uncertainty and coverage rather than treating unobserved positions as negatives. Compare models at matched operating points and tuning budgets.

A simple analytical counterexample: passages (-2,0) and (2,0), radius or extension 0.5. The midpoint belongs to the centroid envelope and convex hull but not the ball union. The point (0,1) belongs to the centroid envelope but not the extended hull or ball union. Which model is desirable depends on whether intermediate positions are independently qualified. This example establishes different geometric semantics, not superiority of one plugin.

## 5. Spatial indexing and conservative qualification

![Hybrid qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

Candidate comparison families include uniform grids, spatial hashing, quadtrees, octrees, k-d trees, R-trees [R05–R07], bounding-volume hierarchies and exact scans. The appropriate comparator depends on whether the task is point membership, candidate retrieval, nearest neighbor or dynamic region maintenance.

For a closed block B and region S, certify INSIDE only if B is a subset of S; OUTSIDE only if B and S are disjoint. Otherwise mark UNRESOLVED and refine or invoke the native evaluator. A missing index entry is not evidence of exclusion. For ball unions, a single ball covering B is sufficient but not necessary for an inside certificate; disjointness from every ball is sufficient for an outside certificate.

| ID | Implementation | Required comparison |
|---|---|---|
| B-IDX-00 | Native exact scan | Membership oracle for the chosen model |
| B-IDX-01 | Uniform grid with conservative certificates | Fixed resolution and memory cost |
| B-IDX-02 | Adaptive quadtree | Depth, traversal and boundary fallback |
| B-IDX-03 | R-tree or BVH candidate filtering | Candidate count plus exact checks |
| B-IDX-04 | Finest-cell directory to adaptive leaves | Lookup cost versus directory expansion |
| B-IDX-05 | Domain-optimized library | Strong practical comparator, same semantics |

Expected constant-time hash lookup is conditional on key construction, hashing and address scheme; it does not establish constant-time arbitrary-dimensional region membership. Compare identical regions, boundary conventions, numeric precision, query sets and hardware. Measure preprocessing, cold and warm latency, throughput, peak memory, update cost, certificate invalidation and exact fallback. For build cost B and per-query costs q_native and q_index, the simplified break-even count is B/(q_native-q_index) only when the denominator is positive; include maintenance and memory in actual decisions.

EX-005 records a finite synthetic experiment with 262,144 query-depth combinations and 524,288 indexed evaluations, with zero recorded mismatches. This is previously reported local computational evidence, not independent replication or timing evidence. Re-run its code and preserve logs before treating it as a release benchmark. Include boundary-heavy and distribution-shifted workloads; exterior-heavy grids can make fallback rates misleading.

## 6. Multi-perspective representation and qualification

Compare single-view models, concatenated features, learned joint embeddings, late fusion, ensembles, and explicit TCI perspective-specific channels. A joint representation can outperform separate views; separate marginal memberships need not imply joint membership. Preserve identity, units, provenance and contextual dependencies across views. Test missing modalities, contradictory evidence, projection collisions, changes in normalization and correlated errors. Use matched information and compute budgets. Report coverage, abstention, calibration and conditional error by context, not just aggregate accuracy.

CICWE and MSCWEA provide internal research connections, not independent external evidence. Metric-space encoding is a candidate localization aid, not a guarantee of semantic or logical equivalence.

## 7. Process mining, graph search and decision intelligence

Process mining [R08] is a close comparison family: event logs can support process discovery, conformance checking and enhancement. Petri nets, automata, workflow engines, temporal logic and automated planning already provide structured process semantics. Dijkstra and A* [R09–R10] are candidate search baselines where their assumptions hold. Resource-constrained planning requires state augmentation or suitable constrained solvers; ordinary shortest path on channel IDs is not sufficient.

![Channel graph](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

TCI distinguishes similarity, overlap, correspondence, refinement, lineage, dependency and transition edges. Only independently qualified transitions can support executable switching. Geometry overlap is neither necessary nor sufficient for operational reachability. Reverse CCC seeks required conditions and evidence; it is not necessarily an inverse function.

Compare membership-only retrieval, unqualified graph reachability, guarded state-space search, forward planning, backward or bidirectional planning, and TCI forward/reverse qualification. Use an exhaustive finite-state oracle for small fixtures and a domain planner for larger tasks. Report false feasible paths, missed feasible paths, cost regret, search expansions, missing prerequisites discovered and replay validity. Budget exhaustion must be reported as unresolved rather than infeasible. Compare with process mining on identical event logs and retain native process semantics.

## 8. Residual-driven evolution and continual learning

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

Related families include online clustering, change-point detection, concept drift adaptation, incremental indexes, continual learning, versioned databases and transactional publication. Candidate references include Gama et al. [R11] and the continual learning literature. These approaches already address changing data, forgetting and adaptation in different settings.

B-EVO-00: frozen model. B-EVO-01: unconditional expansion. B-EVO-02: periodic full rebuild. B-EVO-03: online update without explicit branching. B-EVO-04: drift-triggered contextual model replacement. B-EVO-05: residual-localized competing deltas with CDE qualification. Include a strong adaptive comparator rather than only weak static baselines.

Test streams with noise, new valid support, context-dependent conflict, sampling changes and genuine regime shifts. Hold out future time windows. Measure false acceptance/rejection, forgetting of qualified prior cases, adaptation delay, update cost, branch count, routing errors and rollback consistency. An evolution operation must be assessed against no-change and repair alternatives. A new branch is not automatically a new mechanism. Rollback restores a versioned computational state, not external actions already taken.

## 9. Algorithm selection, transfer and growing method intelligence

Algorithm selection is an established research problem [R12]. Algorithm portfolios, meta-learning, AutoML, case-based reasoning [R13], program synthesis and learning to optimize provide strong comparators. TCI proposes explicit method objects with capability boundaries and provenance, plus organization of method episodes into trajectories and channels.

![Method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

Compare a fixed best method, expert rule policy, nearest-neighbor case retrieval, learned algorithm selector, portfolio search, flat method episode retrieval and structured method-channel retrieval. Match candidate methods, historical episodes, supervision, compute and access to outcomes. Separate the benefit of additional evidence from the benefit of organization. Evaluate regret against an oracle selector, invalid selection rate, abstention, transfer performance, adaptation cost and reproducibility. Use task-family holdouts to avoid memorization. Meta-method learning should be evaluated under a bounded budget, with independent validation of changes to the selection policy itself.

Active imitation and transfer should include target-domain qualification and negative transfer tests. A teacher's successful method in one context is not evidence of validity in another. MET, DGML-IFL, IBMT and GRMI are internal architectural antecedents, not external replications.

## 10. Architectural migration and engineering economics

![Migration architecture](../figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

Modular software, component architectures, service-oriented systems, workflow orchestration and model-driven engineering already support reuse and evolution. TCI does not assume existing professional software is monolithic. Its proposed Structural Process Intermediate Representation (SPIR) is a candidate contract, not an established interoperability standard.

Compare (A) native modular domain implementation, (B) shared conventional library and workflow engine, (C) SI/TCI without LLM, (D) LLM-assisted conventional orchestration, and (E) LLM + SI/TCI. Use the same domain algorithms, requirements, data access and acceptance tests. Record adapter code, integration effort, duplicated logic, maintenance effort, regression defects, runtime overhead, human review and total resource cost. Lines of code alone are not a measure of engineering value.

MI-SESI and AI Geometrics are proposed cross-domain validation projects. Use historical replay, time-respecting splits, shadow evaluation and domain expert qualification. Market outcomes require attention to transaction costs, leakage and changing regimes; geological applications require independent observations and uncertainty about unobserved locations. No profitability, discovery success or cross-domain cost reduction is established by the architecture alone.

## 11. Discrete–continuous computation and perspective transformation

![Perspective unification](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

Numerical analysis, finite elements, adaptive mesh refinement [R14], hybrid automata [R15], abstract interpretation [R16] and computational geometry already bridge discrete and continuous representations. Cousot [R03] explicitly studies abstraction relationships between hybrid trajectory semantics and discrete traces, including preservation and refinement. This is a particularly relevant comparison, not merely background.

TCI proposes that perspective transformation can itself become a qualified method object. Each transformation must declare its input and output semantics, preserved properties, approximation bounds where available, information loss, applicability and evidence. Compare fixed discretization, adaptive refinement, domain-specific hybrid solvers, manually selected transformations and learned transformation policies. Evaluate error bounds, property preservation, compute, memory, switching overhead and robustness to new tasks. Do not equate confidence with logical truth or assume arbitrary embeddings preserve distances. A reverse transformation need not recover lost information.

## 12. LLM reasoning, distillation and competing explanations

![Implicit logical channels](../figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

Hsieh et al. [R04] report benefits from rationale supervision in their evaluated settings. Li et al. [R17] report that multiple teacher reasoning chains are important in their symbolic CoT distillation experiments. These motivate the TCI hypothesis but do not establish universal superiority of CoT distillation, explicit channel organization, or an internal logical channel mechanism.

Related candidate families include standard knowledge distillation [R18], chain-of-thought prompting [R19], self-consistency [R20], tree-structured search [R21], process supervision [R22], graph-based reasoning, program traces, rationale faithfulness and mechanistic interpretability. The literature on rationale order and shuffled rationales is a priority for follow-up review; no specific empirical conclusion from an unchecked paper is assumed here.

![Active distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

| Group | Supervision |
|---|---|
| G0 | Question and answer |
| G1 | Answer plus relevant knowledge |
| G2 | Single valid CoT |
| G3 | Order-perturbed CoT control |
| G4 | Flat multiple valid CoTs |
| G5 | Structured logical channel using matched paths |
| G6 | Channel plus counterexamples, boundaries and switching supervision |

The critical G4/G5 comparison requires matching valid paths and knowledge. Add a flat relation-annotated control to distinguish relational information from structural format, and a format-only control to test serialization effects. Report both token-matched and example-matched comparisons if both cannot be achieved simultaneously. Keep student initialization, optimization budget, teacher access and evaluation fixed or explicitly account for differences. G3 is a control, not a valid reasoning target; isolate it from deployment and evaluate potential harm to reasoning.

Use symbolic tasks with independent state-transition oracles. Hold out valid paths, graph structures and task families. Measure answer accuracy, path validity, unseen path generation, invalid path rejection, repair, switching, transfer and calibration. Report seed variability and confidence intervals. Behavioral improvements do not establish representational or causal mechanisms. Hidden-state clustering may reflect lexical similarity or position; use matched controls, probes with held-out tasks and carefully designed interventions. Do not infer private internal reasoning directly from generated rationales.

See [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md) and [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md).

## 13. Common benchmark contract

Every benchmark must identify the claim being tested, exact baseline implementation, input and output semantics, oracle independence, dataset provenance, split, tuning budget, resource limits, software versions, random seeds and failure policy. Compare correctness before speed. Report unresolved and abstained cases separately. A baseline that cannot express a required output should be labeled unsupported rather than assigned an arbitrary zero score. For paired workloads, report paired differences and uncertainty; avoid treating correlated samples from a trajectory as independent replicates.

```yaml
benchmark_id: B-IDX-EXAMPLE-001
status: proposed
claim_refs: [RC-03]
hypothesis_refs: [H-03]
fixture_ref: EX-005
region_model: passage_union
baseline_ids: [B-IDX-00, B-IDX-01, B-IDX-02, B-IDX-04]
semantics:
  boundary: closed_region
  unresolved_policy: native_evaluation
  missing_index_entry: unresolved
controls:
  identical_queries: true
  identical_region: true
  precision: to_be_fixed
  hardware: to_be_recorded
metrics: [membership_mismatch, build_time, query_latency, peak_memory, update_time, fallback_rate]
qualification:
  correctness_gate: zero_mismatch_on_declared_fixture
  performance_threshold: preregister_after_pilot
  independent_replication: pending
results: null
```

Zero mismatches on a finite fixture do not prove general correctness. Use analytical proofs for certificate soundness, property tests for implementation robustness and empirical measurements for efficiency. Pre-register acceptance thresholds after a pilot and before held-out evaluation. Publish negative results and distinguish unsupported, rejected and inconclusive claims.

## 14. Ablation and validation sequence

| Gate | Minimum comparisons | Deliverable |
|---|---|---|
| I | Alignment, three geometry models, native scan and conservative indexes | Reproducible computing core |
| II | Single/multiple views, guarded graph search, static/adaptive evolution | Qualified channel intelligence |
| III | Flat/structured method retrieval, conventional/shared architecture, fixed/learned transformations | Method and application evidence |
| IV | G0–G6 plus relation and format controls | Behavioral evidence, then representation and causal studies |

Each gate is independently useful. Gate IV failure must not invalidate correctly qualified Gate I computations. Conversely, Gate I success cannot establish Gate IV claims. The roadmap is a proposed dependency order, not a schedule or resource commitment.

## 15. Internal SI research connections

The following repositories are conceptual antecedents or application relays; their release status, contents and external links should be checked before publication. They are not independent comparative studies.

- [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding): encoding roles and structural alignment.
- [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications): metric encoding, distortion and localization.
- [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence): multi-plane organization and weak evidence aggregation.
- [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence): method evolution, imitation and rule learning.
- [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence): language-mediated intelligence and Language Scaling.
- [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence) and AI Geometrics/RDI: proposed application validation. The latter's repository identifier is not asserted here.

## 16. Selected external references

**Checked public records (selective abstract-level consultation):**

- R01. Tao, Y., et al. (2021). *A comparative analysis of trajectory similarity measures*. GIScience & Remote Sensing, 58(5), 643–669. https://doi.org/10.1080/15481603.2021.1908927
- R02. De Sousa, R. S., Boukerche, A., & Loureiro, A. A. F. (2020, online publication). *Vehicle Trajectory Similarity: Models, Methods, and Applications*. ACM Computing Surveys. https://doi.org/10.1145/3406096
- R03. Cousot, P. (2023). *Asynchronous Correspondences Between Hybrid Trajectory Semantics*. In Principles of Systems Design, LNCS 13660. https://cs.nyu.edu/~pcousot/COUSOTpapers/TH2023.shtml ; https://arxiv.org/abs/2209.14945
- R04. Hsieh, C.-Y., et al. (2023). *Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes*. Findings of ACL. https://aclanthology.org/2023.findings-acl.507/ ; https://arxiv.org/abs/2305.02301
- R17. Li, L. H., Hessel, J., Yu, Y., Ren, X., Chang, K.-W., & Choi, Y. (2023). *Symbolic Chain-of-Thought Distillation: Small Models Can Also “Think” Step-by-Step*. ACL. https://aclanthology.org/2023.acl-long.150/

**Candidate bibliographic leads (verify publication details and relevance before formal citation):**

- R05. Guttman, A. (1984). *R-trees: A Dynamic Index Structure for Spatial Searching*.
- R06. Samet, H. (1984). *The Quadtree and Related Hierarchical Data Structures*.
- R07. Bentley, J. L. (1975). *Multidimensional Binary Search Trees Used for Associative Searching*.
- R08. van der Aalst, W. M. P. (2016). *Process Mining: Data Science in Action*, second edition.
- R09. Dijkstra, E. W. (1959). *A Note on Two Problems in Connexion with Graphs*.
- R10. Hart, P. E., Nilsson, N. J., & Raphael, B. (1968). *A Formal Basis for the Heuristic Determination of Minimum Cost Paths*.
- R11. Gama, J., et al. (2014). *A Survey on Concept Drift Adaptation*.
- R12. Rice, J. R. (1976). *The Algorithm Selection Problem*.
- R13. Aamodt, A., & Plaza, E. (1994). *Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches*.
- R14. Berger, M. J., & Colella, P. (1989). *Local Adaptive Mesh Refinement for Shock Hydrodynamics*.
- R15. Henzinger, T. A. (1996). *The Theory of Hybrid Automata*.
- R16. Cousot, P., & Cousot, R. (1977). *Abstract Interpretation: A Unified Lattice Model for Static Analysis of Programs by Construction or Approximation of Fixpoints*.
- R18. Hinton, G., Vinyals, O., & Dean, J. (2015). *Distilling the Knowledge in a Neural Network*.
- R19. Wei, J., et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*.
- R20. Wang, X., et al. (2023). *Self-Consistency Improves Chain of Thought Reasoning in Language Models*.
- R21. Yao, S., et al. (2023). *Tree of Thoughts: Deliberate Problem Solving with Large Language Models*.
- R22. Lightman, H., et al. (2023 preprint). *Let's Verify Step by Step*.
- R23. Edelsbrunner, H., Kirkpatrick, D., & Seidel, R. (1983). *On the Shape of a Set of Points in the Plane*.
- R24. Alt, H., & Godau, M. (1995). *Computing the Fréchet Distance Between Two Polygonal Curves*.
- R25. Berndt, D. J., & Clifford, J. (1994). *Using Dynamic Time Warping to Find Patterns in Time Series*.

## 17. Open literature and replication relay

The cross-cutting RP-013 in [OPEN-RESIDUALS-AND-RELAY](OPEN-RESIDUALS-AND-RELAY.md) should extend this selective map into a reproducible review. Search ACM DL, IEEE Xplore, ACL Anthology, arXiv and relevant domain databases. Candidate search terms include trajectory tube learning, trajectory bundles, reachable tubes, set-based prediction, trajectory clustering, process discovery, algorithm selection, experience reuse, hybrid trajectory abstraction, rationale distillation and structured reasoning supervision. Record dates, exact queries, inclusion criteria, duplicate handling and negative findings. Include closely overlapping work and counterexamples, not only supportive sources. Check software licenses and benchmark availability. Maintain a versioned matrix of claimed differences and evidence, revising or withdrawing claims when prior art or experiments require it.

## 18. Conclusion

The scientific question is not whether established algorithms can be renamed as structural intelligence. It is whether their qualified organization, selection, cooperation and evolution can provide measurable benefits beyond strong existing approaches. TCI should inherit mature methods wherever possible, expose their capability boundaries, and earn each additional claim through independent evidence.

**Related repository documents:** [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) · [Testable Hypotheses](TESTABLE-HYPOTHESES.md) · [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md) · [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md).
