# Changelog

**Trajectory Channel Intelligence (TCI)**  
*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

All notable changes to this research program should be recorded in this file. The format follows the general conventions of Keep a Changelog, adapted for a specification-first research repository. Version numbers identify research releases; they do not certify implementation completeness or scientific validity.

## [Unreleased]

No post-v0.1.0 changes are recorded yet. Future accepted changes should be listed here before publication. Candidate research tasks remain in [Future Directions](FUTURE-DIRECTIONS.md) and [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md), rather than being represented as completed changes.

## [0.1.0] — Initial research release (prepared 2026-12-07)

**Release status:** Initial specification-first research baseline. The preparation date is not a verified publication date. Confirm the actual release date when publishing the GitHub release and DOI record.

DOI: 10.5281/zenodo.25031209

### Added — Computing foundation

- Generalized CCC-based representation of trajectories, trajectory occurrences, passages and channels, preserving structural context alongside metric-space positions.
- Independent trajectory alignment and cross-section extraction contracts, including unequal sampling, multiple crossings, missing evidence and ambiguous correspondence.
- Open cross-section computation plugin architecture with three initial algorithm families:
  - Algorithm 11: centroid-radius envelope with configurable extension.
  - Algorithm 12: observed-passage union with local influence regions.
  - Algorithm 13: direct convex-region construction or generated-passage approximation with explicit coverage limitations.
- An extensible interface for subsequent algorithm families, without requiring a single universal geometric model.
- Variable-size Block Index and conservative hybrid qualification: certified inside, certified outside, or unresolved with native boundary evaluation.
- Multi-granularity and multi-perspective organization, with explicit applicability and approximation boundaries.

### Added — Channel intelligence

- Channel localization, candidate selection and qualified switching.
- Typed trajectory channel graphs separating similarity, overlap, correspondence, refinement, lineage, dependency and transition relationships.
- Forward candidate search and reverse requirement localization inspired by Two-Ways CCC.
- Independent contracts for geometric membership, evidence qualification, domain qualification, execution authorization and outcome observation.
- Residual-driven channel repair, expansion, contraction, refinement, splitting, branching and merging as candidate operations rather than automatic updates.
- Versioned candidate deltas, independent qualification, atomic publication and rollback semantics inspired by Constrained Delta Evolution (CDE).

### Added — Growing method intelligence

- Method objects and capability boundaries for cross-section construction, alignment, indexing, perspective transformation and channel evolution.
- A distinction between experience learning, method learning and learning methods of method learning.
- Method trajectories and method channels as candidate reusable intelligence objects.
- Active imitation, transfer, counterexample-driven repair and qualified method selection as research directions.
- Discrete–continuous hybrid structural computation and learnable perspective transformation as cross-cutting research hypotheses.

### Added — Applications and architectural migration

- Inheritance-based migration of existing professional software toward AI-native structural process intelligence through algorithm encapsulation, structural alignment, AI-assisted orchestration and growing method intelligence.
- Candidate shared computing primitives for Market Informetrics (MI-SESI) and AI Geometrics (RDI), while preserving independent domain semantics and qualification requirements.
- A proposed structural process intermediate representation connecting trajectories, channels, typed graphs and reusable method assets.

### Added — Intelligence development research

- The hypothesis of implicit logical trajectory channel intelligence in large language models.
- Active trajectory channel distillation as a proposed extension of answer-level and chain-of-thought supervision.
- A controlled G0–G6 experimental design distinguishing answer supervision, knowledge controls, single and multiple reasoning paths, shuffled paths, structured channels and counterexample/switching supervision.
- Separate behavioral, representational and causal evidence requirements for claims about LLM intelligence.
- Language Scaling research directions involving logical path diversity, coverage, resolution, connectivity and transfer.

### Added — Research asset baseline

The following inventory defines the intended v0.1.0 repository structure. File presence and link integrity must be checked against the assembled release.

| Asset family | Count | Scope |
|---|---:|---|
| Papers | 12 | TCI-001–TCI-012 |
| Specifications | 8 | SPEC-001–SPEC-008 |
| Examples | 10 | EX-001–EX-010 |
| Extensions | 7 | EXT-001–EXT-007 |
| Research documents | 6 | Claims, hypotheses, residuals, roadmap, baselines and registry |
| Figures | 14 | Fig-001–Fig-014 |

See [Contents](CONTENTS.md), [Figure Index](FIGURE-INDEX.md), [Glossary](GLOSSARY.md) and [Start Here](START-HERE.md) for canonical navigation. Root-level release metadata, citation records and implementation/relay entry points are part of the intended release packaging.

### Added — Research governance

- Eight structural research claims (RC-01–RC-08) and ten testable hypotheses (H-01–H-10).
- A claim/evidence registry distinguishing specifications, analytical results, computational checks, empirical evidence, independent replication and mechanistic evidence.
- Four proposed validation gates: computing foundation; channel intelligence; growing method intelligence and applications; intelligence development.
- Thirteen candidate Research Relay Pieces (RP-001–RP-013), with modular contribution and evidence-return guidance.
- A separation between observed, derived and generated evidence, and between evidence origin and qualification status.

### Evidence and limitations at this baseline

- The release is primarily a research design and specification baseline, not a completed production system.
- EX-005 includes a bounded synthetic indexing experiment reporting agreement with native membership evaluation. Its fixture, workload and addressing assumptions limit the result; independent replication, measured latency and measured memory consumption remain outstanding.
- Other examples should be interpreted according to their individual execution and evidence status. Analytical fixtures and proposed experiments must not be counted as empirical validation.
- Centroid envelopes, unions of influence regions, convex hulls, spatial indexes and interpolation have established precedents. TCI does not claim their invention.
- General cross-domain benefits, autonomous method learning, LLM logical channel mechanisms and independent benefits of structured channel distillation remain open research propositions.
- No production readiness, universal accuracy, universal constant-time lookup, or lossless discrete–continuous transformation is asserted.
- The assembled repository, figure semantics, external references, citation metadata and publication identifiers require release-time review.

### Changed, Deprecated, Removed, Fixed and Security

No changes relative to an earlier public TCI release are recorded. This is the initial baseline; no prior release is assumed. No security audit or production safety certification is claimed.

## Version evolution policy

The following is a proposed repository convention, inspired by semantic versioning but adapted to research assets.

| Version change | Intended meaning |
|---|---|
| Patch (0.1.x) | Editorial corrections, figure repairs, link fixes, reproducibility clarifications or compatible specification corrections |
| Minor (0.x.0) | New qualified computing components, substantive research extensions, new experiments or significant compatible interface additions |
| Major (x.0.0) | Deliberate research baseline transition or substantial incompatible changes to core contracts |

During the 0.x research phase, interfaces may change incompatibly. Every incompatible change must be explicitly identified, regardless of the version increment. A major version does not itself establish scientific maturity.

Research claim versions, method versions, dataset versions and channel snapshot versions should remain independently addressable. A repository release can contain assets at different lifecycle stages.

## Recording future changes

Use the following categories when applicable:

- **Added:** new research assets, algorithms, interfaces, fixtures or evidence.
- **Changed:** modified semantics, assumptions, contracts or research scope.
- **Deprecated:** retained assets scheduled for replacement.
- **Removed:** assets removed from the active baseline, with historical references preserved where possible.
- **Fixed:** corrected errors, inconsistencies or reproducibility defects.
- **Security:** security-related corrections or limitations, when relevant.
- **Evidence:** new analytical, computational, empirical, replication or mechanistic results.
- **Research Residuals:** newly identified limitations, counterexamples and unresolved questions.

A change entry should identify affected assets, claim and hypothesis references, evidence status, compatibility implications and any required migration or requalification. Negative results and superseded claims should remain traceable rather than silently disappearing.

### Candidate change record

```yaml
change_id: null
release: Unreleased
category: Changed
summary: null
affected_assets: []
claim_refs: []
hypothesis_refs: []
evidence_refs: []
relay_refs: []
compatibility: not_assessed
qualification: pending
migration_required: null
residual_refs: []
```

This is a suggested record format, not an implemented release-management schema.

## Relay integration and release qualification

A proposed Relay Piece does not become part of the released baseline merely because it exists. Before integration, identify its scope, review its evidence and counterexamples, check affected contracts, and determine whether it should be accepted, revised, deferred or maintained as a separate branch.

Before publishing a release:

1. Review the repository inventory and relative links against the actual release tree.
2. Review terminology, formulas, figures and specification compatibility.
3. Record the execution status of examples and the evidence supporting each changed claim.
4. Preserve unresolved residuals, negative results and relevant historical versions.
5. Synchronize release notes, citation metadata and archive metadata with the actual version and publication date.
6. Verify the published tag and DOI record before adding persistent identifiers to the documentation.

Rollback of a research baseline restores a documented version; it does not erase historical evidence or reverse external actions.

## Related documents

- [README](README.md)
- [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md)
- [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md)
- [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md)
- [Future Directions](FUTURE-DIRECTIONS.md)
- [Relay Invitation](RELAY-INVITATION.md)

---

*A growing research program should preserve not only what it has added, but also what it has corrected, rejected, qualified and learned.*
