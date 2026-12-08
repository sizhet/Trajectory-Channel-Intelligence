# EXT-004 — From Domain Software to AI-Native Structural Process Intelligence

**Research program:** Trajectory Channel Intelligence (TCI)  
**Version:** v0.1.0  
**Status:** Exploratory research extension; specification-first engineering relay  
**Scope:** Inheritance-based migration, reusable computing primitives, structural process representation, and growing method intelligence

## Abstract

Professional process analysis and decision systems embody decades of domain knowledge, numerical methods, operational rules, and engineering validation. The emergence of large language models (LLMs) creates an opportunity to reorganize these assets without discarding their established capabilities. This extension proposes inheritance-based migration toward AI-native structural process intelligence: encapsulate existing algorithms, align their structural inputs and outputs, enable evidence-governed method orchestration, and progressively learn method selection and evolution from qualified experience. Trajectory Channel Intelligence (TCI) supplies candidate primitives for representing historical and prospective processes, localizing experience, qualifying candidate paths, and organizing method trajectories. The proposed architecture preserves domain-specific semantics, causal assumptions, constraints, and execution authority. Its potential benefits in reuse, transfer, maintenance, and intelligence growth remain empirical questions rather than demonstrated results.

## 1. Motivation: inherit rather than replace

Existing professional software is an intelligence asset. Its value includes not only executable code but also the accumulated decisions that determined which algorithms to implement, when to apply them, what assumptions they require, and how to verify their results.

Many contemporary systems already employ modular services, plugins, workflows, optimization engines, and machine learning. The migration proposed here therefore does not presume that all conventional software is monolithic or static. It asks whether the organization of professional methods can become more explicit, transferable, and incrementally learnable.

A large hand-engineered application may contain both reusable computational kernels and tightly coupled domain-specific orchestration. The latter can be expensive to adapt when contexts, goals, or available methods change. An AI-native architecture should preserve reliable kernels while exposing the conditions under which their composition is appropriate.

> Unify the organization of intelligence, not the algorithms of every professional domain.

![Inheritance-based migration toward AI-native structural process intelligence](../figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

*Figure 11. Proposed migration architecture. The figure describes a research direction, not an implemented production system.*

## 2. What AI-native means in this extension

AI-native is used here as an architectural research term, not a product certification. It denotes a system in which methods and their applicability can be represented, addressed, selected, qualified, and revised as first-class objects.

| Capability | Conventional implementation may provide | Proposed additional research target |
|---|---|---|
| Computation | Validated domain algorithms | Explicit reusable method contracts |
| Orchestration | Workflows and dynamic search | Evidence-governed method proposals and composition |
| Knowledge | Rules, databases, models | Linked structural evidence and method capability boundaries |
| Adaptation | Configuration, retraining, software updates | Residual-localized, reversible structural evolution |
| Transfer | Libraries, APIs, engineering integration | Qualified transfer of methods and learning mechanisms |

These are complementary capabilities. An LLM interface alone does not establish AI-native intelligence, and explicit structural organization alone does not establish autonomous learning.

## 3. The four-stage migration model

### 3.1 Algorithm Encapsulation

Wrap an existing computational capability with a versioned contract. Preserve the original numerical semantics, validation tests, units, tolerances, failure behavior, licensing constraints, and side effects.

A wrapper should declare input and output schemas, supported contexts, hard preconditions, known limitations, resource costs, and whether execution changes external state. An opaque solver can remain opaque if its interface and evidence are adequate; source-code access is not a universal prerequisite.

### 3.2 Structural Alignment

Map domain objects into shared CCC-based representations and UTN-addressable identities where useful. Retain native evidence and explicit links to the original objects. Align trajectories using domain-appropriate time, distance, progress, event, or logical coordinates rather than assuming that equal sample indices correspond.

Structural alignment is not semantic equivalence. A market event and a geological observation can share an occurrence interface without sharing a causal model or metric.

### 3.3 AI-assisted Method Orchestration

An LLM may propose candidate methods, calling paths, adapters, or missing prerequisites. A structural orchestration layer localizes candidates, checks applicability, evaluates constraints, and records evidence. Deterministic solvers and professional validators remain authoritative within their declared scope.

The LLM is a proposal and interpretation component, not an automatic execution authority. The orchestrator must support abstention, bounded search, and escalation to a domain expert.

### 3.4 Growing Method Intelligence

Record qualified method episodes, failures, counterexamples, resource costs, and outcomes. Organize comparable episodes as candidate Method Trajectory Channels. Use localized residuals to propose changes to method selection, composition, capability boundaries, or structural representations. Apply independent qualification before publication through Constrained Delta Evolution (CDE).

The four stages need not be completed in a single project. A useful MVP can stop at encapsulation and explicit manual selection.

## 4. Structural Process Intermediate Representation (SPIR)

SPIR is a proposed intermediate representation, not an established standard. Its purpose is to preserve enough process semantics for reusable TCI operations without flattening professional knowledge into a universal vector space.

The candidate organization is:

```
Native domain evidence
  -> CCC occurrences and typed relationships
  -> ordered or partially ordered trajectories
  -> aligned trajectory bundles
  -> qualified channel representations
  -> typed channel graphs
  -> method trajectories and method channels
```

Each process occurrence should retain identity, subject, time or ordering, native state reference, context, units, perspective, provenance, and applicable constraints. Transition objects additionally retain source and target state semantics, guards, effects, uncertainty, and authorization requirements. Goals and outcomes are distinct from observed states.

A process need not be linear. Concurrent events, partial orders, feedback loops, and branching alternatives require explicit representations. A linear trajectory may be a selected view of such a process rather than its complete native structure.

A metric embedding is a derived perspective. It must not erase the evidence needed to evaluate logical, causal, temporal, or professional constraints. If no defensible metric or alignment exists, the relevant geometric plugin should return unsupported rather than manufacture a distance.

## 5. Reusable TCI computing primitives

| Primitive | Shared function | Domain responsibility |
|---|---|---|
| Alignment | Establish comparable process coordinates | Define meaningful correspondence |
| Cross-section extraction | Derive passages at selected coordinates | Validate interpolation assumptions |
| Construction | Build candidate experience regions | Choose admissible region semantics |
| Variable-size Block Index | Accelerate conservative localization | Specify metric, units and tolerance |
| Qualification | Separate membership, evidence and domain validity | Supply professional validators |
| Channel Graph | Represent typed relations and transitions | Establish reachability and effects |
| Two-Ways CCC | Explore forward candidates and reverse requirements | Validate feasibility and causal assumptions |
| CDE | Stage, qualify, publish and restore structural changes | Set acceptance and governance policy |

The initial construction family comprises centroid-radius, observed-passage union, and convex construction. These are familiar geometric algorithms; the proposed research contribution is their organization within an open, evidence-governed method architecture.

A geometric membership result is neither a professional recommendation nor authorization to act. A graph edge expressing similarity or overlap is not an executable transition.

## 6. Existing software as an Intelligence Residual Source

Existing software can reveal valuable method knowledge through documented workflows, test cases, solver traces, configuration histories, expert explanations, and failure reports. These are potential Intelligence Residual Sources: they expose what a new representation or method registry fails to capture.

A practical extraction workflow is:

1. Identify a bounded professional capability and its validated operating scope.
2. Record permitted observations of inputs, outputs, configuration, and failure modes.
3. Propose explicit method contracts and applicability conditions.
4. Compare wrapper behavior against native reference results.
5. Record mismatches as residuals and localize them before proposing changes.
6. Admit only independently qualified claims into the method registry.

Black-box observations may underdetermine the original algorithm. Behavioral imitation is not proof of implementation equivalence. Access rights, intellectual property, confidentiality, and contractual restrictions govern what can be extracted or transferred. Where access is restricted, use authorized interfaces and independently constructed tests.

## 7. Method registry and capability boundaries

A method asset is more than a callable function. It includes identity and version, input/output semantics, hard preconditions, supported perspectives, empirical evidence, counterexamples, unknown regions, resource requirements, side effects, and lineage.

```yaml
method_id: tci.passage_union
version: 0.1.0
family: cross_section_construction
input_contract: qualified_passages_with_metric_and_radius
output_contract: versioned_candidate_region
hard_preconditions:
  - compatible_coordinate_system
  - nonnegative_radius
  - declared_metric
capability_boundary:
  supported: [finite_euclidean_ball_union]
  unsupported: [implicit_causal_inference]
  unknown: [target_domain_generalization]
evidence_refs: []
qualification_status: not_evaluated
external_side_effects: none_declared
```

This illustrative record is not a registered or validated method. Implementations should reconcile field names with [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md).

Method selection first checks hard applicability and evidence requirements, then compares qualified candidates using domain-defined objectives. Accuracy, latency, memory, integration effort, and maintenance cost may conflict. A single weighted score should not silently override a hard constraint.

## 8. Two-Ways CCC and active process preparation

Forward computation starts from a current state, available resources, and applicable methods to generate candidate process paths. Reverse computation starts from a target claim and derives candidate prerequisites, missing observations, or alternative methods.

Reverse computation is not necessarily an inverse function. It may produce multiple sufficient condition sets, necessary conditions that are not sufficient, or unresolved requirements. Forward replay and independent validation are required before a proposed path is accepted.

This creates a possible active preparation loop: identify a missing prerequisite, propose an authorized observation or preparation action, collect evidence, and requalify the candidate path. The ability to describe a prerequisite does not establish the ability or authority to satisfy it.

## 9. LLM and SI: complementary responsibilities

LLMs may contribute language interpretation, candidate method discovery, analogy, code proposals, and implicit method experience. SI contributes explicit structural organization, addressable evidence, deterministic computation where appropriate, and governed evolution.

A proposed interaction is:

```
Domain request -> LLM interpretation and proposals
               -> SI localization and method registry
               -> domain solver / validator
               -> qualified result or abstention
               -> outcome observation and residual localization
               -> candidate method or structure update
```

The LLM may also receive qualified counterexamples and method records as context or training material. Updating an external SI registry does not automatically update LLM parameters. Any fine-tuning or distillation is a separate, controlled operation.

The hypothesis that LLMs already possess implicit logical trajectory channel intelligence is developed in [EXT-005](EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md). The migration architecture does not depend on that hypothesis being true.

## 10. Two cross-domain graduation projects

### 10.1 Market Informetrics (MI-SESI)

A market adapter may express event sequences, normalized trajectories, candidate regimes, and historical decision outcomes. TCI can provide alignment, channel localization, and method comparison. The adapter must preserve temporal availability of information, market context, transaction costs, and subject intervention assumptions.

A historically occupied region does not establish predictive validity or profitable execution. Use chronological holdouts, prevent look-ahead leakage, and distinguish historical replay from live outcomes. Changes in market behavior may require new contexts or methods rather than wider channels.

### 10.2 AI Geometrics / RDI

A geometrics adapter may express historical observations, spatial structures, observation sequences, and candidate exploration paths. TCI can support experience localization and reverse requirement discovery: what evidence might be missing, and what observation could discriminate among competing interpretations?

Spatial proximity does not establish geological continuity or resource presence. Domain-specific geological constraints, sampling bias, coordinate reference systems, uncertainty, and expert review remain essential. Suggested observations must be distinguished from completed observations and validated discoveries.

### 10.3 Shared core, independent validation

Both projects should initially reuse the same versioned construction, indexing, evidence, and method-selection interfaces where their contracts fit. Each retains independent adapters and qualification policies. A failure to reuse a component is itself useful evidence about the boundary of the proposed common architecture.

## 11. Analytical cross-domain transfer fixture

Consider two observed passages at (-2, 0) and (2, 0), with extension or local radius 0.5. Compare a centroid-radius disk, a union of two local disks, and a convex segment extended by a disk of radius 0.5.

| Query | Centroid-radius | Passage union | Extended convex hull |
|---|---|---|---|
| (-2, 0) | Yes | Yes | Yes |
| (0, 0) | Yes | No | Yes |
| (0, 1) | Yes | No | No |
| (3, 0) | No | No | No |

These are analytical membership results, not measured domain outcomes. Suppose a synthetic market-like reference rejects the gap while a synthetic geometrics-like reference accepts the central corridor. The same shared methods can then have different capability boundaries under the two reference policies. The example illustrates why source-domain qualification cannot be transferred unconditionally.

The corresponding experimental direction is [EX-009](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md). This extension introduces no new executed experiment.

## 12. Residual-driven architectural evolution

| Residual | Candidate response |
|---|---|
| Adapter loses units or provenance | Repair adapter contract |
| Alignment mismatches process stages | Change alignment perspective or method |
| Geometric false acceptance | Refine region or switch construction method |
| Domain constraint failure | Revise applicability or validator integration |
| Invalid composed transition | Requalify connector and calling path |
| Repeated transfer failure | Narrow or branch capability boundary |
| Excessive orchestration cost | Simplify calling path or retain native workflow |
| Missing evidence | Defer and request authorized observation |

Do not interpret every mismatch as a reason to add a new abstraction. A direct native method may remain the best option. Compare no-change, local repair, replacement, branching, and consolidation candidates.

CDE should stage changes against pinned versions, identify affected dependencies, qualify the candidate against independent evidence, and publish atomically where supported. Rollback restores a structural configuration through a new version; it does not undo external actions. Historical evidence and failed candidates should remain auditable subject to lawful retention constraints.

## 13. Migration protocol and engineering economics

Start with a small vertical slice rather than a complete rewrite.

| Phase | Deliverable | Exit criterion |
|---|---|---|
| I: Inventory | Capability map, native tests, risk and license review | One bounded capability selected |
| II: Encapsulation | Versioned adapter and method contract | Native parity within declared tolerance |
| III: Structural alignment | CCC occurrences, evidence links, channel interface | Round-trip traceability and semantic checks |
| IV: Shadow orchestration | Candidate method paths without external execution | Independent qualification and failure audit |
| V: Controlled deployment | Authorized bounded use and outcome logging | Domain acceptance and rollback rehearsal |
| VI: Growing methods | Residual-driven candidate updates | Held-out improvement without unacceptable regression |

A fair comparison should include an unchanged native workflow, a conventional modular API/workflow baseline, an LLM-assisted baseline without explicit channel organization, and the proposed TCI/SI hybrid. Match task scope, quality requirements, access, and resource budgets. Where possible use ablations to isolate registry, channel organization, and residual-driven updates.

Measure adapter engineering hours, reused versus domain-specific code, integration and qualification time, defect rates, task success, latency, memory, human review burden, transfer success, maintenance effort, and regression cost. Code reuse alone is not a sufficient measure of economic benefit. Count the cost of building and maintaining the shared core and validators. Report uncertainty and negative results.

## 14. Safety, authority, and interoperability

Separate proposal, qualification, authorization, execution, and outcome observation. Use least-privilege adapters, explicit side-effect declarations, bounded tool budgets, versioned schemas, and audit logs. Treat external text and model-generated tool arguments as untrusted inputs. Validate them before execution.

A qualified method is qualified only for its declared context and version. Recheck stale evidence, changed constraints, and external state before action. For consequential decisions, use domain-appropriate professional oversight and fail closed when required evidence or authorization is absent.

The architecture should permit native fallback and independent operation when an LLM is unavailable. Avoid making a single model or proprietary interface an unavoidable dependency for deterministic professional computations.

## 15. Testable hypotheses

| ID | Hypothesis | Baseline and falsification condition |
|---|---|---|
| H-EXT4-A | Encapsulation plus structural alignment reduces repeated integration effort across domains. | Compare conventional modular adapters at matched quality; unsupported if total effort does not improve. |
| H-EXT4-B | Explicit capability boundaries reduce invalid method compositions. | Compare identical candidate generators with and without boundary checks; unsupported if error reduction is absent or unacceptable valid paths are lost. |
| H-EXT4-C | Channel organization improves method retrieval and transfer beyond flat episode retrieval. | Match episodes, candidate methods and budget; unsupported if held-out performance does not improve. |
| H-EXT4-D | Residual-localized CDE improves maintenance and adaptation under changing contexts. | Compare periodic manual updates and nonlocalized updates; unsupported if regressions or total maintenance cost are not reduced. |
| H-EXT4-E | LLM plus SI orchestration provides complementary gains over either alone. | Compare native, LLM-assisted, SI-only and hybrid configurations; unsupported if gains vanish under matched resources and independent qualification. |

Pre-register task distributions, acceptance thresholds, evaluation splits, resource budgets, and primary metrics. Use repeated trials where stochastic components are involved. Report failures as evidence, not as reasons to redefine success after evaluation.

## 16. Open residuals and research relays

- How much native process semantics can SPIR preserve without becoming a domain-specific language for every field?
- When does the overhead of structural alignment exceed its reuse benefit?
- How can capability boundaries be learned from sparse, biased, or proprietary evidence?
- How should partially ordered and concurrent process trajectories be aligned?
- Which method-channel structures provide gains beyond conventional workflow graphs, planning, or case-based reasoning?
- How can independent validators remain independent of the candidate generator when both use learned models?
- How should versioned method assets and adapters evolve across organizations with different authority and evidence policies?

Relevant prior-art families include service-oriented architecture, plugin systems, workflow engines, business process management, process mining, case-based reasoning, automated planning, model-based engineering, hybrid AI, and software product lines. These are comparison targets, not claims of novelty or exhaustive literature coverage. A systematic related-work review remains open.

## 17. Internal research connections

- [TCI-012 — Cross-Domain Applications and AI-Native Architecture](../papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md): architectural foundation.
- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md): method trajectories and learning.
- [SPEC-005 — Qualification, Residual and Evidence Contract](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md): judgment separation.
- [SPEC-006 — Channel Graph and Switching Interface](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md): transition semantics.
- [SPEC-007 — Incremental Channel Evolution and Rollback](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md): governed publication.
- [EXT-001](EXT-001-Selection-and-Channel-Switching-Intelligence.md), [EXT-002](EXT-002-Residual-Driven-Channel-Branching-Intelligence.md), and [EXT-003](EXT-003-Cross-section-and-Channel-Method-Learning.md): selection, branching and method learning.
- [EXT-005](EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) and [EXT-006](EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md): implicit logical channels and controlled intelligence development.

Related SI research directions include MET, DGML-IFL, IBMT, GRMI, LMSI, CDE, MI-SESI, and AI Geometrics. Their interfaces and claims should be reconciled rather than duplicated. Repository-relative links are intended for the planned TCI repository layout.

## 18. Conclusion

The transition toward AI-native professional process intelligence need not discard the achievements of conventional software engineering. A more productive research direction is to inherit reliable computational assets, expose their capability boundaries, and make their orchestration and evolution explicit objects of intelligence.

TCI offers a candidate bridge between historical process experience, reusable computing primitives, prospective decision paths, and growing method intelligence. The two proposed cross-domain projects provide a practical opportunity to test whether this bridge reduces engineering effort while preserving professional correctness.

The objective is not a universal solver. It is an open ecology of professional methods that can cooperate, be independently qualified, and evolve without losing their domain-specific meaning.

**Research status:** This extension proposes an architecture, an analytical fixture, and validation protocols. It does not report a completed migration, production deployment, measured cost savings, or validated autonomous method learning.
