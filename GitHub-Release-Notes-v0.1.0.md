# Trajectory Channel Intelligence (TCI) — v0.1.0

## From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems

**Initial Research Release | Specification-First Research Program | Open Engineering Relay**

![Trajectory Channel Intelligence Overview](figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png)

## 1. Release overview

Trajectory Channel Intelligence (TCI) investigates how historical trajectories, represented as sequences of CCC-based structural objects, can be organized into computable, selectable and incrementally evolving trajectory channels.

The starting question is deliberately small: given a family of historical trajectories and a candidate position, how can a system construct a channel cross-section and determine whether the candidate belongs to it? This question opens a broader research direction: how can a system organize families of process paths, qualify candidate transitions, preserve counterexamples, and learn the methods that construct and transform those families?

This initial release establishes a specification-first research baseline rather than announcing a production-ready software system. It connects geometric computation, Structural Intelligence (SI), process decision intelligence, method learning and the investigation of intelligence development in large language models (LLMs).

## 2. Computing foundation

The initial computing architecture separates trajectory alignment, cross-section extraction, construction and evaluation. Trajectories need not share identical sampling positions or sampling rates. A common coordinate or explicitly defined geometric section establishes correspondence; ambiguous or missing crossings remain distinguishable from negative membership decisions.

Three initial algorithm families provide complementary construction perspectives:

- **Algorithm 11 — Centroid-radius envelope:** compute a centroid and a maximum observed distance, with a configurable extension. This is a lightweight envelope, not an outlier-resistant estimator.
- **Algorithm 12 — Observed-passage union:** construct a union of local influence regions around observed passages. This can represent disconnected and non-convex regions without automatically filling gaps between observations.
- **Algorithm 13 — Convex construction:** construct a convex hull with optional extension, or approximate it using generated interior passages and bounded hybrid evaluation. Convexity is a modeling assumption, and generated passages are not new historical evidence.

An open plugin interface permits additional construction and evaluation methods. Algorithm selection is governed by applicability, evidence, computational cost and independently qualified capability boundaries.

![Three cross-section construction algorithms](figures/Fig-004-Three-Cross-section-Construction-Algorithms.png)

The Variable-size Block Index provides a hybrid evaluation direction: certified inside and outside blocks support direct decisions, while unresolved blocks require refinement or native evaluation. Constant-time lookup is conditional on the addressing scheme and its memory cost; it is not a universal property of adaptive indexes.

## 3. Five research layers

| Layer | Research scope |
|---|---|
| L1 — Cross-section Computing Primitives | CCC representation, alignment, geometry, indexing and qualification |
| L2 — Trajectory Channel Intelligence | Multi-perspective localization, selection, switching, branching and typed channel graphs |
| L3 — Growing Method Intelligence | Method discovery, selection, composition, imitation, transfer and evolution |
| L4 — AI-Native Process Architecture | Reusable structural primitives and inheritance-based migration of professional software |
| L5 — Intelligence Development | Implicit logical channel hypotheses and active, controlled distillation experiments |

Discrete–Continuous Perspective Unification is a cross-cutting research direction. It investigates discrete and continuous representations as complementary perspectives of shared structural objects, with explicit transformation errors, applicability limits and qualification requirements. It does not assert universal mathematical equivalence.

## 4. From membership to growing process intelligence

A channel is more than a geometric envelope. A channel graph can organize relationships among experience families and candidate process paths. Similarity, overlap, correspondence, refinement, lineage, dependency and transition relationships have distinct semantics. Only independently qualified transition relationships can support executable switching decisions, subject to current state, constraints and authorization.

Two-Ways CCC provides a research perspective for forward exploration of candidate paths and reverse localization of conditions needed to reach a desired state. Reverse reasoning is not necessarily an inverse computation or proof of reachability.

Residual-driven evolution investigates local repair, expansion, contraction, refinement, branching, merging and method replacement. Constrained Delta Evolution (CDE) provides the proposed governance pattern: stage a candidate change, qualify it independently, publish a versioned snapshot or retain the previous one. Rollback of a computational snapshot does not undo external actions.

![Residual-driven channel evolution](figures/Fig-008-Residual-Driven-Channel-Evolution.png)

## 5. Growing Method Intelligence

TCI investigates two complementary directions:

1. Learning methods that construct, evaluate, select and evolve trajectory channels.
2. Using trajectory channels to organize families of problem-solving methods and their variations.

A method trajectory records a particular problem-solving path. A method channel organizes a family of related paths, their applicability conditions, alternative branches and counterexamples. Method learning concerns the reusable intelligence that selects, generates, qualifies and transforms such paths; it is not equivalent to reproducing a single chain of thought.

This direction connects TCI with Method Evolution and Transfer (MET), Dynamic Growing Method Learning and Iterative Localization (DGML-IFL), Imitation-Based Method Transfer (IBMT), and Growing Rule and Method Intelligence (GRMI).

## 6. Cross-domain applications and architectural migration

Two candidate engineering projects provide complementary validation environments:

- **Market Informetrics and Structural Intelligence (MI-SESI):** event sequences, market pattern families, changing regimes and method qualification.
- **AI Geometrics / RDI:** historical observations, spatial experience families, evidence localization and active observation planning.

The objective is to test whether shared computational primitives reduce integration and maintenance effort while preserving independent domain semantics and validation. Neither application is presented as a validated trading or mineral exploration system.

TCI also proposes an inheritance-based migration path for existing professional software: algorithm encapsulation, structural alignment, AI-assisted method orchestration, and growing method intelligence. Existing domain algorithms remain valuable assets; the proposal does not require their wholesale replacement.

![AI-native architectural migration](figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png)

## 7. Logical trajectory channels and active intelligence development

TCI explores the hypothesis that large-scale language learning may develop implicit intelligence over families of logical and problem-solving trajectories. Language records not only knowledge but also variations in how problems are approached, solved and explained.

The proposed active trajectory channel distillation program compares answer-only supervision, knowledge-matched supervision, single ordered rationales, shuffled rationales, multiple valid rationales, explicitly structured channels, and channels augmented with counterexamples and switching information.

The central question is whether explicit channel organization contributes measurable benefits beyond matched multi-rationale supervision. Evaluation should include unseen valid paths, invalid-path detection, repair, switching and transfer, with matched data and compute budgets and controls for format and information content.

Behavioral generalization, internal representation and causal mechanism are separate levels of evidence. The release does not claim that LLMs have been shown to implement explicit CCC structures or trajectory channels internally, or that channel distillation is already superior to existing methods.

![Active trajectory channel distillation](figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

## 8. Research assets

The v0.1.0 repository baseline is organized around the following planned inventory:

| Asset family | Count | Navigation |
|---|---:|---|
| Papers | 12 | [Papers](papers/) |
| Specifications | 8 | [Specifications](specs/) |
| Examples | 10 | [Examples](examples/) |
| Extensions | 7 | [Extensions](extensions/) |
| Research documents | 6 | [Research](research/) |
| Architecture figures | 14 | [Figure index](FIGURE-INDEX.md) |

The 43 core research texts organize eight structural research claims, ten testable hypotheses and thirteen candidate research relay directions. Examples provide analytical or computational fixtures and proposed experiments; their inclusion does not establish independent replication or production readiness.

## 9. Bottom-up implementation and validation

Four proposed validation gates organize subsequent engineering work:

| Gate | Scope |
|---|---|
| I | Computing foundation: alignment, three construction families, native evaluation and conservative indexing |
| II | Channel intelligence: multi-perspective localization, qualified switching and reversible evolution |
| III | Growing method intelligence and applications: method selection, transfer and cross-domain reuse |
| IV | Intelligence development: controlled distillation, behavioral tests and mechanistic investigation |

The recommended first contribution is a small independently reproducible computing core. Compare indexed membership against native evaluation, preserve boundary cases, measure construction and query costs, and retain counterexamples before adding autonomous method learning.

## 10. Research status and limitations

- The release is a research and specification baseline; no complete implementation or production deployment is asserted.
- Familiar geometric operations, adaptive indexing and graph algorithms are foundations, not claimed inventions of TCI. The proposed contribution concerns their structural organization, qualification, evolution and integration with method learning.
- Geometric membership does not establish domain correctness, transition feasibility, causal validity or execution authorization.
- Residuals are not automatically calibrated confidence scores. Missing evidence is not negative evidence.
- Research hypotheses, including the LLM channel hypothesis, remain open to falsification. No systematic literature review, independent replication or LLM training result is claimed by these release notes.
- Repository inventory, relative links, figure semantics, licensing and citation metadata should be checked against the final release commit before publication.

## 11. Start here

- [README](README.md) — overall research framework.
- [START-HERE](START-HERE.md) — reading paths and implementation entry points.
- [CONTENTS](CONTENTS.md) — complete asset navigation.
- [GLOSSARY](GLOSSARY.md) — terminology and semantic boundaries.
- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) — research claim status.
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) — proposed controlled tests.
- [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) — engineering validation sequence.
- [Future Directions](FUTURE-DIRECTIONS.md) — longer-term research opportunities.
- [Relay Invitation](RELAY-INVITATION.md) — independent contribution opportunities.
- [Implementation](implementation/README.md) — implementation entry point.
- [Changelog](CHANGELOG.md) — version history.

## 12. Open engineering relay

Researchers and engineers are invited to contribute small, independently qualified research relays: implementations, counterexamples, benchmarks, alternative methods, domain adapters, literature comparisons and controlled experiments. Negative and inconclusive results are welcome when their conditions and evidence are traceable.

Contributions should identify the relevant research claim or hypothesis, baseline, assumptions, reproducible procedure, evidence, limitations and newly discovered residuals. Larger contributions may be organized as independent relay modules or linked research repositories.

## 13. Citation and release metadata

**Suggested citation:** Tan, Sizhe. *Trajectory Channel Intelligence (TCI): From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*. Version 0.1.0.

See [CITATION.cff](CITATION.cff) for citation metadata and [LICENSE](LICENSE) for applicable terms. The official publication date and DOI should be taken from the published GitHub release and associated Zenodo record once available. No DOI is assigned in this draft.

---

A trajectory records a path. A channel organizes a family of paths. A qualified channel graph makes candidate relationships and transitions explicit. Growing method intelligence investigates how the methods that construct, select and transform those channels can themselves evolve.

**Build the smallest qualified computation first. Preserve the residuals. Let independent evidence determine the next intelligence to grow.**
