# TCI Implementation

**Trajectory Channel Intelligence (TCI) — v0.1.0**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Status:** Specification-first implementation roadmap. The directory layout and interfaces below are proposed; they do not constitute a completed software package.

[Project overview](../README.md) · [Start here](../START-HERE.md) · [Validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 1. Engineering objective

Build a small, independently qualifiable computing core that organizes historical CCC trajectories into cross-sections and channels, evaluates candidate positions, and preserves the evidence and residuals needed for subsequent structural evolution. The core should be reusable without requiring an LLM, a particular domain database, or an autonomous method-learning engine.

![TCI overview](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

The first implementation should establish a reliable computation before attempting to grow its intelligence. Domain semantics, transition feasibility, evidence qualification and execution authorization remain separate from geometric membership.

## 2. Implementation principles

- Preserve CCC identity, position, context, provenance and occurrence order. Follow upstream Universal Type and Name (UTN) semantics rather than inventing incompatible identities.
- Separate alignment, cross-section extraction, construction, evaluation and qualification.
- Keep native algorithms available as reference oracles for indexed evaluation.
- Use immutable versioned artifacts and explicit configuration; preserve rejected and unresolved evidence.
- Treat plugins as replaceable methods with declared capability boundaries.
- Prefer local, reversible deltas over unconditional expansion; qualify changes before publication.
- Keep domain adapters outside the shared computing core.
- Make every performance claim conditional on a reproducible workload and measured resource cost.

## 3. Proposed package organization

Python is a suggested reference implementation language, not a mandatory production dependency. Start with standard-library fixtures and add numerical or geometry libraries only where their benefits and numerical contracts are explicit.

```text
implementation/
├── README.md
├── pyproject.toml                 # planned
├── src/tci/
│   ├── model.py
│   ├── alignment.py
│   ├── extraction.py
│   ├── plugins/
│   │   ├── centroid_radius.py
│   │   ├── passage_union.py
│   │   └── convex_hull.py
│   ├── index.py
│   ├── qualification.py
│   ├── snapshots.py
│   ├── graph.py                   # Gate II
│   └── methods.py                 # Gate III
├── tests/
│   ├── unit/
│   ├── fixtures/
│   ├── property/
│   └── integration/
├── benchmarks/
├── adapters/
│   ├── market_informetrics/
│   └── ai_geometrics/
└── experiments/
    └── logical_channel_distillation/  # Gate IV
```

These paths are proposed, not assertions that the files exist. Avoid creating empty modules merely to satisfy the directory tree.

## 4. Gate I — Computing foundation

### 4.1 Representation and alignment

Represent a trajectory as an ordered sequence of CCC occurrences with explicit position, coordinate system, units, occurrence identity, context and provenance. A channel organizes a family of related trajectories under a declared perspective. A common channel coordinate may represent time, distance, progress or an event coordinate; it is not necessarily the original sample index.

Alignment and extraction must report missing, ambiguous and unresolved correspondences rather than silently inventing crossings. Interpolation is derived evidence, not an additional historical observation. Preserve multiple crossings when appropriate.

![Alignment](../figures/Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png)

Contracts: [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md), [SPEC-002](../specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md).

### 4.2 Three initial construction plugins

For a nonempty set of aligned positions P in a declared Euclidean section:

| Method | Construction | Native membership |
|---|---|---|
| Algorithm 11 | Centroid c, radius R = max distance from c, extension s >= 0 | distance(x,c) <= R+s |
| Algorithm 12 | Union of passage balls with declared radii r_j >= 0 | any distance(x,p_j) <= r_j |
| Algorithm 13A | Convex hull H of P, optionally extended by s >= 0 | distance(x,H) <= s |
| Algorithm 13B | Qualified approximation using generated interior passages | inner/outer bounds and native fallback |

Algorithm 11 can overgeneralize and is sensitive to outliers. Algorithm 12 can represent disconnected and nonconvex regions, but its coverage depends on observations and radius policy. Algorithm 13 assumes convexity; generated interior points must not be counted as independent historical evidence. Degenerate hulls, empty input, incompatible dimensions and invalid radii require explicit handling.

![Construction algorithms](../figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

The conceptual plugin contract follows [SPEC-003](../specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md):

```text
build(passages, configuration) -> BuildResult
evaluate(cross_section, position) -> EvaluationResult
update(cross_section, qualified_delta) -> UpdatedCrossSection  # optional
certify_block(cross_section, block) -> BlockCertificate         # optional
explain(cross_section, position) -> Explanation                 # optional
```

Each result identifies the method version, section version, configuration and relevant evidence. Unsupported operations must be explicit. The final public signatures should be checked against the specification before implementation.

### 4.3 Variable-size Block Index

For a block B and native region S, certify INSIDE only if B is contained in S, OUTSIDE only if B is disjoint from S, and UNRESOLVED otherwise. An unresolved block may be refined or evaluated using the native algorithm. A missing hash key is not a geometric rejection.

For an axis-aligned block and a Euclidean ball, squared minimum and maximum distances to the block provide conservative certificates. For a union of balls, coverage by one ball is sufficient for an inside certificate; disjointness from every ball is sufficient for an outside certificate. Failure to certify is not failure of membership.

![Hybrid qualification](../figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png)

Compare tree descent, level-key hashing and direct finest-cell directories. Expected constant-time hash lookup does not imply constant-time variable-size addressing or bounded memory. Measure the entire query path, including coordinate conversion and fallback.

Contract: [SPEC-004](../specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md).

### 4.4 Qualification and residuals

Keep input validity, geometric membership, evidence qualification, domain qualification, execution authorization and outcome observation distinct. Use explicit indeterminate outcomes when information is insufficient. A residual is a diagnostic quantity, not a probability or a calibrated confidence score. Residuals from different plugins may not be directly comparable.

Contract: [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md).

## 5. First reproducible implementation slice

Use a two-dimensional synthetic section with passage centers (-2,0) and (2,0), radii 0.5, and extension 0.5 for Algorithms 11 and 13A.

| Query | Algorithm 11 | Algorithm 12 | Algorithm 13A |
|---|---|---|---|
| (0,0) | Yes | No | Yes |
| (0,1) | Yes | No | No |
| (3,0) | No | No | No |
| (-2,0) | Yes | Yes | Yes |

These are analytical expected outcomes, not new execution results. They demonstrate different model assumptions, not a universal ranking of methods.

Next implement an adaptive quadtree for Algorithm 12, compare every indexed result against native membership, and record certificate counts, unresolved fallbacks, index entries, construction cost and query cost. Include exact boundary points, points outside the root, invalid inputs, overlapping balls, disconnected regions and highly uneven samples. Use the closed-ball convention and document numerical tolerances.

Reference labs:

- [EX-001 — Centroid radius](../examples/EX-001-Centroid-Radius-Channel-Lab.md)
- [EX-002 — Observed passage union](../examples/EX-002-Observed-Passage-Union-Lab.md)
- [EX-003 — Convex construction](../examples/EX-003-Convex-Channel-Construction-Lab.md)
- [EX-004 — Nonconvex and multi-center channels](../examples/EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md)
- [EX-005 — Variable-size block index](../examples/EX-005-Variable-size-Block-Index-Lab.md)
- [EX-006 — Unaligned trajectories](../examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md)

## 6. Testing and benchmark discipline

| Test family | Required coverage |
|---|---|
| Unit | Geometry, degeneracy, boundaries, input validation |
| Property | Permutation invariance where applicable, conservative certificates, indexed/native agreement |
| Alignment | Unequal sampling, repeated crossings, missing support, direction and ambiguity |
| Integration | CCC to section to membership to evidence and residual record |
| Evolution | Dependency invalidation, stale base rejection, atomic publication and restoration |
| Benchmark | Build/query/update time, memory, fallback rate, workload distribution |
| Reproduction | Pinned environment, seed, configuration, input digest and raw results |

Gate I acceptance requires no unexplained indexed/native disagreements on the declared test suite, explicit unresolved states, reproducible provenance, measured costs and independent review. Zero disagreement on finite fixtures is not proof of universal correctness. Compare false acceptance and rejection against independently labeled domain evidence, not merely against the region used to construct the model.

Record Python and dependency versions, hardware, operating system, random seed, sample sizes, warmup policy, repetitions and timing statistics. Separate analytical complexity, measured runtime and memory proxies. Do not infer real-world performance from synthetic exterior-heavy workloads.

Suggested commands after packaging and tests exist:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m pytest tests/
```

These are proposed developer commands, not currently verified installation instructions.

## 7. Gate II — Channel intelligence and reversible evolution

Add multi-perspective localization, candidate selection, qualified transitions and residual-driven evolution only after the computing contracts are stable.

![Channel graph](../figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png)

Use a typed directed multigraph with similarity, overlap, correspondence, refinement, lineage, dependency and transition edges. Only independently qualified transitions can support execution decisions. Evaluate guards, resources, context and path-level constraints. Reverse queries return candidate requirements, not necessarily inverse actions. Budget exhaustion is not proof of infeasibility.

For Constrained Delta Evolution (CDE), use the sequence observe → localize → propose → stage → qualify → publish. Pin readers to immutable snapshots; invalidate dependent indexes and graph edges; reject stale-base publication and requalify rebased candidates. Restoration creates a new version and does not erase the evidence ledger or undo external actions.

![Residual-driven evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

Contracts: [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md), [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md). Labs: [EX-007](../examples/EX-007-Channel-Selection-and-Switching-Lab.md), [EX-008](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md).

## 8. Gate III — Growing method intelligence and domain adapters

Distinguish experience learning (changes to channels), method learning (changes to construction, selection or transformation methods), and meta-method learning (changes to how methods are learned). Start with manually selected versioned plugins. Add a method registry with applicability conditions, resource costs, counterexamples, qualification evidence and lineage. Compare fixed selection with boundary-aware selection on held-out tasks before introducing autonomous proposal or composition.

![Growing method intelligence](../figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png)

Use Two-Ways CCC to evaluate candidate methods against requirements and to identify conditions needed to meet a target capability. Method proposals from an LLM remain candidates until independently qualified.

Contract: [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md). Lab: [EX-009](../examples/EX-009-Cross-Domain-Method-Selection-Lab.md).

### Shared core, independent domain qualification

| Concern | MI-SESI | AI Geometrics / RDI |
|---|---|---|
| Input | Market events and time series | Historical spatial and observation events |
| Alignment | Event/time/progress coordinates | Spatial reference and geological context |
| Channel | Candidate pattern families | Candidate experience families |
| Qualification | Temporal leakage, costs, regime and risk constraints | Observation quality, geological constraints and uncertainty |
| Reverse query | Conditions for candidate scenarios | Missing evidence and candidate observations |

Use existing domain software and SQL systems through adapters. Preserve their professional algorithms and validation rules. Neither geometric membership nor a method recommendation authorizes financial trades, field operations or other external actions. Evaluate shared-code reuse, integration effort, maintenance cost and domain-specific correctness against conventional modular baselines.

## 9. Gate IV — Active intelligence development

The hypothesis that LLMs acquire implicit logical trajectory channel intelligence is open. Begin with symbolic tasks whose valid and invalid paths can be independently enumerated. Compare answer-only, knowledge-matched, single-CoT, shuffled-CoT, multiple-CoT, structured-channel and channel-plus-counterexample supervision (G0–G6). Match compute, token and knowledge budgets; add relation-matched and formatting controls to isolate structure effects.

Measure unseen valid path generation, invalid path rejection, repair, switching and transfer. Behavioral improvements do not establish an internal representation or causal mechanism. Hidden-state analysis and causal intervention are separate later experiments.

![Active distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

See [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md), [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), and [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

## 10. Discrete–continuous perspective intelligence

A discrete index and a continuous native evaluator can cooperate over a shared structural object. Preserve transformation provenance, approximation bounds, units and numerical error. Compare fixed and adaptive transformation policies at matched correctness and resource budgets. Do not assume arbitrary representations are mathematically equivalent or losslessly interchangeable.

See [TCI-011](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 11. Implementation evidence return contract

Each experiment or contribution should return a small reproducible package with a README, code or pseudocode, input fixtures, expected outcomes, actual results if executed, environment manifest, limitations and open residuals. Suggested record:

```yaml
experiment_id: TCI-IMPL-EXAMPLE-001
claim_refs: [RC-03]
hypothesis_refs: [H-03]
method_version: null
input_digest: null
configuration: null
baseline: native_membership
execution_status: planned
results: null
qualification: unresolved
limitations: []
residual_refs: []
replication_status: not_performed
```

This is an illustrative schema, not an implemented registry. Keep analytical expectations separate from measured outcomes. Negative results and unresolved cases are useful contributions.

## 12. First engineering relays

Prioritize RP-001 (representation and alignment), RP-002 (construction model boundaries), RP-003 (conservative indexing) and RP-013 (evidence and replication). A small contribution may implement one oracle, one fixture, one counterexample or one benchmark. Do not require contributors to implement the entire architecture.

See [Relay invitation](../RELAY-INVITATION.md), [Open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md), [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md), and [Testable hypotheses](../research/TESTABLE-HYPOTHESES.md).

## 13. Release boundary

The v0.1.0 implementation entry is a roadmap. Proposed package paths, commands, gates and interfaces require engineering verification. Figures are conceptual references; normative specifications take precedence where illustrations differ. No new benchmark, domain deployment or LLM training is claimed by this document. Confirm repository links and licensing before distributing an implementation.

> Build the smallest qualified computation first. Preserve its residuals. Let independent evidence determine the next intelligence to grow.
