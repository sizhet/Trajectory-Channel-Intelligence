# TCI Research Relay

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Baseline:** v0.1.0 · Specification-first research program · Open engineering relay

## 1. Purpose

This directory is the entry point for incremental research contributions to TCI. A Relay Piece (RP) is a bounded, independently interpretable research asset that advances, tests, corrects, or extends the baseline. A relay may contribute an algorithm, specification, executable example, counterexample, replication, domain adapter, or theoretical investigation. Negative results and explicit capability boundaries are valuable contributions.

The objective is collective learning rather than uncontrolled repository growth. Begin with a small question, preserve its evidence and residuals, and return a result that another researcher can locate, qualify, and extend.

Read the [research overview](../README.md), [reading guide](../START-HERE.md), [relay invitation](../RELAY-INVITATION.md), and [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) before proposing a contribution.

## 2. Candidate Relay Registry

The following identifiers reserve research directions, not existing implementations or completed projects. Priorities indicate suggested dependency order rather than deadlines or exclusive ownership.

| ID | Candidate research direction | Priority | First useful deliverable |
|---|---|---|---|
| RP-001 | Native Trajectory Representation and Alignment | P0 | Reproducible unaligned trajectory fixture, including ambiguous and missing crossings |
| RP-002 | Cross-section Model Boundaries | P0 | Comparative tests of centroid-radius, passage union, and convex construction |
| RP-003 | Conservative Indexing and Hybrid Computation | P0 | Native-oracle comparison with measured latency, memory and boundary fallback |
| RP-004 | Multi-perspective Localization | P1 | Single-view failure fixture and independently qualified alternative perspective |
| RP-005 | Channel Graph and Active Process Preparation | P1 | Typed graph with guarded transitions and forward/reverse requirement queries |
| RP-006 | Residual-driven Branching and Reversible Evolution | P1 | Versioned branching experiment with counterexamples and rollback |
| RP-007 | Growing Method Intelligence | P2 | Method registry and controlled selection/transfer experiment |
| RP-008 | Discrete–Continuous Perspective Transformation | P2 | Comparison of fixed and adaptive transformations at matched correctness |
| RP-009 | Inheritance-based Architectural Migration | P2 | Shared-core adapter comparison against a conventional modular baseline |
| RP-010 | Implicit Logical Trajectory Channels in LLMs | P3 | Controlled behavioral tests of generalization over held-out valid paths |
| RP-011 | Active Channel Distillation | P3 | Token- and compute-matched distillation protocol with structural controls |
| RP-012 | Internal Representation and Causal Validation | P3 | Open-model representation analysis and controlled causal interventions |
| RP-013 | Evidence, Replication and Related Work | P0–P3 | Independent replication, counterexample, or documented literature comparison |

## 3. Dependency and entry paths

- **P0 / Gate I:** representation, alignment, cross-section plugins, conservative indexing and independent qualification. Start with [implementation guidance](../implementation/README.md).
- **P1 / Gate II:** channel localization, selection, switching, typed graphs and reversible evolution. Use qualified computing primitives or explicitly declared substitutes.
- **P2 / Gate III:** method selection, transfer, hybrid perspective transformation and cross-domain integration. Preserve domain-specific constraints.
- **P3 / Gate IV:** logical channel hypotheses, active distillation and mechanistic research. These experiments may proceed independently on symbolic tasks without waiting for the entire geometric system.

See the [validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [future directions](../FUTURE-DIRECTIONS.md). No gate is declared passed merely by publishing a relay.

## 4. Modular Relay Piece convention

A substantial contribution may use the following structure. Create only directories needed by the contribution; do not populate empty placeholders merely to match the template.

```text
relay/
└── RP-NNN-Short-Research-Title/
    ├── README.md
    ├── papers/
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   ├── OPEN-RESIDUALS-AND-RELAY.md
    │   └── VALIDATION-ROADMAP.md
    ├── figures/
    └── implementation/
```

A small correction may require only a documented patch and a reproducible fixture. A large autonomous research program may instead become an independent repository and DOI release, with a versioned reference returned here. Do not duplicate upstream assets without a reason. Use relative links within a repository and stable versioned references across repositories.

## 5. Minimum RP README contract

Each accepted RP should identify its title, contributors, version, baseline commit or release, research question, affected claims and hypotheses, scope and exclusions, dependencies, entry points, evidence status, reproduction instructions, limitations, residuals, and next relay opportunities. Record licensing and data access constraints. If a required item is unknown, say so explicitly.

A proposed RP is not a validated capability. A contribution may be useful even when its central hypothesis fails.

## 6. Research return record

The following YAML is a suggested human-readable exchange contract, not an implemented registry schema.

```yaml
relay_id: RP-003
relay_version: 0.1.0
baseline_version: 0.1.0
baseline_commit: null
status: proposed
claims: [RC-03]
hypotheses: [H-03]
residual_refs: []
question: Does conservative indexing reduce evaluation cost at matched correctness?
artifacts: []
evidence:
  execution_status: not_run
  evidence_class: S
  qualification: open
  replication: not_performed
  dataset_ref: null
  environment: null
  metrics: []
  counterexamples: []
limitations: []
new_residuals: []
proposed_integration: none
contributors: []
license: null
```

Populate actual commit identifiers, artifact paths, environment, parameters, seeds, data provenance and measured outcomes when available. Never substitute predicted results for measured results. Keep evidence origin (observed, derived, generated) separate from qualification. Consult [claims and evidence](../research/CLAIMS-AND-EVIDENCE.md) for the evidence vocabulary and [structural claims registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md) for claim identity and revision conventions.

## 7. Collective learning lifecycle

1. **Locate:** identify a claim, hypothesis, residual, or reproducible failure.
2. **Scope:** define the question, capability boundary, baseline, constraints and acceptance criteria.
3. **Construct:** develop an isolated candidate method, experiment, correction or extension.
4. **Qualify:** compare against independent evidence and appropriate baselines; retain failures and unresolved cases.
5. **Return:** supply versioned artifacts, reproducibility instructions, evidence and residuals.
6. **Review:** examine semantics, correctness, dependencies, compatibility, licensing and research significance.
7. **Integrate, branch, or defer:** accept only the qualified scope; retain alternative branches or negative evidence when appropriate.
8. **Relay again:** expose the next unresolved question rather than declaring general success from a narrow result.

Suggested lifecycle states are proposed, scoped, in_progress, submitted, under_review, accepted, rejected, deferred and superseded. These are organizational states, not scientific truth values. A rejected integration can still contain valid evidence.

## 8. Qualification boundaries

All relays must preserve the distinctions between geometric membership, evidence qualification, domain qualification, transition feasibility, authorization and observed outcome. Overlap is not switchability; a residual is not calibrated confidence; generated passages are not historical observations. A missing index entry is not automatically a negative membership result. An unresolved boundary requires a qualified fallback or an explicit unresolved result.

For geometric computation, compare against a native evaluator under the same metric, boundary convention and numerical policy. For method learning, separate training, selection and held-out evaluation. For channel evolution, stage candidate deltas and test regression cases before publication. For LLM studies, distinguish behavioral, representational and causal evidence; distillation gains alone do not establish an internal mechanism.

Use [testable hypotheses](../research/TESTABLE-HYPOTHESES.md) and [baselines and related work](../research/BASELINES-AND-RELATED-WORK.md) to plan comparisons. Document any departure from the baseline protocol.

## 9. CDE-inspired integration and rollback

Treat a relay as a candidate research delta rather than an automatic replacement of the baseline. Identify affected assets and dependent claims, stage changes in isolation, review evidence and compatibility, and publish a new version only after the relevant checks. Preserve the original evidence and lineage. A stale proposal must be reconciled against the current baseline and requalified where necessary.

A repository rollback restores a historical research state through a traceable revision; it does not erase negative evidence or reverse external actions. This is a governance analogy to Constrained Delta Evolution, not a claim that an automated CDE research-management engine exists.

## 10. Cross-domain engineering relays

MI-SESI (Market Informetrics and Structural Intelligence) and AI Geometrics/RDI are candidate application environments for the shared TCI computing core. Compare reuse of representation, alignment, cross-section plugins, indexing, residual localization and method selection against conventional modular alternatives. Keep market and geological evidence, constraints, outcomes and evaluation protocols independent. Historical fit does not guarantee future market performance or geological discovery.

A useful first contribution is a pair of synthetic adapters with identical core interfaces and distinct domain qualification rules. Measure integration effort, correctness, maintenance effort and transfer limitations before making architectural efficiency claims.

## 11. Logical channels and active intelligence development

RP-010 through RP-012 investigate the hypothesis that language learning can support implicit logical trajectory channel intelligence. Begin with verifiable symbolic tasks, multiple valid paths and held-out path families. Compare answer-only, knowledge-matched, single-CoT, shuffled-CoT, multi-CoT, structured-channel and channel-plus-counterexample supervision (G0–G6). Match data, compute and token budgets where feasible, and include relation-matched and format controls for the G4/G5 comparison.

Measure valid unseen path generation, invalid-path detection, repair, switching and transfer in addition to answer accuracy. Internal representation and causal intervention studies require separate protocols. See [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) and [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

## 12. Attribution, reproducibility and maintenance

Credit contributors according to their actual contributions. Respect upstream licenses, dataset permissions, privacy, and applicable research ethics. Provide sufficient information for independent reproduction or explain access restrictions. Do not include secrets, private records or proprietary code without authorization. Record AI assistance where relevant to the contribution and its verification.

Update this registry when a candidate becomes an actual RP, is superseded, or moves to an independent repository. Add links only after the target exists. Maintain the root [contents](../CONTENTS.md), [changelog](../CHANGELOG.md), and research registries when integration changes their scope. DOI and release metadata must refer to actual published versions.

## 13. Closing invitation

Take the smallest meaningful relay. Make its evidence reproducible. Preserve its residuals. Return it in a form that another researcher can locate, qualify and extend.

TCI investigates growing intelligence in trajectories, channels, methods and perspectives. Its research organization should embody the same discipline: explicit boundaries, independent qualification, traceable evolution and open collective learning.
