# Open Residuals and Research Relay

**Trajectory Channel Intelligence (TCI) — v0.1.0**  
*Specification-first research program | Research governance document*

## 1. Purpose and research boundary

TCI investigates the organization of CCC-based trajectories into computable, selectable and incrementally evolving channels. Its open residuals range from geometric computation to method learning and controlled intelligence development. This document turns those residuals into independently addressable research opportunities rather than treating them as an undifferentiated backlog.

An open residual is a documented discrepancy, missing capability, unresolved assumption, insufficient evidence, or limitation of a research method. It is not necessarily a software defect. A speculative opportunity is not an observed failure, and a proposed remedy is not qualified intelligence.

![TCI research architecture](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

The release is specification-first. No new experiments are reported here. The finite synthetic evidence recorded in EX-005 does not establish general performance, production readiness, or autonomous learning. All proposed relays below remain open unless independent evidence supports a narrower status.

## 2. Residual taxonomy and priority

| Class | Meaning | Example |
|---|---|---|
| R-GEO | Geometric modeling | Convexification admits unsupported regions |
| R-ALIGN | Correspondence and extraction | Multiple crossings at one section |
| R-INDEX | Indexing and numerical computation | Unresolved block or stale certificate |
| R-PER | Perspective and representation | Projection loses joint constraints |
| R-DEC | Decision and transition | Overlap does not establish reachability |
| R-EVO | Structural evolution | Expansion destroys a meaningful gap |
| R-MET | Method intelligence | Unknown applicability of a transferred method |
| R-APP | Application and integration | Native semantics lost in an adapter |
| R-LLM | Intelligence development | Multi-CoT gains have competing explanations |
| R-EVD | Evidence and governance | Missing independent replication |

Priority is distinct from scientific importance:

- **P0:** prerequisite for a trustworthy foundation MVP.
- **P1:** next-stage channel intelligence and evolution.
- **P2:** method learning and cross-domain engineering.
- **P3:** exploratory intelligence-development research.

A priority is a proposed scheduling decision, not a measured severity or a claim of novelty. An unresolved P0 blocks only the affected capability; an unrelated P3 does not block the foundation release.

## 3. Open residual register

The following identifiers are local to this document. RC and H identifiers retain the program-level meanings in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Testable Hypotheses](TESTABLE-HYPOTHESES.md).

| ID | Open residual | Priority | Traceability | Candidate relay |
|---|---|---|---|---|
| OR-001 | Native CCC identity and cross-domain semantic preservation | P0 | RC-01 / H-01 | RP-001 |
| OR-002 | Alignment under missing, irregular and repeated samples | P0 | RC-01 / H-01 | RP-001 |
| OR-003 | Ambiguous and coplanar section crossings | P0 | RC-01 / H-01 | RP-001 |
| OR-004 | Radius, union and convex model capability boundaries | P0 | RC-02 / H-02 | RP-002 |
| OR-005 | Generated coverage versus observed support | P0 | RC-02 / H-02 | RP-002 |
| OR-006 | Conservative block certification and numerical tolerances | P0 | RC-03 / H-03 | RP-003 |
| OR-007 | Addressing, memory and query break-even | P0 | RC-03 / H-03 | RP-003 |
| OR-008 | Continuous containment between sampled sections | P1 | RC-02 / H-02 | RP-002 |
| OR-009 | Projection loss and multi-perspective conflicts | P1 | RC-01,04 / H-04 | RP-004 |
| OR-010 | Metric selection and embedding distortion | P1 | RC-01,03 / H-04,10 | RP-004 |
| OR-011 | Qualified transition and state-dependent path replay | P1 | RC-04 / H-06 | RP-005 |
| OR-012 | Reverse requirement discovery and active observation | P1 | RC-04 / H-06 | RP-005 |
| OR-013 | Expansion versus branching under contextual conflict | P1 | RC-05 / H-05 | RP-006 |
| OR-014 | Dependency invalidation and rollback | P1 | RC-05 / H-05 | RP-006 |
| OR-015 | Branch proliferation, consolidation and retirement | P1 | RC-05 / H-05 | RP-006 |
| OR-016 | Method capability boundaries and negative transfer | P2 | RC-06 / H-02,10 | RP-007 |
| OR-017 | Method channel organization versus flat retrieval | P2 | RC-06 / H-10 | RP-007 |
| OR-018 | Learnable transformation and granularity policies | P2 | RC-03,06 / H-10 | RP-008 |
| OR-019 | Shared process representation and adapter economics | P2 | RC-07 / H-07 | RP-009 |
| OR-020 | Legacy software observability and authority | P2 | RC-07 / H-07 | RP-009 |
| OR-021 | Implicit logical channel behavior in LLMs | P3 | RC-08 / H-08 | RP-010 |
| OR-022 | Independent effect of structured channel distillation | P3 | RC-08 / H-09 | RP-011 |
| OR-023 | Internal representation and causal mechanism | P3 | RC-08 / H-08,09 | RP-012 |
| OR-024 | Reproducibility, related work and evidence admission | P0–P3 | All claims | RP-013 |

## 4. RP-001 — Native trajectory representation and alignment

**Question.** Can shared CCC occurrence identities and explicit alignment mappings support heterogeneous trajectories without silently replacing native evidence?

**Work package.** Implement a minimal ordered occurrence model with immutable source references, units, context and versioned correspondence. Compare index alignment, time alignment and normalized progress alignment. Implement piecewise-linear section intersection, retaining distinct visits and reporting coplanar intervals and missing support explicitly.

**Fixture.** A polyline from (0,0) to (2,2) intersects x=1 at (1,1). A second trajectory from (0,3) to (2,3) to (0,4) intersects the same section twice, at (1,3) and (1,3.5). A single-valued extraction interface would discard a legitimate occurrence unless a separately qualified selection policy is applied.

**Acceptance.** Exact agreement on analytic fixtures; provenance retained; no fabricated crossing when evidence is absent; ambiguous crossings distinguishable from negative membership. Report alignment error and cost under controlled resampling. Deliver executable fixtures, an adapter contract and a failure ledger.

**Dependencies:** [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md), [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md), [EX-006](../examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md).

![Alignment and extraction](../figures/Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png)

## 5. RP-002 — Cross-section model boundaries

Compare centroid-radius envelopes, observed-passage unions and convex hull extensions using identical aligned passages and independently labeled queries. Separate geometry, evidence origin and domain qualification.

For centers (-2,0) and (2,0), radius or extension 0.5, the midpoint is inside the centroid envelope and extended convex hull but outside the observed-passage union. None of these answers is intrinsically wrong: each follows a different model assumption. Whether the midpoint should be admitted is a domain and evidence question.

Investigate radius sensitivity, outliers, sparse coverage, disconnected regions, holes, anisotropic influence regions and dimensional scaling. Generated interior points must retain derived/generated provenance and must not be counted as independent historical observations. A sampled membership sequence does not certify continuous containment; compare segment-level or swept-region tests under explicit interpolation assumptions.

**Deliverable:** a plugin comparison harness, capability-boundary records, analytic and adversarial geometry fixtures, and a documented unsupported-input policy. Report false acceptance/rejection against independent labels, build/query/update cost, and uncertainty. A method that fails on a fixture may remain useful within a narrower boundary.

See [TCI-004](../papers/TCI-004-Open-Cross-section-Computation-Algorithms.md), [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md), EX-001–004.

![Construction alternatives](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

## 6. RP-003 — Conservative indexing and hybrid computation

For a region S and block B, certify INSIDE only when B is a subset of S, OUTSIDE only when B and S are disjoint, and UNRESOLVED otherwise. A missing key, stale version or exhausted budget must not become a negative membership result.

Compare native evaluation, uniform grids, adaptive trees, level-key hashing and a direct finest-cell directory. A direct directory can offer expected constant-time lookup after address calculation, but its storage can grow exponentially with depth and dimension. Tree descent is depth-dependent. Record actual latency distributions, build cost, update cost and measured memory, not only operation counts.

EX-005 records a limited two-dimensional synthetic experiment: 262,144 query-depth combinations and 524,288 indexed evaluations with zero recorded mismatches. This is a reproduction target, not a new experiment or a universal correctness guarantee. Include boundary-heavy workloads, tangencies, extreme coordinates, overlapping regions and version changes. Independently verify the native oracle as well as the index.

**Acceptance:** zero certified misclassifications on the specified exact fixtures; explicit unresolved fallback; reproducible benchmark configuration; no performance claim without measured costs. Derive a break-even query count only when measured per-query savings are positive and build/update overhead is included.

See [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md), [EX-005](../examples/EX-005-Variable-size-Block-Index-Lab.md).

![Hybrid qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

## 7. RP-004 — Multi-perspective localization

Investigate shared native identity across time, progress, spatial, event and semantic perspectives. Independent marginal membership does not imply joint membership. A query can satisfy separate x and y ranges while violating their joint relationship. Preserve the joint evidence or qualify the approximation explicitly.

Compare single-perspective retrieval, independent score fusion, joint qualification and adaptive perspective selection. Measure candidate recall, false acceptance, abstention, cost and information loss. Use independently labeled conflicts, not labels derived from the same projection under test.

For encoded spaces, distinguish metric proximity from logical equivalence and causal relevance. Study folding, neighborhood distortion, long-tail preservation and native evidence drill-down. Record perspective versions and metric units. A useful metric in one task need not transfer to another.

**Deliverable:** a perspective registry, loss contract, conflict fixtures and bounded selection policy. See [TCI-006](../papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md) and [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md).

## 8. RP-005 — Channel graph and active process preparation

A channel graph is not merely a graph of overlapping regions. Similarity, overlap, correspondence, refinement, lineage and dependency edges must remain distinct from independently qualified transition edges.

Implement a finite directed multigraph with state-dependent guards, resources and replay. Compare membership-only selection, unqualified graph reachability, forward qualified search and forward-plus-reverse requirement discovery. Reverse CCC should identify candidate missing conditions, evidence or prerequisites, not claim a unique mathematical inverse.

**Acceptance:** a returned executable candidate must pass stateful replay under the pinned snapshot and policy. Exhausted search is unresolved, not proof of infeasibility. Domain qualification and execution authorization remain separate. Use an exhaustive finite-state oracle for small fixtures.

**Relay direction:** active observation, alternative process preparation, resource acquisition under authorization, switching hysteresis and multi-subject context. Start with benign simulated workflows; do not infer real-world feasibility from geometry alone.

See [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md), [EX-007](../examples/EX-007-Channel-Selection-and-Switching-Lab.md), [EXT-001](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md).

![Channel graph](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

## 9. RP-006 — Residual-driven branching and reversible evolution

A residual should trigger localization and competing candidate deltas, not unconditional expansion. Consider geometry repair, alignment repair, observation, contraction, expansion, split, fork, merge, method replacement and no change.

**Analytic fixture.** With passage centers (0,0), (1,0) and a new qualified center (3,0), all with radius 0.6, the union excludes (2,0). A centroid envelope covering all centers admits it. If (2,0) is independently disqualified, global expansion is inappropriate. A local union update can preserve the gap; a contextual fork may be needed when the same position has conflicting labels under different contexts. The latter requires a qualified routing predicate, not merely disconnected geometry.

Implement isolated candidate snapshots, dependency closure, independent qualification and atomic publication. A stale base must be rebased and requalified. Rollback restores a qualified structural snapshot through a new publication; it does not erase evidence or undo external actions.

Compare static models, unconditional expansion, full rebuild and residual-driven local evolution. Measure retained capability, false acceptance/rejection, update cost, branch count and routing ambiguity. Test merge and retirement as well as branching. Preserve negative evidence and rejected deltas.

See [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md), [EX-008](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md), [EXT-002](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md).

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

## 10. RP-007 — Growing method intelligence

Two complementary directions are open: method learning for channels, and channels for method learning. Begin with an explicit method registry, versioned capability boundaries, independently qualified outcomes and method episode records. Record the problem, context, calling path, parameters, cost, evidence, residual and outcome.

Organize episodes into candidate method trajectories and channels. Compare flat retrieval, rule-based selection, channel-based retrieval and learned policies with equal candidate pools and budgets. Hold out problem families and contexts rather than random near-duplicate episodes. Include failed transfer and abstention.

Active imitation may propose a method from a teacher, existing software or another domain. It must not automatically qualify the method in the receiving context. Meta-method learning should remain bounded by explicit resource limits, termination criteria and independent validation.

**Deliverable:** registry and episode schema, selection harness, transfer fixtures and a comparison of experience learning, method learning and meta-method learning. See [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md), [EX-009](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md), [EXT-003](../extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md).

![Method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

## 11. RP-008 — Discrete–continuous perspective transformation

Investigate discrete-to-continuous, continuous-to-discrete, same-kind and hybrid-to-hybrid transformations as method objects. Each transformation declares preserved properties, lost information, approximation bounds where available, applicable context, computational cost and qualification evidence.

A discrete passage set may generate a continuous union, which is indexed discretely and evaluated continuously at unresolved boundaries. This is an engineering example of complementary perspectives, not a proof of universal mathematical equivalence. Differential trees can relay granularity decisions between local computation and structural organization.

Compare fixed transformations, conventional adaptive computation, manually selected hybrid policies and learned transformation policies. Include high-dimensional degradation, quantization, interpolation, metric distortion and cases where no useful transformation exists. Evaluate accuracy, cost, transfer and semantic preservation separately.

See [TCI-011](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md), [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

![Perspective unification](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

## 12. RP-009 — Inheritance-based architectural migration

Use Market Informetrics (MI-SESI) and AI Geometrics as candidate cross-domain relays. Reuse the same computing core while retaining domain-specific adapters, metrics, causal assumptions, evidence and authorization rules. Do not equate market patterns with geological structures or geometric membership with profitable or valid decisions.

Study four migration stages: algorithm encapsulation, structural alignment, AI-assisted method orchestration, and growing method intelligence. Existing professional software is a potential intelligence source only within lawful access, licensing and observability boundaries. Black-box behavior does not uniquely identify internal algorithms.

Compare conventional modular integration, workflow engines, SI-only, LLM-only and LLM+SI configurations on matched tasks. Measure integration effort, reusable code, adapter effort, validation burden, maintenance cost and failure recovery. Use historical replay and shadow evaluation before any authorized operational deployment. Account for data leakage, distribution shifts and domain-specific risks.

**Deliverable:** two minimal adapters, shared interface conformance report, reproducible cost ledger and a documented negative-transfer case. The proposed Structural Process Intermediate Representation is a research candidate, not an established standard.

See [TCI-012](../papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md), [EXT-004](../extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md).

![Architectural migration](../figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

## 13. RP-010 — Implicit logical trajectory channels in LLMs

Test the functional hypothesis that language learning can support families of logical paths, not only memorized answers or individual rationales. Use verifiable finite-state tasks with held-out valid paths, semantic variations, context shifts, counterexamples and repair tasks.

Distinguish knowledge coverage, path coverage, channel coverage, resolution, connectivity, boundary coverage and transfer coverage. Compare with memorization, generic search, task familiarity and additional knowledge as competing explanations. A generated CoT is not necessarily a faithful account of internal computation.

**Acceptance:** evidence of generalization beyond matched baselines supports only the tested functional claim. It does not establish that a model implements CCC, explicit channel objects or a particular internal mechanism. Report null results and uncertainty.

See [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md).

## 14. RP-011 — Active channel distillation

Construct independently verified training paths and compare seven supervision groups: G0 answer only; G1 answer plus relevant knowledge; G2 single ordered CoT; G3 shuffled CoT control; G4 flat multi-CoT; G5 structured channel; G6 structured channel with boundary, counterexample and switching supervision.

G4 versus G5 is the central comparison. Match source paths, knowledge, model initialization, token and compute budgets as far as possible. Include format and relation-information controls; document unavoidable differences. G6 introduces additional information and cannot alone isolate the effect of organization.

Use a symbolic oracle first, then small open-weight models. Pre-register primary endpoints, minimum meaningful effects, seeds, split strategy and analysis. Evaluate answer accuracy, unseen valid paths, invalid-path detection, repair, switching and transfer. Hold out graph families to reduce leakage. Report uncertainty and all planned comparisons.

Active teacher elicitation and residual-driven training deltas may become tools for investigating intelligence development. No universal superiority of CoT distillation is assumed. See [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

![Active distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

## 15. RP-012 — Internal representation and causal validation

Behavioral evidence, representational evidence and causal evidence answer different questions. Study hidden-state trajectories using explicitly defined layers, token alignment, metrics and controls. Compare task-relevant grouping with lexical, length and position confounds. Probe generalization on held-out families and report probe complexity.

If candidate structures are found, use controlled activation interventions with matched random, layer and magnitude controls. Test selective changes in path choice, repair or switching while monitoring unrelated capabilities. Correlation, clustering and successful probing do not by themselves demonstrate a causal mechanism. A failed intervention may reflect an inadequate intervention rather than absence of the hypothesized structure.

**Deliverable:** reproducible analysis code, intervention protocol, negative controls, uncertainty report and a precise statement of what mechanism is or is not supported. This relay is exploratory and independent of foundation MVP completion.

![Implicit logical channels](../figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

## 16. RP-013 — Evidence, replication and related work

Maintain an evidence ledger across all relays. Independently reproduce analytic fixtures and computational experiments. Archive source versions, environment, commands, seeds, input hashes, outputs, failures and resource measurements. Distinguish proposed tests from executed tests and independently replicated results.

Compare TCI with established computational geometry, spatial indexing, trajectory alignment, adaptive meshes, hybrid systems, process mining, planning, case-based reasoning, program synthesis, continual learning, knowledge distillation and mechanistic interpretability. This is a related-work agenda, not a completed literature review. Novelty claims must be narrowed after systematic comparison.

Evidence admission follows [CLAIMS-AND-EVIDENCE.md](CLAIMS-AND-EVIDENCE.md): foundation (F), specification (S), analytical (A), computational (C), empirical (E), replicated (R), mechanistic (M). These classes are not a universal ranking. A claim may require multiple distinct evidence classes.

## 17. Relay lifecycle and contribution contract

A relay is independently scoped, not a commitment to implement every future direction. Proposed lifecycle: open → scoped → in progress → submitted → independently reviewed → qualified, rejected or deferred. Qualified results may still have narrow capability boundaries. Reopening is appropriate when new evidence invalidates assumptions.

```yaml
relay_id: RP-003
status: open
residual_refs: [OR-006, OR-007]
claim_refs: [RC-03]
hypothesis_refs: [H-03]
base_release: v0.1.0
scope: conservative 2D block indexing
assumptions: [Euclidean metric, closed region, pinned geometry version]
required_artifacts: [implementation, oracle, fixtures, benchmark_manifest]
qualification:
  status: not_evaluated
  evidence_refs: []
  limitations: []
owner: null
```

Suggested modular directory convention (planned, not created by this document):

```text
relay/RP-003-Conservative-Hybrid-Indexing/
  README.md
  papers/
  specs/
  examples/
  research/
  figures/
  implementation/
```

Use a smaller directory when sufficient. Allocate relay identifiers centrally before publication to avoid collisions. Preserve existing identifiers and source lineage; do not silently overwrite another contributor's results. Contributions should declare dependencies, license compatibility, provenance and reproducibility instructions. No ownership, deadline or acceptance is implied by this register.

## 18. Dependency-aware roadmap

| Gate | Minimal scope | Exit evidence | Deferred work |
|---|---|---|---|
| I | RP-001–003 and evidence discipline | Analytic fixtures, executable oracle, conservative index tests | Autonomous learning, high-dimensional generality |
| II | RP-004–006 | Joint qualification, stateful graph replay, reversible update tests | General autonomous planning |
| III | RP-007–009 | Controlled method selection, transformation and two-domain reuse comparisons | Unbounded meta-learning |
| IV | RP-010–012 | Controlled behavioral experiments and separately qualified mechanism studies | Universal LLM intelligence claims |

RP-013 runs across all gates. Gates are capability-specific, not mandatory sequential release milestones. A minimal MVP can use manually selected methods, local files or SQL, finite 2D fixtures and a single writer. It need not contain an LLM. A symbolic distillation fixture can proceed independently once its oracle is available.

## 19. Residual localization as research governance

The research program itself can use a CDE-inspired discipline: record a residual; localize the affected claim, assumption, method or evidence; propose competing research deltas; qualify them independently; publish a versioned revision; preserve rejected alternatives and reopen when necessary. This is a governance analogy, not evidence that scientific research can be fully automated.

Avoid branch proliferation by asking whether a new relay adds a distinct question, method or validation target. Merge overlapping work when provenance and evidence can be preserved. Keep unresolved questions visible rather than converting them into positive claims. Negative results, narrower capability boundaries and explicit no-change decisions are legitimate contributions.

## 20. Conclusion and invitation

TCI invites independent contributions from geometric computation, software engineering, process decision systems, method learning and LLM research. A contributor may implement a single plugin, reproduce a single fixture, discover a counterexample, qualify a transformation or investigate a broader intelligence hypothesis. Each can be valuable without accepting the entire research architecture.

The purpose of a relay is not to defend a predetermined conclusion. It is to make the next research step addressable, independently testable and reusable.

> An open residual is not yet growing intelligence. It becomes a useful intelligence asset when its location, evidence, capability boundary and next qualification step are explicit.

Related documents: [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Relay Invitation](../RELAY-INVITATION.md), [Relay Index](../relay/README.md). Links follow the planned repository layout and require release-time verification.
