# Contents — Trajectory Channel Intelligence (TCI)

*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Target release:** v0.1.0 · Specification-first research program and open engineering relay.

This index describes the intended repository layout. It is a navigation manifest, not a certification of implementation, experimental validation, or publication. Start with [README](README.md) for the research overview and [START-HERE](START-HERE.md) for audience-specific reading paths.

## 1. Root-level navigation

| File | Purpose |
|---|---|
| [README.md](README.md) | Research overview |
| [START-HERE.md](START-HERE.md) | Reading and implementation entry points |
| [CONTENTS.md](CONTENTS.md) | Complete asset index |
| [GLOSSARY.md](GLOSSARY.md) | Terminology and semantic boundaries |
| [FIGURE-INDEX.md](FIGURE-INDEX.md) | Figure captions and placement |
| [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md) | Longer-term research directions |
| [RELAY-INVITATION.md](RELAY-INVITATION.md) | Independent contribution entry points |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| [LICENSE](LICENSE) | Applicable licensing terms |
| [CITATION.cff](CITATION.cff) | Citation metadata |
| [zenodo.json](.zenodo.json) | Deposit metadata; rename locally if required by the release workflow |
| [GitHub-Release-Notes-v0.1.0.md](GitHub-Release-Notes-v0.1.0.md) | Release scope and limitations |
| [ResearchGate-Description.txt](ResearchGate-Description.txt) | ResearchGate description |
| [TCI-v0.1.0-ResearchGate-Overview.pdf](TCI-v0.1.0-ResearchGate-Overview.pdf) | Research overview PDF |

## 2. Core research assets

The planned core consists of 12 papers, 8 specifications, 10 examples, 7 extensions and 6 research documents (43 texts). Examples may contain analytical fixtures, executable demonstrations or proposed experiments; consult each document for execution status.

### Papers (12)

| Document | Scope |
|---|---|
| [TCI-001-Overview-and-Research-Framework.md](papers/TCI-001-Overview-and-Research-Framework.md) | Research framework and five-layer architecture |
| [TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md](papers/TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md) | CCC objects, trajectories, channels and provenance |
| [TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md](papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md) | Common coordinates, alignment and crossing extraction |
| [TCI-004-Open-Cross-section-Computation-Algorithms.md](papers/TCI-004-Open-Cross-section-Computation-Algorithms.md) | Centroid-radius, passage union, convex construction and open plugins |
| [TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md](papers/TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md) | Conservative blocks, hashing and native boundary evaluation |
| [TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md](papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md) | Granularity, perspective and structural correspondence |
| [TCI-007-Channel-Localization-Selection-and-Switching.md](papers/TCI-007-Channel-Localization-Selection-and-Switching.md) | Localization, selection and qualified switching |
| [TCI-008-Residual-Driven-Channel-Evolution.md](papers/TCI-008-Residual-Driven-Channel-Evolution.md) | Residual localization, candidate deltas and reversible evolution |
| [TCI-009-Trajectory-Channel-Graph-Intelligence.md](papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md) | Typed channel graphs and state-dependent transitions |
| [TCI-010-Channel-Based-Growing-Method-Intelligence.md](papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md) | Method capability boundaries, selection and learning |
| [TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md](papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) | Discrete–continuous hybrid computation and transformation |
| [TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md](papers/TCI-012-Cross-Domain-Applications-and-AI-Native-Architecture.md) | Cross-domain reuse and inheritance-based architectural migration |

### Specifications (8)

| Document | Scope |
|---|---|
| [SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md](specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md) | Versioned CCC trajectory and channel objects |
| [SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md](specs/SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md) | Alignment and extraction contracts; ambiguity and missing evidence |
| [SPEC-003-Cross-section-Computation-Plugin-Interface.md](specs/SPEC-003-Cross-section-Computation-Plugin-Interface.md) | Build, evaluate and optional update plugin contracts |
| [SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md](specs/SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md) | Block certificates, addressing and exact fallback |
| [SPEC-005-Qualification-Residual-and-Evidence-Contract.md](specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md) | Membership, evidence, domain qualification and residual semantics |
| [SPEC-006-Channel-Graph-and-Switching-Interface.md](specs/SPEC-006-Channel-Graph-and-Switching-Interface.md) | Typed edges, forward search and reverse requirements |
| [SPEC-007-Incremental-Channel-Evolution-and-Rollback.md](specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md) | Candidate snapshots, qualification, publication and rollback |
| [SPEC-008-Method-Selection-and-Learning-Interface.md](specs/SPEC-008-Method-Selection-and-Learning-Interface.md) | Method registry, capability boundaries and learning interfaces |

### Examples (10)

| Document | Scope |
|---|---|
| [EX-001-Centroid-Radius-Channel-Lab.md](examples/EX-001-Centroid-Radius-Channel-Lab.md) | Centroid-radius construction and membership |
| [EX-002-Observed-Passage-Union-Lab.md](examples/EX-002-Observed-Passage-Union-Lab.md) | Union of observed passage neighborhoods |
| [EX-003-Convex-Channel-Construction-Lab.md](examples/EX-003-Convex-Channel-Construction-Lab.md) | Convex hull and generated interior coverage |
| [EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md](examples/EX-004-Non-Convex-and-Multi-Center-Channel-Lab.md) | Non-convex and disconnected regions |
| [EX-005-Variable-size-Block-Index-Lab.md](examples/EX-005-Variable-size-Block-Index-Lab.md) | Adaptive block indexing and native evaluation comparison |
| [EX-006-Unaligned-Trajectory-Cross-section-Lab.md](examples/EX-006-Unaligned-Trajectory-Cross-section-Lab.md) | Unequal sampling, multiple crossings and alignment |
| [EX-007-Channel-Selection-and-Switching-Lab.md](examples/EX-007-Channel-Selection-and-Switching-Lab.md) | Guarded transitions and resource-constrained path selection |
| [EX-008-Residual-Driven-Channel-Branching-Lab.md](examples/EX-008-Residual-Driven-Channel-Branching-Lab.md) | Counterexamples, local repair and contextual branching |
| [EX-009-Cross-Domain-Method-Selection-Lab.md](examples/EX-009-Cross-Domain-Method-Selection-Lab.md) | Cross-domain method selection and negative transfer |
| [EX-010-Active-Logical-Channel-Distillation-Lab.md](examples/EX-010-Active-Logical-Channel-Distillation-Lab.md) | Controlled logical path distillation experiment design |

### Extensions (7)

| Document | Scope |
|---|---|
| [EXT-001-Selection-and-Channel-Switching-Intelligence.md](extensions/EXT-001-Selection-and-Channel-Switching-Intelligence.md) | Active selection and qualified channel switching |
| [EXT-002-Residual-Driven-Channel-Branching-Intelligence.md](extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md) | Residual-driven experience and method branching |
| [EXT-003-Cross-section-and-Channel-Method-Learning.md](extensions/EXT-003-Cross-section-and-Channel-Method-Learning.md) | Learning methods for channels and channels for methods |
| [EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md](extensions/EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md) | Inheritance-based migration of professional software |
| [EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md](extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) | Hypothesis of implicit logical trajectory channels in LLMs |
| [EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md](extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md) | Active probing and controlled channel distillation |
| [EXT-007-Discrete-Continuous-Perspective-Unification.md](extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md) | Discrete and continuous views of shared structural objects |

### Research documents (6)

| Document | Scope |
|---|---|
| [CLAIMS-AND-EVIDENCE.md](research/CLAIMS-AND-EVIDENCE.md) | Claim scope, evidence classes and current support |
| [TESTABLE-HYPOTHESES.md](research/TESTABLE-HYPOTHESES.md) | H-01–H-10 and controlled experimental designs |
| [OPEN-RESIDUALS-AND-RELAY.md](research/OPEN-RESIDUALS-AND-RELAY.md) | Open problems and candidate research relays |
| [MVP-VALIDATION-ROADMAP.md](research/MVP-VALIDATION-ROADMAP.md) | Four validation gates and implementation priorities |
| [BASELINES-AND-RELATED-WORK.md](research/BASELINES-AND-RELATED-WORK.md) | Established methods, comparison baselines and literature relay |
| [STRUCTURAL-CLAIMS-REGISTRY.md](research/STRUCTURAL-CLAIMS-REGISTRY.md) | Stable claim identities, dependencies and versioned qualification |

## 3. Figure inventory (14)

See [FIGURE-INDEX.md](FIGURE-INDEX.md) for detailed captions. Primary placements below are recommendations; figures are conceptual illustrations, not experimental evidence.

| Figure | Primary placement |
|---|---|
| [Fig-001-Trajectory-Channel-Intelligence-Overview.png](figures/Fig-001-Trajectory-Channel-Intelligence-Overview.png) | TCI-001; README |
| [Fig-002-CCC-Trajectory-and-Channel-Representation.png](figures/Fig-002-CCC-Trajectory-and-Channel-Representation.png) | TCI-002 |
| [Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png](figures/Fig-003-Trajectory-Alignment-and-Cross-section-Extraction.png) | TCI-003 |
| [Fig-004-Three-Cross-section-Construction-Algorithms.png](figures/Fig-004-Three-Cross-section-Construction-Algorithms.png) | TCI-004 |
| [Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png](figures/Fig-005-Variable-size-Block-Index-and-Boundary-Qualification.png) | TCI-005 |
| [Fig-006-Multi-Granularity-and-Multi-Perspective-Channels.png](figures/Fig-006-Multi-Granularity-and-Multi-Perspective-Channels.png) | TCI-006 |
| [Fig-007-Channel-Localization-Selection-and-Switching.png](figures/Fig-007-Channel-Localization-Selection-and-Switching.png) | TCI-007; EXT-001 |
| [Fig-008-Residual-Driven-Channel-Evolution.png](figures/Fig-008-Residual-Driven-Channel-Evolution.png) | TCI-008; EXT-002 |
| [Fig-009-Trajectory-Channel-Graph-Intelligence.png](figures/Fig-009-Trajectory-Channel-Graph-Intelligence.png) | TCI-009 |
| [Fig-010-Channel-Based-Growing-Method-Intelligence.png](figures/Fig-010-Channel-Based-Growing-Method-Intelligence.png) | TCI-010; EXT-003 |
| [Fig-011-From-Domain-Software-to-AI-Native-Architecture.png](figures/Fig-011-From-Domain-Software-to-AI-Native-Architecture.png) | TCI-012; EXT-004 |
| [Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png](figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png) | EXT-005 |
| [Fig-013-Active-Trajectory-Channel-Distillation.png](figures/Fig-013-Active-Trajectory-Channel-Distillation.png) | EXT-006 |
| [Fig-014-Discrete-Continuous-Perspective-Unification.png](figures/Fig-014-Discrete-Continuous-Perspective-Unification.png) | TCI-011; EXT-007 |

## 4. Cross-reference matrix

Identifiers in this table refer to the linked inventories above. The relationships are research and engineering dependencies, not logical implications or completed validation gates.

| Claim | Papers | Specifications | Examples | Extensions | Hypotheses |
|---|---|---|---|---|---|
| RC-01 — Generalized CCC-based Trajectory Representation | 002, 003, 006 | 001, 002 | 006 | 007 | H-01, H-04 |
| RC-02 — Open Cross-section Computation Plugin Architecture | 004 | 003, 005 | 001–004 | 003 | H-02 |
| RC-03 — Variable-size Block Index and Hybrid Qualification | 005, 011 | 004, 005 | 005 | 007 | H-03, H-10 |
| RC-04 — Trajectory Channel Selection and Switching | 006, 007, 009 | 005, 006 | 007 | 001 | H-04, H-06 |
| RC-05 — Residual-Driven Channel Evolution | 008, 009 | 005, 007 | 008 | 002 | H-05 |
| RC-06 — Channel-based Growing Method Intelligence | 010, 011 | 007, 008 | 009 | 003, 007 | H-02, H-10 |
| RC-07 — AI-Native Process Intelligence and Architectural Migration | 012 | 001–008 | 009 | 004 | H-07 |
| RC-08 — Logical Channel Intelligence and Active Distillation | 010 | 005, 008 (supporting contracts) | 010 | 005, 006 | H-08, H-09 |

Discrete–continuous perspective transformation (X-DCP) is cross-cutting, particularly RC-01, RC-03 and RC-06. It is not a ninth core claim.

## 5. Validation and implementation navigation

| Gate | Scope | Starting examples | Evidence required |
|---|---|---|---|
| I | Computing foundation | EX-001–006 | Independent membership oracle, alignment fixtures, conservative index correctness and measured resource costs |
| II | Channel intelligence | EX-007–008 | Guarded transitions, counterexamples, replay and qualified candidate evolution |
| III | Method intelligence and applications | EX-009 | Strong baselines, held-out tasks, transfer and integration cost measurements |
| IV | Intelligence development | EX-010 | Matched distillation controls, held-out logical paths and separate behavioral, representational and causal evidence |

The computing foundation can be implemented without an LLM. Gates III and IV do not retroactively determine the correctness of Gate I. See the [validation roadmap](research/MVP-VALIDATION-ROADMAP.md) for acceptance conditions and the [hypotheses](research/TESTABLE-HYPOTHESES.md) for experiment designs.

## 6. Implementation and relay

- [implementation/README.md](implementation/README.md): implementation entry point, proposed module boundaries and reproducibility requirements.
- [relay/README.md](relay/README.md): contribution conventions, candidate relay entry points and versioned integration.
- [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md): candidate RP-001–RP-013 research tasks. These identifiers do not imply that corresponding subdirectories exist.

The initial release does not require a complete autonomous method-learning engine. Proposed future source trees and experiments are not counted as delivered implementation assets.

## 7. Repository integrity and release checks

The following checks are intended for the assembled repository, rather than the staging collection of individual files:

- Verify every relative link and case-sensitive filename, including `Cross-section` and `Variable-size`.
- Verify all 43 core texts and 14 figures against this inventory; inspect figure labels for consistency with specifications.
- Confirm that generated passages are not labeled as observed evidence, and that geometric membership is not presented as domain authorization.
- Check that graph overlap and similarity are not treated as executable transitions without independent qualification.
- Check that LLM logical-channel and structured-distillation hypotheses are not described as established mechanisms or measured gains.
- Verify citation metadata, license, release tag and DOI only against actual publication records.
- Record any missing assets, broken links, unexecuted experiments or unresolved claims before release.

## 8. Index maintenance

Preserve stable document and claim identifiers when adding a relay. Update this index, the figure index and relevant cross-references together when a file is renamed, superseded or added. Keep historical claim versions and negative evidence accessible. An inventory update does not qualify a research claim; qualification belongs to the evidence and validation records.

**Navigation principle:** A research asset should be easy to locate, interpret, compare, qualify and extend without requiring the reader to reconstruct the entire research program.
