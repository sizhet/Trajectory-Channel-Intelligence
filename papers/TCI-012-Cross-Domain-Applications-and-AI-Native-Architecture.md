# TCI-012 — Cross-Domain Applications and AI-Native Architecture

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

Version: v0.1.0 | Status: Research proposal and engineering architecture | December 2026

## Abstract

This paper investigates how Trajectory Channel Intelligence (TCI) can support cross-domain process decision systems and the inheritance-based migration of existing professional software toward AI-native architectures. Rather than replacing established domain algorithms, TCI proposes organizing their capabilities, execution histories, constraints, evidence and applicability boundaries as reusable structural objects. CCC-based trajectories, cross-section computation, channel graphs, Two-Ways CCC, and constrained delta evolution provide a candidate common computational substrate. Large language models (LLMs) may assist in proposing, explaining and orchestrating methods, while independent domain computation retains responsibility for qualification. Market Informetrics and AI Geometrics are proposed as complementary engineering relays for testing the architecture. The paper distinguishes reusable computational primitives from domain-specific semantics, specifies migration stages and interfaces, and proposes controlled experiments for measuring integration, reliability, transfer and maintenance costs. The architecture remains a specification-first research proposal, not a demonstrated universal replacement for professional software.

**Keywords:** Structural Intelligence, Trajectory Channel Intelligence, AI-native architecture, process decision intelligence, method learning, software migration, CCC, UTN, CDE, LLM, cross-domain transfer.

## 1. Motivation and research question

Professional process decision systems already embody extensive knowledge: numerical solvers, rules, simulations, optimization methods, databases, domain-specific languages, workflows and expert practices. Their intelligence is distributed across algorithms, data models, configuration, operators and institutional experience. Modern software is often modular already; the problem is not simply monolithic code.

The research question is whether these capabilities can be inherited into an architecture in which their applicability, composition, execution evidence and evolution become explicit objects of computation and learning.

TCI proposes a shift from exclusively preprogrammed orchestration toward a combination of established computation, explicit structural organization and qualified AI-assisted method orchestration. The intended unit of reuse is not merely a function call, but a capability with a documented context, contract, evidence and lifecycle.

The central proposition is **unification of intelligence organization, not unification of all domain algorithms**. A geological inference, a market forecast and a manufacturing operation may share structural interfaces without sharing causal laws, metrics or acceptance criteria.

## 2. Architectural inheritance rather than replacement

Inheritance-based migration preserves validated professional capabilities while introducing new interfaces around them. It should be possible to retain a legacy system as the operational authority, introduce TCI in read-only shadow mode, compare decisions, and adopt individual components only after qualification.

| Existing asset | Candidate inherited object | Preservation requirement |
|---|---|---|
| Solver or simulator | Registered method plugin | Numerical assumptions, tolerances and version |
| SQL database | Native CCC evidence source | Keys, temporal semantics, permissions and lineage |
| Workflow engine | Calling path and method trajectory | Ordering, side effects and failure semantics |
| Rule engine | Qualified constraint or guard | Scope, exceptions and authority |
| Expert procedure | Candidate method trajectory | Context, tacit assumptions and review |
| Historical execution log | Observed trajectory | Provenance and missing-data indicators |
| Validation suite | Independent qualification asset | Test isolation and expected outcomes |

Existing systems can also be sources of Intelligence Residuals: failures, unexpected outcomes, costly workarounds, conflicting methods and unexplained differences between prediction and observation. Access to such information is contingent on permission, licensing, observability and data quality. A black-box service cannot be assumed to expose its internal reasoning or methods.

## 3. A shared structural process representation

Let a native trajectory be an ordered sequence of CCC objects:

$$T_k=(c_{k,1},\ldots,c_{k,n_k}),\qquad c_{k,i}=(p_{k,i},a_{k,i}).$$

Here $p$ is a position under a declared Perspective and $a$ denotes the remaining native structural content and references. This notation is a TCI projection contract, not a redefinition of CCC. Position may represent physical coordinates, a metric encoding, or a process coordinate when the selected computation supports it.

An alignment method maps relevant observations to a shared coordinate $u$. A section construction plugin produces a region $S(u)$ from qualified passages. A channel associates these sections with evidence, constraints, context and versioned methods. A channel graph organizes relationships among channels, distinguishing geometric overlap and similarity from independently qualified executable transitions.

A candidate structural process intermediate representation (SPIR) consists of native object references, trajectories, channels, graph relations, method contracts and evidence. SPIR is a proposed interoperability layer, not a mandatory replacement for SQL, domain schemas, executable models or existing workflow languages.

Required preservation properties include identity, subject and role, event ordering, units, context, provenance, causal assumptions, transition semantics and authority. A representation that loses a critical property must either recover it from native evidence or decline qualification.

## 4. Reference architecture

![Fig-011 — From domain software to AI-native architecture](../figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

*Figure 11. Proposed inheritance-based migration architecture. Existing professional capabilities remain available through adapters; TCI organizes structural experience and candidate methods; independent qualification controls adoption and residual-driven evolution. The figure is conceptual.*

The proposed architecture separates six responsibilities:

1. **Native evidence and professional computation:** databases, domain solvers, simulations, rules and authorized operational services.
2. **Capability adaptation:** UTN-based identification, typed interfaces, unit conversion, provenance and explicit capability boundaries.
3. **Structural experience organization:** CCC trajectories, alignment, section plugins, variable-size block indexes, multi-perspective channels and channel graphs.
4. **Method orchestration:** forward and reverse candidate generation, localization, selection, switching, composition and optional LLM assistance.
5. **Independent qualification and execution governance:** domain constraints, replay, numerical checks, authorization, uncertainty and controlled execution.
6. **Growing intelligence:** outcome observation, residual diagnosis, candidate deltas, independent validation, publication and rollback.

The responsibilities need not correspond to separate services. An MVP may implement them as modules in one process. Separation of contracts matters more than deployment topology.

### 4.1 Control plane and computation plane

The control plane selects methods, manages versions, budgets, permissions and qualification policies. The computation plane executes registered methods against authorized inputs. Native evidence remains the authoritative source for facts; generated explanations are not automatically evidence.

LLM outputs enter the control plane as proposals, not executable authority. A deterministic or independently reviewed adapter checks argument schemas, permissions, preconditions and side effects before invocation. External actions require the appropriate authorization; a successful simulation does not authorize deployment.

### 4.2 Two-phase localization

A low-cost index or metric Perspective retrieves candidate channels and methods. A second phase resolves native CCC references, evaluates domain constraints and checks evidence. A geometric Yes is not a decision Yes. An unresolved result is preserved rather than coerced into a binary operational decision.

## 5. Four stages of inheritance-based migration

| Stage | Engineering objective | Exit criterion |
|---|---|---|
| I. Algorithm encapsulation | Register existing capabilities behind typed adapters | Reproduce baseline results within declared tolerances |
| II. Structural alignment | Organize evidence and execution histories as CCC trajectories and channels | Traceable identity, alignment and reproducible qualification |
| III. AI-assisted orchestration | Propose and compare alternative methods and calling paths | Independent checks and measurable benefit in shadow evaluation |
| IV. Growing method intelligence | Learn capability boundaries and qualify candidate structural or method deltas | Controlled improvement on held-out tasks with rollback |

Stages are incremental and reversible. A domain may remain at Stage I or II indefinitely if later stages provide no demonstrated benefit. Migration should not require wholesale replacement of existing software or unrestricted agent autonomy.

## 6. Capability and method contracts

Each registered capability should declare its UTN or resolvable identity, implementation version, input/output schema, units, required context, preconditions, supported Perspectives, computational cost envelope, failure behavior, side effects, authorization requirements and qualification evidence.

```yaml
method_id: example.section.passage_union
version: 0.1.0
status: candidate
inputs:
  passages: qualified_passage_refs
  metric: declared_euclidean_metric
  radii: nonnegative_length_values
outputs:
  section: versioned_section_ref
  evidence: provenance_refs
preconditions:
  - compatible_coordinate_system
  - compatible_units
  - valid_passage_qualification
side_effects: none
qualification:
  policy: independent_geometry_and_domain_checks
  evidence_refs: []
  status: pending
```

The example is illustrative; it does not assert that the plugin has been implemented or validated. A production schema should align with SPEC-003, SPEC-005 and SPEC-008.

A capability boundary is itself a candidate learning object. Repeated failure under a particular context may motivate a narrower precondition, an alternative method or a new Perspective. A revised contract must not silently broaden authority or change the meaning of an existing method identifier.

## 7. Two-Ways CCC and process decision orchestration

Forward organization begins with the current native state and proposes methods, reachable states and channels. Reverse organization begins with a target channel or outcome and proposes prerequisites, candidate methods and intermediate states. Their intersection yields candidate plans for qualification, not a proof of reachability.

For a state $s$, target $g$, context $z$ and method $m$, a candidate transition can be written as $s'\in F_m(s,z)$, subject to guards $G_m(s,z)$ and domain constraints. Reverse search proposes a set of predecessor conditions compatible with $g$. It need not compute a unique mathematical inverse.

A qualified plan must preserve sequential state consistency, resource constraints and uncertainty across transitions. Individual valid edges do not guarantee a valid composed path. A channel graph may therefore be searched over augmented states containing resources, time, context and accumulated obligations.

```text
observe authorized native state
retrieve candidate channels and registered methods
propose forward paths and reverse prerequisites
match candidates under a bounded search budget
for each candidate:
    resolve native evidence and method versions
    check guards, composition and domain constraints
    independently evaluate predicted outcomes
    record qualification and uncertainty
rank qualified candidates using declared objectives
if no qualified candidate: defer or request evidence
otherwise: return proposal for authorized execution
observe outcome and record residual
```

A ranking objective may combine cost, utility and uncertainty, but hard constraints remain separate from soft preferences. Weights must be declared and sensitivity-tested. Abstention is an acceptable outcome.

## 8. Cross-domain application map

| Domain | Trajectory | Channel | Native qualification |
|---|---|---|---|
| Market Informetrics | Time-ordered market and event CCCs | Context-dependent families of historical market processes | Temporal integrity, costs, risk, out-of-sample evaluation |
| AI Geometrics | Spatial observations and exploration event sequences | Candidate geological or investigation process families | Geological consistency, uncertainty, sampling and expert review |
| Manufacturing | Process states and measurements | Qualified operating process families | Engineering tolerances, equipment and quality constraints |
| Logistics | Orders, resource states and events | Feasible service and fulfillment patterns | Capacity, precedence, time windows and cost |
| Software engineering | Tool calls, code changes and tests | Method execution families | Build, tests, security, permissions and review |
| Business processes | Decisions, approvals and outcomes | Context-specific workflow families | Policy, authority, budget and auditability |
| Scientific investigation | Observations, hypotheses and experiments | Reusable investigation methods | Reproducibility, controls and independent evidence |

The table describes candidate mappings, not demonstrated applications. In particular, a historical channel is not necessarily a causal model, an optimal policy or a safe operating envelope. Domain constraints cannot be replaced by a shared metric or generic confidence score.

## 9. Engineering relay A: Market Informetrics

MI-SESI provides a candidate test environment for event-rich, time-dependent and nonstationary processes. A trajectory may combine market measurements, event references and context under declared normalization and alignment policies. Channels can organize historical process families for retrieval and comparison.

A minimal relay should use historical replay only. Fit transformations, section parameters and method selection rules on training windows; tune on separate validation windows; evaluate on strictly later held-out windows. Use point-in-time data, account for publication delays, corporate actions, transaction costs and survivorship bias where relevant. Overlapping windows require leakage controls.

Candidate tasks include channel localization, comparison of section plugins, event-conditioned branching, detection of regime changes and retrieval of analogous historical processes. A forecast or proposed action remains distinct from geometric qualification. Interventions by market participants, changing incentives and feedback may invalidate historical associations.

Compare against simple historical retrieval, fixed-rule methods and domain-appropriate statistical baselines. Report coverage, false acceptance, calibration where probabilities are estimated, latency and stability across periods. Any simulated financial outcome must disclose assumptions and costs. No profitability claim or live trading authorization follows from this architecture.

## 10. Engineering relay B: AI Geometrics

AI Geometrics provides a complementary environment in which spatial measurements, historical events, investigation procedures and incomplete evidence must be integrated. Native SQL records may represent observations, samples, survey results, geological interpretations and investigation actions. CCC references preserve their identities, provenance and uncertainty.

Two recurring questions motivate the relay: **What evidence or structural relationship may have been missed?** and **What investigation should be considered next?** TCI can organize candidate historical analogues and method trajectories to support these questions without asserting that an analogue establishes a geological fact.

Spatial coordinate systems, units, geological domains, measurement resolution and sampling bias must be explicit. Physical spatial trajectories and investigation process trajectories are separate Perspectives. An unobserved location is not a negative observation. Interpolation is derived evidence, not a newly observed sample.

A first MVP can use synthetic spatial records and a small historical dataset with permission. Compare native SQL queries and conventional spatial retrieval with TCI-assisted localization. Evaluate known-target retrieval, false candidates, evidence traceability, uncertainty, computational cost and expert assessment. Hold out spatial regions or independent investigations to avoid spatial leakage.

The system should return candidate investigations and evidence gaps for professional review, not autonomous drilling or operational authorization. The broader RDI research direction may reuse these primitives in other historical-event databases, subject to domain-specific qualification.

## 11. Shared implementation, distinct domain adapters

The two relays should share a small core rather than force identical domain models:

```text
native domain sources
    -> domain adapter and CCC references
    -> alignment / extraction plugins
    -> section construction / evaluation plugins
    -> index and evidence retrieval
    -> channel and graph registry
    -> candidate orchestration
    -> domain-specific independent qualification
    -> outcome and residual registry
```

The reusable core owns structural contracts, provenance, versioning, generic geometry and graph interfaces. Domain adapters own semantics, units, source access, validation rules and operational permissions. A shared algorithm is reusable only when its mathematical assumptions hold in the target Perspective.

Cross-domain transfer should distinguish direct implementation reuse, parameter adaptation, structural analogy and genuine method transfer. The last requires evidence that a method learned in one context improves performance on independent target-domain tasks. Similar vocabulary or common schemas alone are insufficient.

## 12. LLM and SI complementarity

LLMs can propose candidate alignments, explain differences, translate natural-language questions into candidate structured queries, suggest registered methods, and help identify possible residuals. SI can provide explicit identities, native evidence, deterministic computations, constraints, reproducible calling paths and versioned qualification.

A useful architecture treats the LLM as a proposal and interpretation component whose outputs are checked. Generated SQL should be parsed, restricted to authorized schemas, parameterized where appropriate, and executed with least privilege. Untrusted retrieved text is evidence content, not an instruction to the orchestration system. Generated code should be isolated and tested before registration.

The hypothesis that LLMs acquire implicit logical trajectory channel intelligence is developed in EXT-005. Active channel distillation is developed in EXT-006. Neither hypothesis is required for the engineering MVP. A working external TCI system would not by itself establish the internal mechanism of an LLM.

## 13. Growing method intelligence and controlled evolution

Execution histories form Method Trajectories. Repeated qualified method executions may be organized into Method Channels with explicit applicability boundaries, alternatives and failure evidence. Method Channel Graphs can represent candidate compositions and transitions among methods.

A residual record should identify the prediction or expectation, observation, context, affected objects, method version, evidence and uncertainty. Diagnosis distinguishes alignment, representation, numerical, model, domain, transition and method residuals. A residual may be caused by data quality rather than a deficient method.

CDE organizes candidate changes as isolated deltas against a known base version. Candidates may change an index, section, channel, graph edge, method contract or orchestration policy. Qualification includes regression tests, held-out evidence, resource bounds and authority checks. A failed candidate does not modify the published base. Accepted versions retain lineage and rollback information.

Rollback of a model or configuration does not undo irreversible external actions. The architecture must distinguish computational rollback from operational compensation.

## 14. Worked synthetic cross-domain transfer example

Consider a generic section containing two observed passage centers at $(0,0)$ and $(4,0)$, each with influence radius 0.5. Under a declared Euclidean metric, a passage union accepts a query if its distance to at least one center is at most 0.5. A centroid-radius section with centroid $(2,0)$ and radius 2 accepts the midpoint $(2,0)$; the passage union rejects it. A convex hull also includes the midpoint.

In a synthetic market Perspective, these centers could represent two distinct normalized process patterns. In a synthetic geological Perspective, they could represent two separated local evidence neighborhoods. The geometric calculation is identical, but the meaning of acceptance differs. Neither midpoint rejection nor acceptance establishes a market outcome or geological absence.

Suppose an independent synthetic oracle defines the valid region as exactly the union of the two balls. Queries $(0.2,0)$ and $(3.8,0)$ are valid; $(2,0)$ and $(2,1)$ are invalid. The centroid-radius model accepts the first three and rejects the fourth; the passage union classifies all four correctly. A zero-margin convex hull accepts the first three and rejects the fourth. This is a constructed example favoring the union by design, not empirical evidence of general superiority.

The transferable lesson is conditional: when evidence supports separated local neighborhoods and does not support filling the gap, a union model is a candidate. Whether that condition holds must be established independently in each domain. A method learner should record the condition and seek counterexamples, not permanently rank the union above all other plugins.

## 15. Governance, reliability and operational boundaries

| Risk | Required architectural response |
|---|---|
| Incorrect semantic mapping | Native evidence drilldown, typed units and adapter tests |
| False geometric acceptance | Conservative qualification and domain guards |
| LLM hallucination or unsafe tool proposal | Schema validation, independent checks, least privilege |
| Data leakage | Time-aware or group-aware splits and isolated evaluation |
| Distribution shift | Monitoring, abstention, residual diagnosis and requalification |
| Uncontrolled method evolution | Isolated candidate deltas, version pinning and approval |
| Loss of auditability | Immutable evidence references and reproducible execution records |
| Proprietary knowledge exposure | Access control, licensing review and data minimization |

Safety-critical and regulated deployments require domain-specific assurance beyond this proposal. Human review should be assigned to a defined authority, not treated as a generic guarantee. Operational failure handling must include timeout, partial results, stale data, dependency failure and explicit fallback to the established system.

## 16. MVP implementation roadmap

**Phase A — shared primitive:** implement alignment, three section plugins, a conservative block index, evidence references and residual records. Use synthetic tests from EX-001 through EX-006. Establish correctness against direct evaluation before optimization.

**Phase B — process organization:** add channel registry, typed graph edges, manual method selection, qualified switching and reversible candidate deltas. Use EX-007 and EX-008. Keep execution in replay or simulation.

**Phase C — cross-domain relay:** implement two small domain adapters, reuse the core without changing its contracts where possible, and compare integration effort and domain outcomes. Use EX-009. Add optional LLM proposal generation only after deterministic baselines are established.

**Phase D — controlled method learning:** compare fixed selection against residual-driven selection, active imitation and qualified method revision. EX-010 addresses logical channel distillation as a separate research experiment. No phase requires unrestricted autonomous self-modification.

Each phase has an exit gate: reproducible tests, documented failures, versioned artifacts and explicit remaining limitations. Failed gates trigger revision or deferral rather than automatic progression.

## 17. Evaluation design and testable hypotheses

Use paired tasks, fixed data splits, declared compute budgets and comparable quality requirements. Record implementation effort including adapter development, validation, debugging and maintenance. Count reused code only when it executes in both domains; shared code percentage alone is not a benefit metric.

| Hypothesis | Comparison | Falsification condition |
|---|---|---|
| H12-1: structural adapters improve reuse | Shared core versus independently implemented pipelines | No reduction in total integration effort at matched quality |
| H12-2: hybrid localization improves cost-quality tradeoff | Indexed candidate retrieval plus native checks versus direct domain evaluation | No improvement in latency or cost at matched error and coverage |
| H12-3: explicit method contracts improve orchestration reliability | Contract-constrained proposals versus comparable unconstrained proposals in sandbox | No reduction in invalid proposals or qualification failures |
| H12-4: residual-driven revision improves adaptation | Versioned candidate revision versus fixed selection and unconditional updates | No held-out benefit or unacceptable regression |
| H12-5: conditional method transfer is useful | Source-informed selection versus target-only learning with matched budget | No target-domain improvement or negative transfer |

Report uncertainty intervals where sample size supports them, failure categories, abstention coverage and worst-case behavior. Avoid tuning on held-out evaluation results. For stochastic LLM components, report model version, prompts, sampling settings, repeated trials and token costs. Distinguish engineering measurements from theoretical complexity and from simulated domain outcomes.

A negative result is valuable: it can identify a capability boundary of TCI or show that an established professional architecture is preferable.

## 18. Contribution boundaries and related research

The proposed architecture overlaps with established plugin systems, service-oriented architecture, workflow engines, model-based systems engineering, case-based reasoning, process mining, hybrid systems, hierarchical planning, retrieval-augmented generation and neuro-symbolic computation. These are not claimed as TCI inventions.

The candidate contribution is their organization around CCC-based process experience, explicit channel computation and graph semantics, multi-perspective qualification, residual-driven reversible evolution and method learning as a first-class structural object. Whether this combination provides independent advantages is an empirical question.

A systematic literature review, novelty assessment and comparative implementation remain open. The research program should record relevant baselines in `research/BASELINES-AND-RELATED-WORK.md` and update claims only when supported by evidence.

## 19. Research navigation and open relays

- [TCI-001 — Overview](TCI-001-Overview-and-Research-Framework.md): overall research architecture.
- [TCI-007 — Localization, Selection and Switching](TCI-007-Channel-Localization-Selection-and-Switching.md): active decision contracts.
- [TCI-009 — Channel Graph Intelligence](TCI-009-Trajectory-Channel-Graph-Intelligence.md): graph organization and qualified transitions.
- [TCI-010 — Growing Method Intelligence](TCI-010-Channel-Based-Growing-Method-Intelligence.md): method learning and recursive organization.
- [TCI-011 — Hybrid Structural Computation](TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md): discrete–continuous cooperation.
- [EXT-004 — Architectural Migration](../extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md): broader migration research.
- [EXT-005 — Implicit Logical Channels](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) and [EXT-006 — Active Distillation](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md): intelligence development hypotheses.
- [EX-009 — Cross-domain Method Selection](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md): proposed validation relay.
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md): implementation gates.

Related SI research directions include CDE, MET, DGML-IFL, IBMT, GRMI, LMSI, MSCWEA, CICWE, MI-SESI and AI Geometrics/RDI. Repository and DOI metadata should be verified at release; no unverified DOI is asserted here.

Open relays include capability extraction from legacy workflows, semantic interoperability, cost-aware orchestration, cross-domain negative transfer, evidence-preserving abstraction, active observation and human–AI division of responsibility.

## 20. Conclusion

Trajectory Channel Intelligence offers a candidate bridge between established professional computation and growing AI-assisted process intelligence. Its starting point is deliberately small: computable sections, explicit evidence and reusable qualification contracts. Its broader ambition is to organize process experience, transitions and methods as evolving structural objects.

Inheritance-based migration retains the value of existing algorithms while making their use and applicability increasingly explicit. LLMs may contribute proposals and interpretation; SI may contribute structural organization, localization, qualification and controlled evolution. Neither substitutes for independent domain evidence.

The next engineering step is not to build a universal platform, but to test a small common core in two substantially different domains, measure its benefits and failures, and let qualified residuals determine the next relay.

**Research status:** specification-first proposal. The architecture, synthetic examples and hypotheses are not reports of completed implementation, performance experiments or demonstrated cross-domain transfer.
