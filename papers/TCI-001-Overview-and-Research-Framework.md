# TCI-001 — Overview and Research Framework

## Trajectory Channel Intelligence (TCI)

*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Version:** v0.1.0  
**Status:** Specification-first research proposal; implementation and empirical validation pending  
**Series:** Trajectory Channel Intelligence — Core Paper 001

## Abstract

Trajectory Channel Intelligence (TCI) investigates how discrete historical trajectories can be organized into computable, selectable, and incrementally evolving channels. Starting with a lightweight cross-section computation primitive (TCC), the framework combines CCC-based structural representation, trajectory alignment, open geometric computation plugins, variable-size block indexing, and evidence-aware qualification. It extends this foundation toward channel localization, selection, switching, graph organization, residual-driven branching, and growing method intelligence. TCI further proposes an inheritance-based migration of existing professional software toward AI-native process decision architectures, and investigates whether large language models acquire implicit logical trajectory channel intelligence through language learning. Active channel distillation is proposed as a controlled experimental route for testing this hypothesis. A cross-cutting principle is that discrete and continuous computation can serve as complementary perspectives of shared structural objects. The program distinguishes established mathematical primitives from proposed architectural contributions and unvalidated research hypotheses.

**Keywords:** structural intelligence, CCC, trajectory channel, cross-section computation, method learning, differential tree, hybrid computation, active distillation, process decision intelligence

## 1. Motivation and research question

Many professional systems accumulate historical processes: machine movements, market event sequences, geological observations, engineering workflows, and reasoning paths. A recorded trajectory describes one realized process. A collection of trajectories may contain more reusable intelligence than any individual record: local variation, shared stages, alternative routes, constraints, and conditions under which a method succeeds or fails.

The central question is:

> How can a system transform discrete process experience into qualified, addressable, reusable, and growing trajectory channel intelligence, without losing the evidence and constraints that give the experience meaning?

TCI starts from a concrete operation: given a position at an aligned stage of a trajectory, determine whether it lies within a constructed channel cross-section. The broader program asks how channels themselves can become objects of selection, switching, learning, and structural evolution.

![TCI research architecture](../figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

*Figure 1. Proposed TCI research architecture, from cross-section computation to intelligence development. This is a conceptual architecture, not an implemented system or empirical result.*

## 2. Structural representation

TCI uses CCC as the inherited SI structural-object abstraction. A trajectory node may contain a position in a declared metric space alongside other CCC components, including identity, context, state, constraints, evidence, and provenance. Position is a perspective-dependent component rather than the complete meaning of the object.

A trajectory is represented as an ordered sequence

$$T_k=(c_{k,1},\ldots,c_{k,n_k}),\qquad c_{k,j}=(p_{k,j},a_{k,j}),$$

where $p_{k,j}$ is a position and $a_{k,j}$ denotes the remaining structural information. This notation is a projection of the CCC representation, not a replacement for its inherited semantics.

A trajectory bundle is a collection of trajectories. A channel is a constructed structural object derived from a bundle under a declared perspective, alignment, construction method, and evidence policy. A bundle is not automatically a qualified channel.

| Object | Responsibility |
|---|---|
| CCC node | Local state, position, context, and evidence |
| Trajectory | Ordered process experience |
| Bundle | Collection of candidate experiences |
| Cross-section | Local region at an aligned channel coordinate |
| Channel | Organized family of cross-sections and associated constraints |
| Channel graph | Channels and qualified candidate transitions |
| Method | Construction, evaluation, selection, or evolution procedure |

A channel should retain references to source trajectories, perspective and metric identifiers, alignment rules, plugin configuration, version, and qualification status. Physical, semantic, logical, and method spaces are possible application perspectives; their metric validity must be established separately.

## 3. Alignment precedes cross-section computation

Different trajectories may have unequal sampling rates, lengths, durations, and event structures. Equal array indices do not necessarily represent comparable states.

Introduce a channel coordinate $u$ representing time, progress, arc length, event stage, or another explicitly declared alignment convention. An extraction procedure produces a set of passage points $P(u)$ with source references and uncertainty information.

For a smooth physical reference curve $\gamma(u)$ with nonzero tangent $t(u)$, one possible cross-section is the hyperplane

$$H(u)=\{p:(p-\gamma(u))\cdot t(u)=0\}.$$

Intersections with sampled trajectories can be estimated using piecewise interpolation. Multiple intersections, missing passages, loops, ambiguous direction, and alignment error require explicit policies. A logical stage need not admit such a geometric hyperplane; its extraction plugin may instead use event or state correspondence.

Alignment and cross-section extraction are independent capabilities, not hidden assumptions of a geometry plugin. See [TCI-003](TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md).

## 4. Bottom-up computing foundation: TCC

Trajectory Channel Cross-section Computation (TCC) is the foundational computing primitive within TCI. It separates construction from repeated evaluation. Given nonempty aligned passage points $P=\{p_1,\ldots,p_m\}$ in a declared Euclidean coordinate system, construct a region $S$ and evaluate whether a query $x$ belongs to it.

### 4.1 Centroid-radius construction

$$C=\frac{1}{m}\sum_{j=1}^{m}p_j,\qquad R=\max_j\|p_j-C\|.$$

With nonnegative extension margin $s$, define

$$S=\{x:\|x-C\|\le R+s\}.$$

This provides a simple bounding region and inexpensive evaluation. Construction takes $O(md)$ arithmetic work and evaluation $O(d)$ for dimension $d$. Outliers, anisotropy, disconnected clusters, and unsupported interior regions can make this envelope overly permissive.

### 4.2 Observed-passage union

Assign each passage a nonnegative influence radius $r_j$:

$$S=\bigcup_{j=1}^{m}\{x:\|x-p_j\|\le r_j\}.$$

Membership is a Boolean OR over local regions. The construction can preserve nonconvex or disconnected geometry, depending on sampling and radii. It does not guarantee recovery of the true feasible region. Direct evaluation costs up to $O(md)$; indexing may reduce the candidate set.

The observed passage is evidence; its influence region is a modeling assumption. Radii may be selected by context, perspective, or validated methods rather than fixed universally.

### 4.3 Convex channel construction

A third plugin constructs a convex hull of passage points, optionally with a nonnegative Minkowski expansion. Alternatively, interpolation can generate additional points inside the hull and reuse the passage-union implementation. Interior coverage, not merely edge interpolation, is required for a meaningful approximation. A union of finite-radius balls is not generally identical to the hull.

Convexity is a hypothesis about permissible variation. Generated passages must not be recorded as historical observations. Degenerate hulls, dimensionality, and approximation error require explicit handling.

### 4.4 Open plugin family

The three algorithms are initial candidates, not an exhaustive taxonomy or claims of mathematical novelty. Ellipsoidal, density-based, implicit-surface, and domain-specific methods may be added through the same contract. The appropriate method depends on geometry, evidence, resource constraints, and the cost of false acceptance and rejection.

See [TCI-004](TCI-004-Open-Cross-section-Computation-Algorithms.md).

## 5. Variable-size block indexing and hybrid qualification

A continuous cross-section may be indexed by discrete spatial blocks. A conservative classifier distinguishes:

- **Interior:** the entire block is certified inside the constructed region.
- **Exterior:** the entire block is certified outside it.
- **Boundary or unresolved:** neither certification is available; refine or evaluate locally.

A differential tree can allocate finer granularity where distinctions matter. Hash-based addressing may accelerate lookup of materialized blocks. Expected constant-time lookup of a known hash key does not establish constant-time end-to-end localization in a variable-size hierarchy; address computation, hierarchy traversal, collisions, memory, and boundary work must be measured.

A block classified by its center alone is not a certified interior block. Approximate quantized decisions must be labeled accordingly. Exact membership, where required, uses a compatible local evaluator and numerical tolerance policy.

This is a concrete discrete–continuous hybrid: discrete observations generate a continuous region; the region is indexed discretely; unresolved queries return to local continuous computation. See [TCI-005](TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md).

## 6. Open computing contract and evidence semantics

The initial plugin contract is intentionally small:

```text
build(passages, configuration) -> CrossSection

evaluate(cross_section, position) -> EvaluationResult

update(cross_section, qualified_delta) -> UpdatedCrossSection  # optional
```

Construction records its input evidence, metric, alignment, algorithm, configuration, and version. Evaluation reports geometric membership when determinable, with explicit unresolved or invalid-input states rather than forced Boolean decisions. Optional fields include residual, boundary status, supporting references, and separately calibrated confidence.

For the centroid-radius plugin, one possible residual is

$$\Delta(x)=\|x-C\|-(R+s).$$

For the passage-union plugin, a membership-compatible residual is

$$\Delta(x)=\min_j(\|x-p_j\|-r_j).$$

Both have nonpositive values inside their respective regions, subject to numerical tolerance. The second is not generally the exact signed distance to the union boundary. Residuals from different plugins or metrics are not automatically comparable.

TCI distinguishes observed passages, generated passages, and passages qualified for a specified use. Qualification is an additional status with evidence and scope, not a claim that generated data became historical observations.

Geometric membership is not proof of correctness, safety, feasibility, causality, or future success. Domain constraints and independent evidence remain necessary. Missing or ambiguous alignment must not silently become a negative geometric result. A sequence of accepted discrete cross-sections does not establish continuous path containment between them.

## 7. From cross-section computation to channel intelligence

### 7.1 Localization and multi-perspective organization

A two-stage process first identifies candidate channels and aligned sections, then performs local qualification with the relevant CCC constraints. Multiple perspectives may expose differences hidden by a single encoding. Metric proximity is a candidate localization signal, not a substitute for evidence.

### 7.2 Selection and switching

A channel can serve as a candidate process family rather than only a passive historical envelope. Selection compares candidate channels under declared objectives, constraints, evidence, and costs. Switching requires a qualified transition from the current state to a state in another channel. Geometric overlap alone does not establish reachability.

Two-Ways CCC motivates complementary forward and reverse inquiries: given a candidate method, which channels might it produce; given a desired channel, which methods and conditions might support it? Reverse inquiry proposes candidates rather than guaranteeing a causal inverse.

### 7.3 Channel graph intelligence

Channels may become nodes in a higher-level graph. Links represent candidate or qualified transitions, with direction, preconditions, costs, evidence, and version. Graph search can organize alternative process plans, but domain-specific transition validation remains indispensable.

### 7.4 Residual-driven evolution

New experience may support local expansion, contraction, splitting, merging, or a new branch. It may also reveal alignment error, measurement error, changed context, or an unsuitable method. A residual is therefore a trigger for investigation, not an unconditional instruction to enlarge a channel.

The proposed lifecycle is:

```text
Observation -> Residual -> Candidate Delta -> Qualification
            -> Commit / Reject / Branch -> Re-evaluation
```

CDE-style reversible deltas, provenance, and rollback support controlled structural evolution. Historical versions should remain available for comparison and audit.

## 8. Growing method intelligence

TCI distinguishes learning experience from learning how to organize and use experience. Updating a passage set or region is experience learning. Selecting, adapting, composing, or replacing the construction and evaluation methods is method learning.

The initial system may use manually selected, versioned plugins. Later research may introduce candidate method generation, controlled imitation, cross-domain transfer, counterexample-driven comparison, and qualification. A method must retain its capability boundaries, required inputs, resource costs, and supporting evidence.

This direction inherits research concepts from MET, DGML-IFL, IBMT, GRMI, and CDE. It does not assume their full implementation is available. The goal is to investigate whether channel organization and its methods can grow together without conflating a successful individual trajectory with a validated general method.

## 9. Discrete–continuous perspective unification

Discrete and continuous representations can be complementary perspectives of a shared structural object. The TCC pipeline demonstrates this principle operationally:

```text
Discrete CCC observations
  -> Continuous region construction
  -> Discrete block organization
  -> Local continuous qualification
  -> Discrete evidence and structural delta
```

This is not a theorem of universal mathematical equivalence. Discretization can introduce quantization error; continuous reconstruction can introduce unsupported generalization; encoding can distort neighborhoods and fold distinct structures together. Logical truth is not interchangeable with continuous confidence.

The research opportunity is to make perspective selection, conversion, granularity, and conversion-residual management explicit method-learning objects. Adaptive meshes, spatial trees, hybrid systems, and numerical analysis provide established precedents; TCI investigates their integration with evidence-aware CCC organization and growing method intelligence.

See [TCI-011](TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 10. AI-native process decision systems

TCI proposes inheritance-based migration rather than wholesale replacement of professional software. Existing systems contain valuable algorithms, domain constraints, validation procedures, and accumulated engineering experience. Many already use modular or hybrid architectures.

A proposed migration sequence is algorithm encapsulation, structural alignment, AI-assisted method orchestration, and qualified method evolution. LLMs may propose interpretations or methods; explicit SI structures can organize candidates, evidence, constraints, and calling paths; professional tools retain responsibility for domain computations.

The guiding principle is **unification of intelligence organization, rather than unification of domain algorithms**.

MI-SESI and AI Geometrics provide candidate cross-domain research settings. Market trajectories require temporal leakage controls, regime-aware validation, and independent evaluation; geometric proximity does not establish profitable decisions. Geological discovery requires uncertainty, spatial sampling, and physical evidence controls; historical similarity does not establish a deposit. Shared components should be evaluated through reuse, integration cost, validation cost, and domain-specific performance rather than assumed universal applicability.

## 11. Implicit logical channels in LLMs

Language corpora contain not only facts but also examples of how people move from problems to solutions. TCI proposes that language learning may acquire some functional ability to organize families of logical trajectories, including local variation, alternative methods, and transfer.

A textual chain of thought (CoT) is an observable reasoning artifact, not necessarily a faithful trace of internal computation. CoT distillation can provide intermediate supervision, but its benefits may also arise from additional knowledge, regularization, or other factors. Its effectiveness is indirect motivation for the hypothesis, not proof of an internal channel representation or universal superiority.

Active trajectory channel distillation proposes controlled comparisons between answer-only supervision, relevant knowledge, single CoT, shuffled CoT, multiple valid CoTs, structured channel supervision, and channel supervision with counterexamples and transitions. Controls should include model initialization, data distribution, token and compute budgets, and knowledge coverage where feasible. Shuffling is an imperfect control because it also changes language coherence.

Key outcomes include unseen valid path generation, boundary discrimination, local repair, method switching, and transfer. Held-out problem families and independent symbolic verifiers can reduce memorization and evaluation leakage. Internal activation alignment and causal interventions are separate research tasks; clustering alone cannot establish mechanism. High-dimensional metric validity must be tested.

See [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md), and [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md).

## 12. Five-layer research architecture

| Layer | Scope | Initial status |
|---|---|---|
| L1 | CCC trajectories, alignment, TCC plugins, indexing | MVP specification |
| L2 | Localization, selection, switching, channel graphs | Proposed architecture |
| L3 | Residual-driven evolution and growing method intelligence | Proposed architecture |
| L4 | Inheritance-based AI-native process systems | Cross-domain hypothesis |
| L5 | Implicit logical channels and active distillation | Experimental hypothesis |

Discrete–continuous perspective transformation cuts across all five layers. Higher layers depend on qualified lower-level capabilities, but feedback from higher-level residuals may motivate changes to lower-level methods.

## 13. MVP scope and validation roadmap

**Phase I — Minimal computing kernel.** Implement a small synthetic trajectory dataset, explicit alignment, the three construction plugins, direct reference membership tests, block indexing, and residual reporting. Test empty inputs, degenerate geometry, outliers, disconnected regions, boundary points, missing passages, and unequal sampling. Compare indexed results against direct evaluation and report build time, query latency, memory, alignment error, and false acceptance/rejection against independently defined feasible regions where available.

**Phase II — Growing channel intelligence.** Add multiple channels, qualified transitions, versioned deltas, rollback, and manually governed method selection. Compare branching against unconditional expansion on controlled distribution changes. Measure retention of prior valid behavior and rejection of invalid behavior.

**Phase III — Advanced research relays.** Evaluate cross-domain reuse, perspective transformation, and active logical channel distillation. Use domain-specific baselines, held-out tasks, ablations, and uncertainty reporting. These activities are not prerequisites for the first computing kernel.

No benchmark, implementation completion, or experimental result is claimed in this release proposal.

## 14. Testable hypotheses and competing explanations

| ID | Hypothesis | Evaluation or potential disconfirmation |
|---|---|---|
| H-01 | CCC trajectories support reusable cross-domain organization | Compare adapters and information retention; failure to preserve essential semantics weakens the claim |
| H-02 | Construction plugins have identifiable applicability boundaries | Compare errors and costs across controlled geometries; no stable selection advantage weakens the claim |
| H-03 | Hybrid indexing reduces qualification cost in suitable workloads | Compare total cost and correctness with direct evaluation; overhead or errors may negate gains |
| H-04 | Multiple perspectives improve some qualification tasks | Compare matched single-view baselines; redundant or conflicting views may provide no benefit |
| H-05 | Residual-driven branching preserves structure better than unconditional expansion | Test regime changes and invalid-region acceptance; unnecessary branching may increase cost without benefit |
| H-06 | Channel graphs support qualified process switching | Verify transitions independently; overlap-based false transitions disconfirm naive switching |
| H-07 | Shared TCI components reduce integration and maintenance costs | Compare equivalent domain implementations; adapter overhead may exceed reuse benefits |
| H-08 | LLMs acquire functional logical channel generalization | Test unseen valid paths and constraint changes; memorization or simpler statistical explanations remain alternatives |
| H-09 | Structured channel distillation adds value beyond multiple CoTs | Matched-budget ablations; no incremental gain weakens the structural-supervision claim |
| H-10 | Learnable perspective switching improves selected computation outcomes | Compare fixed and adaptive policies including conversion cost and error; fixed policies may perform equally well |

These hypotheses are intentionally falsifiable. Their detailed protocols belong in [TESTABLE-HYPOTHESES](../research/TESTABLE-HYPOTHESES.md) and [MVP-VALIDATION-ROADMAP](../research/MVP-VALIDATION-ROADMAP.md).

## 15. Contribution boundaries and related work

Centroids, enclosing balls, unions of balls, convex hulls, interpolation, hashing, spatial trees, graph search, and hybrid numerical computation are established techniques. TCI does not claim their invention. Its proposed contribution is their integration into an open, evidence-aware structural architecture that treats channels and their organizing methods as evolving intelligence objects.

Relevant established research families include computational geometry, trajectory similarity and alignment, reachability analysis, hybrid dynamical systems, adaptive spatial indexing, motion planning, process mining, case-based reasoning, and knowledge distillation. These are comparison targets rather than evidence of novelty. A systematic related-work review and priority assessment remain open.

Selected starting references for the distillation research include:

- Hsieh et al. (2023), *Distilling Step-by-Step! Outperforming Larger Language Models with Less Training Data and Smaller Model Sizes*, [arXiv:2305.02301](https://arxiv.org/abs/2305.02301).
- Li et al. (2023), *Symbolic Chain-of-Thought Distillation: Small Models Can Also “Think” Step-by-Step*, [arXiv:2306.14050](https://arxiv.org/abs/2306.14050).

These references motivate experimental comparisons; they do not establish the TCI hypothesis. Bibliographic and related-work review should be completed before archival release.

## 16. Research navigation and open relay

The core series develops representation (TCI-002), alignment (TCI-003), algorithms (TCI-004), indexing (TCI-005), perspectives (TCI-006), selection (TCI-007), evolution (TCI-008), graphs (TCI-009), method learning (TCI-010), hybrid computation (TCI-011), and cross-domain architecture (TCI-012).

The eight specifications define proposed interfaces. EX-001 through EX-006 support the initial kernel; EX-007 through EX-009 extend channel intelligence and transfer; EX-010 proposes controlled distillation research. The seven extensions preserve independent relay directions: selection and switching, branching, method learning, architectural migration, implicit LLM channels, active distillation, and discrete–continuous unification.

Researchers may contribute a new plugin, counterexample, benchmark, alignment method, domain adapter, or controlled learning experiment without implementing the entire architecture. Each contribution should declare assumptions, version, evidence, capability boundaries, and unresolved residuals. See [CONTENTS](../CONTENTS.md), [RELAY-INVITATION](../RELAY-INVITATION.md), and [CLAIMS-AND-EVIDENCE](../research/CLAIMS-AND-EVIDENCE.md). These links refer to planned companion assets in the v0.1.0 repository.

## 17. Conclusion

TCI begins with a small question about membership in a trajectory channel cross-section and develops a research program around the organization of process experience. Its proposed progression is from discrete trajectories to computable channels, from channels to qualified process decisions, and from process decisions to growing method intelligence.

Discrete representation makes experience addressable and organizable. Continuous representation supports measurement and generalization. Structural organization enables their cooperation. Method learning investigates when and how to use, transform, and improve these perspectives.

The long-term objective is not to replace domain mathematics or assert a particular internal mechanism of LLMs. It is to establish testable interfaces through which geometric computation, structural intelligence, professional software, and learning systems can contribute to reusable and evolving process intelligence.
