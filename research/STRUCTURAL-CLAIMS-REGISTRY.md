# Structural Claims Registry

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

- Release: v0.1.0
- Document role: normative research-governance proposal and initial claim inventory
- Status: specification-first; qualification pending except where explicitly scoped

![TCI research architecture](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

## 1. Purpose and scope

This registry gives each program-level structural claim a stable identity, a bounded proposition, a traceable evidence basis, a qualification procedure and a versioned evolution history. It complements, rather than replaces, [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), and [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md).

The registry is a proposed application of Structural Intelligence (SI) to research governance itself. A claim is an addressable research object, not an assertion made true by registration. A specification is not evidence of implementation; an implementation is not evidence of comparative superiority; behavioral evidence is not by itself evidence of an internal causal mechanism.

The eight RC identifiers below retain the program-level identities established for TCI v0.1.0. Subclaims are local refinements, not additional program-level claims. Discrete–continuous perspective unification is a cross-cutting research direction rather than a ninth RC.

## 2. Identity and record contract

A claim reference consists of a namespace, stable identifier and revision. For example, `TCI:RC-03@1` denotes the initial revision of RC-03. These are proposed local UTN-compatible identifiers, not globally registered identifiers or DOI values. Release versions and claim revisions are independent. A semantic change requires a new revision; a genuinely different proposition may require a new identity with lineage links.

Each record contains:

| Field | Meaning |
|---|---|
| claim_id / revision | Stable identity and immutable proposition revision |
| proposition | Precisely bounded research assertion |
| kind | Mathematical, architectural, comparative, empirical or mechanistic |
| scope / exclusions | Assumptions, domain, perspective and capability boundary |
| evidence_refs | Versioned evidence references with provenance and limitations |
| hypothesis_refs | Tests of the contingent parts of the proposition |
| dependencies | Typed relationships to claims or external foundations |
| qualification | Criteria, evaluator, result and policy version |
| residual_refs | Unresolved counterexamples, missing evidence and next steps |
| lifecycle | Draft, active, superseded, withdrawn or retired |
| lineage | Parent, refinement, fork, merge or supersession references |

## 3. Evidence and qualification semantics

Use the evidence vocabulary from Claims and Evidence: F (established foundation), S (specification), A (analytical evidence), C (executed computational evidence), E (empirical evidence), R (independent replication), M (mechanistic evidence). These are evidence classes, not an ordinal score. An evidence record may carry several classes, each justified separately.

Qualification is independent of lifecycle. An active claim can remain untested or be contradicted. Use `not_evaluated`, `supported_within_scope`, `not_supported_within_scope`, `mixed`, or `indeterminate`. A negative result is retained even when a later revision succeeds. Missing evidence is not negative evidence. No confidence number is inferred merely from the number of documents or citations.

## 4. Initial program-level registry

| ID | Short title | Evidence basis at release | Qualification boundary | Hypotheses |
|---|---|---|---|---|
| RC-01 | CCC trajectory representation | S, A | Cross-domain fidelity pending | H-01, H-04 |
| RC-02 | Open cross-section plugins | F, S, A | Comparative selection benefit pending | H-02 |
| RC-03 | Hybrid qualification | F, S, A, C (limited) | Synthetic fixture only; general efficiency pending | H-03, H-10 |
| RC-04 | Channel selection and switching | S, A | Domain transition validity pending | H-04, H-06 |
| RC-05 | Residual-driven evolution | S, A | General evolution benefit pending | H-05 |
| RC-06 | Growing method intelligence | S, A | Autonomous learning benefit pending | H-02, H-10 |
| RC-07 | Architectural migration | S | Cross-domain economics pending | H-07 |
| RC-08 | Logical channels and distillation | S; indirect motivation | Behavioral and causal tests pending | H-08, H-09 |

All eight initial records are active proposals at revision 1. Evidence labels describe available material, not a blanket qualification of the full proposition. No claim is marked independently replicated.

## 5. RC-01 — Generalized CCC-based Trajectory Representation

**Proposition.** Ordered CCC occurrences with explicit identity, context, provenance and position perspectives can provide a reusable representation for selected heterogeneous trajectory tasks while preserving the native information required for their declared queries.

**Boundary.** A trajectory need not be a physical curve. Its order, coordinate, units, metric and alignment must be explicit. Representation does not imply a universal metric, causal equivalence or lossless conversion of arbitrary domain objects.

**Subclaims.** RC-01.a: occurrence identity is distinct from encoded position. RC-01.b: alignment and extraction are independently versioned. RC-01.c: shared representations can support selected cross-domain operations without erasing native evidence.

**Evidence and tests.** [TCI-002](../papers/TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md), [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md), [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md), [EX-006](../examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md). H-01 tests representation fidelity; H-04 tests perspective cooperation.

**Qualification.** Declare native queries and invariants before encoding; compare round-trip or query-level preservation with domain-native baselines. Reject the claimed scope if essential distinctions disappear or cannot be recovered from retained evidence. Record ambiguous alignment as unresolved, not as a fabricated passage.

**Residual / next gate.** Native semantics, irregular sampling, multiple visits, missing evidence and metric distortion. Gate I; RP-001 and RP-004.

## 6. RC-02 — Open Cross-section Computation Plugin Architecture

**Proposition.** A shared build/evaluate contract can host distinct cross-section models and expose their applicability boundaries, enabling qualified model selection without forcing a single geometric assumption.

**Boundary.** Centroid-radius envelopes, unions of balls and convex hulls are established geometric constructions. Their inclusion in a plugin architecture is not a claim of mathematical novelty. Observed, derived and generated passages must remain distinguishable. Membership is not domain qualification.

**Subclaims.** RC-02.a: a common interface supports multiple region semantics. RC-02.b: competing model assumptions can be tested on the same evidence. RC-02.c: explicit capability boundaries may improve selection on heterogeneous tasks.

**Evidence and tests.** [TCI-004](../papers/TCI-004-Open-Cross-section-Computation-Algorithms.md), [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md), [EX-001](../examples/EX-001-Centroid-Radius-Channel-Lab.md), [EX-002](../examples/EX-002-Observed-Passage-Union-Lab.md), [EX-003](../examples/EX-003-Convex-Channel-Construction-Lab.md), [EX-004](../examples/EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md). H-02.

**Qualification.** Check each plugin against an independent geometric oracle, including degenerate inputs and boundaries. Compare selection policies with fixed models and competitive domain-specific models on held-out trajectories. A common interface alone does not qualify a comparative gain.

**Residual / next gate.** High-dimensional geometry, sampling bias, uncertainty, convexity assumptions and model-selection cost. Gate I; RP-002.

## 7. RC-03 — Variable-size Block Index and Hybrid Qualification

![Hybrid qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

**Proposition.** Conservative discrete block certificates combined with native continuous boundary evaluation can preserve the declared membership semantics while potentially reducing query cost under suitable workloads.

**Boundary.** For region S and block B, INSIDE requires B subset S; OUTSIDE requires B disjoint from S; otherwise UNRESOLVED. A missing or stale certificate is not OUTSIDE. Expected constant-time directory lookup requires a suitable addressing scheme and does not imply constant total evaluation cost or bounded memory independent of resolution.

**Subclaims.** RC-03.a: sound certificates plus a correct fallback preserve membership under the stated numerical assumptions. RC-03.b: adaptive granularity can reduce fallback frequency. RC-03.c: an appropriate index may improve measured cost after construction and maintenance are included.

**Evidence and tests.** [TCI-005](../papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md), [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md), [EX-005](../examples/EX-005-Variable-size-Block-Index-Lab.md). H-03, H-10.

The recorded EX-005 experiment used two disks of radius 0.5, centers (-2,0) and (2,0), a dyadic grid and 65,536 queries per depth. The recorded counts are:

| Depth | Directory entries | Fallbacks | Membership mismatches |
|---:|---:|---:|---:|
| 2 | 16 | 32,768 | 0 |
| 4 | 256 | 6,144 | 0 |
| 6 | 4,096 | 1,152 | 0 |
| 8 | 65,536 | 264 | 0 |

Across 262,144 query-depth combinations, two indexed evaluation routes produced 524,288 membership evaluations. This is a limited computational record, not an independent replication or timing benchmark. It is not rerun for this registry.

**Qualification.** Require no oracle mismatches for certified fixtures; test numerical edge cases and stale-index behavior. Measure build time, latency distribution, memory bytes, update cost and workload break-even against direct evaluation and competitive spatial indexes. Report boundary-heavy workloads separately.

**Residual / next gate.** Numerical certification, high-dimensional addressing, memory amplification and incremental invalidation. Gate I; RP-003.

## 8. RC-04 — Trajectory Channel Selection and Switching

**Proposition.** Typed channel graphs, state-aware transition qualification and forward/reverse structural queries can support process selection and switching beyond geometric membership alone.

**Boundary.** Similarity, overlap, correspondence, refinement, lineage and dependency edges do not authorize transitions. A transition edge must satisfy state, context, resource, evidence and domain guards. Reverse queries identify candidate requirements; they are not generally mathematical inverses. Budget exhaustion is not proof of infeasibility.

**Subclaims.** RC-04.a: membership and transition feasibility are separate judgments. RC-04.b: state replay can reject invalid edge compositions. RC-04.c: reverse queries may improve missing-condition discovery.

**Evidence and tests.** [TCI-007](../papers/TCI-007-Channel-Localization-Selection-and-Switching.md), [TCI-009](../papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md), [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md), [EX-007](../examples/EX-007-Channel-Selection-and-Switching-Lab.md), [EXT-001](../extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md). H-04, H-06.

**Qualification.** Compare with exhaustive finite-state search, strong planning baselines and membership-only controls. Measure false feasible paths, missed feasible paths, cost, resource use and missing-requirement discovery. Execution authorization remains a separate decision.

**Residual / next gate.** Dynamic guards, multi-subject dependencies, uncertainty, graph growth and switching stability. Gate II; RP-004 and RP-005.

## 9. RC-05 — Residual-driven Channel Evolution

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

**Proposition.** Localizing residuals before proposing reversible structural changes may preserve useful historical distinctions and reduce harmful overgeneralization relative to unconditional expansion.

**Boundary.** A residual is an observation requiring diagnosis, not proof of a new branch. Expansion, contraction, repair, refinement, split, fork, merge, defer and no change are competing operators. Snapshot restoration does not undo external actions.

**Subclaims.** RC-05.a: competing deltas can be evaluated in isolated snapshots. RC-05.b: context-aware branching can resolve some conflicts that geometry alone cannot express. RC-05.c: qualification and rollback may improve long-run evolution outcomes.

**Evidence and tests.** [TCI-008](../papers/TCI-008-Residual-Driven-Channel-Evolution.md), [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md), [EX-008](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md), [EXT-002](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md). H-05.

**Qualification.** Replay chronological evidence streams against static, unconditional expansion, full rebuild and competitive adaptive baselines. Evaluate false acceptance/rejection, retained historical performance, branch complexity, update cost and rollback consistency. Require independent qualification of routing conditions and reject stale candidate publication.

**Residual / next gate.** Drift versus noise, subject intervention, branch proliferation, merge criteria and evidence retention. Gate II; RP-006.

## 10. RC-06 — Channel-based Growing Method Intelligence

![Growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

**Proposition.** Organizing qualified method episodes into method trajectories and channels may improve method discovery, selection, composition, transfer and evolution relative to flat experience retrieval or fixed policies.

**Boundary.** Experience learning, method learning and meta-method learning are distinct. A recorded calling path does not establish a learned family of paths. Method capability boundaries require independent evidence. Recursive learning must have resource limits, termination and publication controls.

**Subclaims.** RC-06.a: method episodes can be explicitly represented with context, outcome and residual. RC-06.b: channel organization may add value beyond the same episodes in a flat store. RC-06.c: evolution policies themselves may become method-learning objects.

**Evidence and tests.** [TCI-010](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md), [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md), [EX-009](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md), [EXT-003](../extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md). H-02, H-10 and extension-local hypotheses.

**Qualification.** Hold candidate methods, experience corpus and budgets fixed when comparing flat and channel-organized retrieval. Test held-out contexts, negative transfer, counterexamples, cost and independent method correctness. Compare learned policies with strong manual and adaptive policies. Do not count a new method proposal as a successful learned method until qualified.

**Residual / next gate.** Method equivalence, composition semantics, active imitation, sparse evidence and meta-learning termination. Gate III; RP-007 and RP-008.

## 11. RC-07 — AI-Native Process Intelligence and Architectural Migration

**Proposition.** Inheritance-based migration of existing domain software through explicit method encapsulation, structural alignment and qualified orchestration may reduce integration and evolution costs while retaining domain reliability.

**Boundary.** Existing software may already be modular, adaptive and highly optimized. TCI does not replace domain expertise or establish a universal intermediate representation. Access, licensing, observability, security and authorization constrain extraction and reuse.

**Subclaims.** RC-07.a: selected existing algorithms can be encapsulated with explicit contracts. RC-07.b: a shared computing core can serve distinct domain adapters. RC-07.c: LLM-assisted orchestration plus SI qualification may provide incremental value beyond either component alone.

**Evidence and tests.** [TCI-012](../papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md), [EXT-004](../extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md). H-07. Proposed application relays: MI-SESI and AI Geometrics.

**Qualification.** Compare equivalent tasks and reliability requirements across conventional modular software, workflow engines, SI-only, LLM-only and combined approaches. Measure integration effort, maintenance, reusable code, verification cost and failure recovery. Use historical replay and shadow evaluation before authorized operational deployment. Do not infer market profitability or geological discovery success from geometric membership.

**Residual / next gate.** Adapter economics, native semantics, operational safety, proprietary assets and distribution shift. Gate III; RP-009.

## 12. RC-08 — Logical Channel Intelligence and Active Distillation

![Active channel distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

**Proposition.** Language models may acquire functional analogues of logical trajectory channel intelligence, and structured supervision of families of valid paths may improve selected reasoning and transfer capabilities beyond flat multi-path supervision.

**Boundary.** This is a hypothesis, not an established description of transformer internals. CoT text is not necessarily a faithful account of internal computation. Distillation benefits can arise from additional knowledge, tokens, format, regularization or relation information. External SI organization does not automatically alter model parameters.

**Subclaims.** RC-08.a: ordered trajectory supervision may add value beyond answer and knowledge controls. RC-08.b: diverse valid paths may support unseen-path generalization. RC-08.c: explicit channel organization may provide independent benefit. RC-08.d: boundary and switching supervision may improve method selection. RC-08.e: internal representations and causal mechanisms require separate tests.

**Evidence and tests.** [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md), [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md). H-08, H-09. Existing rationale-distillation research is indirect motivation, not proof of TCI-specific mechanisms.

**Qualification.** Compare G0 answer-only, G1 knowledge control, G2 single CoT, G3 shuffled CoT, G4 flat multi-CoT, G5 structured channels and G6 channels with boundary/switching supervision. Include format and relation-information controls, matched resources, independent symbolic oracles, held-out path families and repeated seeds. Behavioral success supports only the scoped functional claim. Representational similarity requires confound controls; causal claims require targeted interventions and alternative-mechanism tests.

**Residual / next gate.** Training budget, leakage, path faithfulness, representation alignment, metric distortion and causal identification. Gate IV; RP-010, RP-011 and RP-012.

## 13. Cross-cutting claim family: discrete–continuous perspectives

![Perspective unification](../figures/Fig-014-Discrete-Continuous-Perspective-Unification.png)

`TCI:X-DCP@1` is a cross-cutting local identifier, not a ninth program-level RC. It links RC-01, RC-03 and RC-06 to H-10. The proposition is that qualified transformations between discrete and continuous perspectives of shared structural objects can become learnable method objects. It does not assert universal mathematical equivalence or lossless transformation.

The TCI computing loop provides a concrete example: discrete passages → continuous region → discrete block index → native continuous boundary evaluation → discrete structural evolution. Each arrow has a distinct contract, assumptions and possible information loss. Compare fixed, adaptive and learned transformation policies with matched correctness requirements and resource budgets. See [TCI-011](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 14. Typed dependency and traceability graph

Dependencies are not logical implications unless explicitly proved. `uses_interface` means an engineering dependency; `motivates` means a research relationship; `tests` connects a hypothesis to a proposition; `supports` connects scoped evidence; `contradicts` records counterevidence; `refines` records a narrower proposition.

| Source | Relation | Target |
|---|---|---|
| RC-02 | uses_interface | RC-01 |
| RC-03 | uses_interface | RC-02 |
| RC-04 | uses_interface | RC-01, RC-02 |
| RC-05 | uses_interface | RC-01, RC-02, RC-03, RC-04 |
| RC-06 | uses_interface | RC-02, RC-05 |
| RC-07 | uses_interface | selected RC-01–RC-06 components |
| RC-08 | motivated_by | RC-06, X-DCP |
| X-DCP | crosscuts | RC-01, RC-03, RC-06 |

The graph is a proposed engineering dependency view. RC-08 experiments can proceed independently of a complete production TCI core. Failure of RC-08 does not invalidate RC-03. Evidence changes propagate only to claims that actually depend on the affected assumption or result.

## 15. Machine-readable record example

The following YAML is illustrative, not a published validation certificate. Null values denote missing records rather than negative results.

```yaml
schema_version: '0.1.0'
claim_id: 'TCI:RC-03'
revision: 1
release: 'v0.1.0'
lifecycle: active
kind: [mathematical, architectural, comparative]
proposition: >-
  Conservative block certificates with native fallback preserve declared
  membership semantics under stated assumptions and may reduce query cost.
scope:
  fixture: EX-005
  metric: euclidean_2d
  boundary: closed_region
  exclusions: [universal_speedup, independent_replication]
evidence:
  - ref: 'examples/EX-005-Variable-size-Block-Index-Lab.md'
    classes: [A, C]
    provenance: recorded_synthetic_experiment
    digest: null
    limitations: [no_timing_benchmark, exterior_heavy_workload]
hypothesis_refs: [H-03, H-10]
qualification:
  overall: not_evaluated
  scoped_fixture: supported_within_scope
  independent_replication: not_evaluated
  comparative_efficiency: not_evaluated
  evaluator_ref: null
  policy_ref: null
relay_refs: [RP-003, RP-013]
lineage:
  parent: null
  supersedes: null
```

A production registry should require immutable artifact digests, exact evidence locators, evaluator identity or reproducible evaluator version, timestamps, policy versions and signed approvals where appropriate. The illustrative record deliberately leaves unavailable values null.

## 16. Evidence admission and Two-Ways CCC

Forward research queries start with a claim and retrieve assumptions, tests, evidence, counterevidence and unresolved residuals. Reverse research queries start with a desired qualification and identify missing evidence, necessary tests, competing explanations and candidate methods for obtaining evidence. Reverse queries propose requirements; they do not manufacture supporting observations.

Admit evidence only after checking provenance, claim revision, scope, independence, method, data partition, reproducibility and limitations. Record rejected evidence and the reason for rejection. A failed experiment may be valid evidence against a claim. Evidence quality and whether it supports the proposition are distinct judgments.

## 17. CDE-governed claim evolution

A research residual may reveal an invalid assumption, missing evidence, contradictory result, overly broad proposition, weak baseline or ambiguous terminology. Localize it before changing the registry.

1. Record the observation and affected claim revision.
2. Propose competing deltas: clarify, narrow, split, revise, defer, withdraw or retain unchanged.
3. Stage a candidate revision without overwriting the active record.
4. Qualify the change using independent evidence and check affected dependencies.
5. Publish a new immutable revision only after approval; preserve the previous record and negative results.
6. Reopen or restore a prior proposition as a new revision if justified; never erase the intervening evidence history.

For example, if RC-03 shows no speed advantage under boundary-heavy workloads, retain its scoped correctness result, narrow the efficiency proposition and register the workload as a capability-boundary residual. Do not reinterpret the failed speed test as success. This is an illustrative evolution scenario, not an observed result.

## 18. Registry acceptance and release discipline

Before a registry revision is accepted, verify unique identifiers, resolvable references, immutable revision history, explicit assumptions, testable contingent propositions, scoped evidence, counterevidence retention and separation of qualification from lifecycle. Check that every H-01–H-10 has at least one claim link and that every active RC has a next qualification step. Cross-check relay identifiers against the open-residual inventory. A broken link is a documentation residual, not evidence of scientific failure.

Gate I prioritizes RC-01–RC-03. Gate II adds RC-04–RC-05. Gate III evaluates RC-06–RC-07 and X-DCP. Gate IV investigates RC-08 and further X-DCP questions. RP-013 supports evidence governance and independent replication across all gates. These are proposed priorities, not completion statements or a schedule.

## 19. Open research relay

The registry itself creates research questions: how to express claim equivalence across repositories; how to preserve evidence identity across forks; how to qualify automated claim localization; how to propagate counterevidence without overgeneralization; how to represent disagreement among independent evaluators; and how to learn better research methods from historical qualification episodes.

A lightweight Markdown registry is sufficient for v0.1.0. Future relays may implement a SQL-backed or graph-backed registry, typed query interfaces and CDE transactions. Automation must not silently promote claims, discard negative evidence or substitute model-generated judgments for independent validation.

## 20. Conclusion

TCI v0.1.0 registers a research program rather than a completed intelligence system. Its claims range from established mathematical ingredients and scoped computational evidence to open architectural and mechanistic hypotheses. Their identities and boundaries should remain explicit as the program grows.

**A structural claim should be an addressable, qualifiable and evolvable research object. Its evolution must preserve the evidence that made the evolution necessary.**

Return to [README](../README.md) or continue through the [validation roadmap](MVP-VALIDATION-ROADMAP.md).
