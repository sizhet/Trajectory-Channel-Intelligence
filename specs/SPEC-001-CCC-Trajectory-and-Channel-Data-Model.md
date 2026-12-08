# SPEC-001 — CCC Trajectory and Channel Data Model

**Project:** Trajectory Channel Intelligence (TCI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; implementation and interoperability not yet validated  
**Scope:** Shared structural data contracts for trajectory channel computation and evolution

## 1. Purpose

TCI organizes process experience as CCC-based trajectories, constructs computable channels from collections of trajectories, and uses those channels for localization, qualification, selection, switching, and growing method intelligence. This specification defines the minimum shared data model for these operations without prescribing a single storage engine, geometry algorithm, or learning architecture.

![CCC trajectory and channel representation](../figures/Fig-002-CCC-Trajectory-and-Channel-Representation.png)

The model supports physical trajectories, encoded metric-space trajectories, event sequences, logical reasoning traces, and method execution traces. Their shared organization does not imply identical metrics, causal semantics, or qualification criteria.

The keywords MUST, MUST NOT, SHOULD, and MAY indicate proposed interoperability requirements within this specification, not claims of implemented conformance.

## 2. Design principles

- Preserve native CCC identity, structure, context, and evidence; metric coordinates are a perspective, not a replacement for native information.
- Separate observations, derived representations, generated hypotheses, and qualification decisions.
- Separate a trajectory collection from a constructed channel and a channel from its index.
- Separate geometric membership from domain validity, process reachability, and execution authorization.
- Make perspectives, units, alignment, algorithms, and versions explicit.
- Support incremental, reversible structural evolution without rewriting historical evidence.
- Allow domain and method trajectories to share contracts while retaining distinct semantic types.

## 3. Object hierarchy

| Object | Meaning | Primary dependencies |
|---|---|---|
| Native CCC | Structural experience or state object | Domain schema, evidence |
| CCC sample | Occurrence of a CCC in a trajectory | Native CCC, position perspective |
| Trajectory | Ordered sequence or trace of samples | Ordering semantics, context |
| Trajectory bundle | Collection of trajectory references | Inclusion policy |
| Alignment | Mapping to a common channel coordinate | Trajectory versions, alignment method |
| Passage | Extracted crossing or stage occurrence | Alignment, source samples |
| Cross-section | Computable local channel region | Passages, construction plugin |
| Channel | Organized family of sections and supporting experience | Bundle, alignment, perspective |
| Channel graph | Typed relations among channels | Channel versions, edge contracts |
| Method record | Reusable computation or decision capability | Method identity, capability boundary |

A bundle is not automatically a channel. A channel is not automatically a feasible process corridor. A graph relation is not automatically a qualified transition.

## 4. Identity, typing and versioning

Each persistent object MUST have an object identifier, a revision identifier, and a type identifier. A reference MUST resolve to a specific revision for reproducible computation. A mutable alias such as `latest` MAY be used for discovery but MUST be resolved before evaluation or publication.

```yaml
object_id: trajectory:demo:001
revision: '1'
type_id: tci:Trajectory
schema_version: '0.1.0'
```

Type identifiers are illustrative local names compatible with future Universal Type and Name (UTN) integration; this specification does not define a global UTN registry. Identifiers MUST NOT be reused for unrelated objects. Revision identifiers are opaque strings; implementations MUST NOT infer chronological order from their lexical ordering.

A common reference has the following form:

```yaml
object_id: trajectory:demo:001
revision: '1'
```

Records SHOULD include creation time, producer identity, provenance references, and content integrity metadata where appropriate. Immutable revisions and dependency references are required for published snapshots. Physical deletion and retention are subject to applicable governance; immutability does not override legal deletion obligations.

## 5. Native CCC and sample model

A CCC sample is an occurrence of a native CCC object in a trajectory. Conceptually:

$$s_i=(id_i,c_i,o_i,P_i,A_i,E_i)$$

where $c_i$ references native CCC, $o_i$ is ordering information, $P_i$ contains zero or more position views, $A_i$ contains occurrence-specific attributes, and $E_i$ references evidence. The notation is a local TCI contract, not a redefinition of CCC internals.

```yaml
sample_id: s001
native_ccc_ref: {object_id: 'ccc:demo:001', revision: '1'}
ordinal: 0
observed_at: '2026-01-01T00:00:00Z'
positions:
  - perspective_ref: {object_id: 'perspective:xy', revision: '1'}
    coordinates: [0.0, 1.0]
attributes:
  event_type: observation
evidence_refs:
  - {object_id: 'evidence:demo:001', revision: '1'}
origin: observed
```

The sample identifier MUST be unique within its trajectory revision. The same native CCC MAY occur multiple times. The ordinal denotes sequence order, not necessarily elapsed time or distance. A timestamp MAY be absent; missing timestamps MUST NOT be silently replaced with zero or fabricated observation times.

Coordinates MUST be finite real values of the declared dimension when a Euclidean view is used. Missing positions MUST be represented explicitly by absence or a documented missing-value status, never by an arbitrary coordinate. Non-Euclidean or symbolic positions require a separate typed representation and compatible plugins.

## 6. Perspective and metric contract

A perspective defines how native CCC objects are represented for a particular computation. A metric is a separately identified computational choice within that perspective.

```yaml
object_id: perspective:xy
revision: '1'
type_id: tci:Perspective
schema_version: '0.1.0'
representation: euclidean_vector
dimension: 2
axes:
  - {name: x, unit: m}
  - {name: y, unit: m}
frame_id: demo-local-frame
metric: {kind: euclidean}
normalization: {kind: identity}
```

A production perspective SHOULD additionally declare its encoding method, training or fitting dependencies, applicability, missing-value policy, numerical precision, and known distortion or information-loss bounds where available.

Coordinate comparison MUST use compatible perspective revisions, frames, units, normalization, and metrics, or a qualified transformation between them. A Euclidean distance in an embedding MUST NOT be interpreted as physical distance or logical correctness without an independently justified mapping.

Different perspectives MAY share native CCC references. Membership in independent projected regions does not imply membership in a joint native region. Cross-perspective fusion therefore requires an explicit method and qualification contract.

## 7. Trajectory

A trajectory is an ordered sequence of CCC occurrences:

$$T=(s_0,s_1,\ldots,s_{n-1}).$$

```yaml
object_id: trajectory:demo:001
revision: '1'
type_id: tci:Trajectory
schema_version: '0.1.0'
trajectory_kind: domain
ordering: {kind: ordinal, direction: forward}
context: {scenario_id: synthetic-demo}
samples:
  - sample_id: s001
    ordinal: 0
    native_ccc_ref: {object_id: 'ccc:demo:001', revision: '1'}
    positions:
      - perspective_ref: {object_id: 'perspective:xy', revision: '1'}
        coordinates: [0.0, 1.0]
    origin: observed
    evidence_refs: [{object_id: 'evidence:demo:001', revision: '1'}]
  - sample_id: s002
    ordinal: 1
    native_ccc_ref: {object_id: 'ccc:demo:002', revision: '1'}
    positions:
      - perspective_ref: {object_id: 'perspective:xy', revision: '1'}
        coordinates: [1.0, 1.2]
    origin: observed
    evidence_refs: [{object_id: 'evidence:demo:002', revision: '1'}]
```

The inline sample representation is an MVP serialization choice. Large trajectories MAY store ordered sample references or chunked arrays. Logical ordering MUST remain reconstructable. Duplicate timestamps, repeated coordinates, loops, and unequal sampling intervals are permitted unless a declared plugin excludes them. A trajectory with one sample MAY be stored but may be insufficient for alignment or interpolation. Empty trajectories MUST NOT contribute geometric passages.

Method trajectories use `trajectory_kind: method` and retain task context, invoked method revisions, intermediate states, results, and qualification evidence. They MUST NOT be treated as domain trajectories merely because they share a coordinate representation.

## 8. Trajectory bundle

A bundle is a versioned collection of trajectory references selected for a declared purpose.

```yaml
object_id: bundle:demo:001
revision: '1'
type_id: tci:TrajectoryBundle
schema_version: '0.1.0'
trajectory_refs:
  - {object_id: 'trajectory:demo:001', revision: '1'}
  - {object_id: 'trajectory:demo:002', revision: '1'}
inclusion_policy: {kind: explicit_selection}
context: {scenario_id: synthetic-demo}
```

Bundles MAY contain heterogeneous trajectories for discovery. Construction plugins MUST reject or explicitly partition incompatible inputs. Inclusion in a bundle does not certify the trajectory as correct, representative, independent, or safe. Training, validation, and test membership SHOULD be recorded separately, with source and time grouping where needed to prevent leakage.

## 9. Alignment and common channel coordinate

A channel uses a declared coordinate $u$ to associate comparable stages across trajectories. It may represent time, distance, normalized progress, event stage, or a logical process coordinate. Sample ordinal alone is not a valid cross-trajectory alignment unless that correspondence is established.

An alignment record MUST identify source trajectory revisions, the channel coordinate definition, the alignment method revision, its parameters, valid domain, and unresolved or ambiguous correspondences. Multiple crossings MUST be retained or resolved by an explicit policy. Extrapolation MUST be distinguished from interpolation.

```yaml
object_id: alignment:demo:001
revision: '1'
type_id: tci:Alignment
schema_version: '0.1.0'
bundle_ref: {object_id: 'bundle:demo:001', revision: '1'}
coordinate: {kind: normalized_progress, unit: '1', domain: [0.0, 1.0]}
method_ref: {object_id: 'method:alignment:demo', revision: '1'}
ambiguity_policy: retain_all
```

The detailed mapping and extraction interfaces are specified in [SPEC-002](SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md).

## 10. Passage and provenance

A passage represents a crossing or comparable occurrence at a channel coordinate. It is not necessarily an original sample.

```yaml
passage_id: p001
trajectory_ref: {object_id: 'trajectory:demo:001', revision: '1'}
alignment_ref: {object_id: 'alignment:demo:001', revision: '1'}
u: 0.5
perspective_ref: {object_id: 'perspective:xy', revision: '1'}
coordinates: [0.5, 1.1]
origin: derived
source_sample_ids: [s001, s002]
derivation:
  method: linear_interpolation
  fraction: 0.5
qualification_refs: []
```

Origin and qualification are orthogonal:

| Origin | Meaning |
|---|---|
| observed | Directly recorded occurrence, subject to measurement limitations |
| derived | Computed from identified source evidence using a declared transformation |
| generated | Proposed or synthesized occurrence not directly established by observation |

A qualified generated passage remains generated. An observed passage may fail a domain qualification. A derived passage MUST retain its derivation lineage. Generated convex interior points MUST NOT be counted as independent historical observations. Passage identity MUST distinguish multiple crossings from the same trajectory at the same coordinate.

## 11. Cross-section

A cross-section is a local computable region or predicate at a specified channel coordinate, under a declared perspective and construction method. A geometric section may use a local coordinate frame or hyperplane; a logical stage may use a typed predicate rather than a physical plane.

```yaml
object_id: section:demo:050
revision: '1'
type_id: tci:CrossSection
schema_version: '0.1.0'
u: 0.5
alignment_ref: {object_id: 'alignment:demo:001', revision: '1'}
perspective_ref: {object_id: 'perspective:xy', revision: '1'}
construction:
  plugin_ref: {object_id: 'plugin:passage-union', revision: '1'}
  parameters: {radius: 0.2, boundary: closed}
passage_refs:
  - {object_id: 'passage-set:demo:050', revision: '1'}
representation:
  kind: ball_union
  centers: [[0.5, 1.1], [0.5, 1.5]]
  radii: [0.2, 0.2]
qualification_refs: []
```

The example assumes coordinates already expressed in the evaluation frame; it does not establish a perpendicular geometric section. The plugin MUST declare its supported representation, dimension, boundary convention, numerical tolerance, and handling of insufficient inputs. Parameters MUST be reproducible. An empty passage set MUST NOT silently produce an all-accepting region.

The centroid-radius, passage-union, and convex-region plugins share this envelope but have distinct payloads. See [SPEC-003](SPEC-003-Cross-section-Computation-Plugin-Interface.md).

## 12. Channel

A channel binds a trajectory bundle, alignment, perspective, section collection, and qualification context into a versioned intelligence object.

```yaml
object_id: channel:demo:001
revision: '1'
type_id: tci:TrajectoryChannel
schema_version: '0.1.0'
channel_kind: domain
bundle_ref: {object_id: 'bundle:demo:001', revision: '1'}
alignment_ref: {object_id: 'alignment:demo:001', revision: '1'}
perspective_ref: {object_id: 'perspective:xy', revision: '1'}
sections:
  - u: 0.5
    section_ref: {object_id: 'section:demo:050', revision: '1'}
coverage: {kind: discrete_sections}
inter_section_policy: unsupported
qualification_refs: []
lifecycle: candidate
```

Section coordinates MUST be ordered or explicitly indexed by the coordinate type. Repeated coordinates require distinct section roles or branch identifiers. A channel MAY contain gaps, disconnected regions, multiple centers, and alternative section representations. It MUST declare which coordinates are supported and whether inter-section evaluation is available.

Membership at all sampled sections does not establish continuous containment between them. Swept-region or segment qualification requires an additional method. A channel with no qualified sections may be stored as a candidate but MUST NOT be represented as a validated corridor.

Multi-perspective channels SHOULD use a parent object linking perspective-specific channel revisions and an explicit fusion policy. Multi-granularity channels SHOULD retain refinement relationships and native evidence lineage rather than replacing fine-grained data with summaries.

## 13. Index as a derived artifact

A Variable-size Block Index is an acceleration artifact derived from a specific section or channel revision. It is not the authoritative evidence or geometry.

```yaml
object_id: index:demo:050
revision: '1'
type_id: tci:SectionIndex
schema_version: '0.1.0'
section_ref: {object_id: 'section:demo:050', revision: '1'}
index_kind: variable_size_block
build_method_ref: {object_id: 'method:block-index', revision: '1'}
certification_states: [interior, exterior, unresolved]
```

A block MUST be certified against the referenced geometry before it can return an authoritative geometric Yes or No. An unresolved block requires exact local evaluation, further refinement, or an unresolved result. A missing hash entry is not automatically exterior. Index invalidation MUST follow geometry, metric, frame, or tolerance changes. See [SPEC-004](SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md).

## 14. Evidence and qualification

Evidence records SHOULD identify source, acquisition method, observation time where known, integrity information, access constraints, and uncertainty. Qualification records MUST identify the evaluated object revision, criterion, scope, evaluator method revision, evidence, and result.

```yaml
object_id: qualification:demo:001
revision: '1'
type_id: tci:Qualification
schema_version: '0.1.0'
target_ref: {object_id: 'section:demo:050', revision: '1'}
criterion_id: geometric-model-check
scope: {perspective_id: 'perspective:xy', u: 0.5}
result: unresolved
evidence_refs: []
reason: independent_validation_pending
```

Recommended result vocabulary: `pass`, `fail`, `unresolved`, `not_evaluated`. Lifecycle states such as `candidate`, `active`, `superseded`, and `retired` describe publication or use, not truth. An active record can still be invalid for a particular task. Confidence MAY be included only with a defined interpretation and calibration method; it is not interchangeable with distance or Boolean truth.

## 15. Evaluation and residual records

The minimum geometric plugin result is Yes or No for a supported, well-defined query. The system-level contract additionally permits unresolved and unsupported queries. These MUST NOT be coerced into No.

```yaml
query_id: q001
section_ref: {object_id: 'section:demo:050', revision: '1'}
position: [0.5, 1.3]
perspective_ref: {object_id: 'perspective:xy', revision: '1'}
geometric_membership: 'yes'
domain_qualification: not_evaluated
residual:
  kind: ball_union_margin
  value: 0.0
  unit: m
  sign_convention: nonpositive_inside
  numerical_tolerance: 1.0e-9
execution_authorization: not_evaluated
```

The displayed margin is the ideal mathematical value for the closed-ball example. Floating-point evaluation requires the declared tolerance policy. Residuals MUST identify their definition, units, reference revision, and sign convention. The ball-union margin is not necessarily the exact signed distance to the union boundary. Residuals from different methods MUST NOT be compared without a justified common interpretation.

Geometric membership does not establish safety, causal validity, profitability, legal validity, or execution permission. See [SPEC-005](SPEC-005-Qualification-Residual-and-Evidence-Contract.md).

## 16. Graph and method integration

A channel graph contains channel revision references and typed edges. Similarity, overlap, correspondence, refinement, lineage, dependency, and transition relations have different semantics. Only a transition with satisfied guards, relevant evidence, and an applicable method can support a candidate executable process step. Authorization remains separate.

Method records SHOULD identify input/output types, capability boundaries, required resources, constraints, implementation revision, and qualification evidence. Method trajectories can be organized into method channels using the same core envelope, but their outcome and validity criteria remain task-specific.

See [SPEC-006](SPEC-006-Channel-Graph-and-Switching-Interface.md) and [SPEC-008](SPEC-008-Method-Selection-and-Learning-Interface.md).

## 17. Evolution, dependency and rollback

Published objects MUST be treated as immutable revisions. A candidate delta references a base revision, affected objects, proposed changes, evidence, and qualification requirements. Publication SHOULD atomically update a consistent snapshot of the channel and its dependent artifacts. Stale candidates MUST be rejected or rebased and requalified.

A dependency change invalidates affected derived artifacts unless compatibility is explicitly demonstrated. For example, a new perspective revision may invalidate alignment, passages, sections, indexes, and graph transitions. A local section change need not invalidate unrelated sections if dependency tracking establishes independence.

Rollback restores a previously available consistent structural snapshot; it does not undo external actions or erase historical observations. See [SPEC-007](SPEC-007-Incremental-Channel-Evolution-and-Rollback.md).

## 18. Storage and serialization

The YAML fragments are illustrative logical records, not a complete machine-readable schema or a self-contained dataset. Referenced demo objects not shown would need to be supplied before referential validation. JSON, relational SQL, columnar arrays, object storage, and graph databases MAY implement the same contract.

A relational implementation may separate object revisions, CCC references, samples, positions, evidence, bundles, alignments, passages, sections, channels, graph edges, qualification records, and dependency links. Composite keys should preserve revision identity. Spatial indexes and vector indexes are derived acceleration structures. Large numerical payloads may be externalized with integrity references.

Serialization MUST preserve ordering, units, origin, qualification, and reference identity. Unknown extension fields SHOULD be preserved or explicitly rejected rather than silently changing semantics. Non-finite numbers MUST be rejected for Euclidean coordinates. Boolean-like enum strings SHOULD be quoted in YAML to avoid parser-dependent coercion. Schema migration MUST preserve or explicitly document changes in semantics.

## 19. Minimum conformance checks

| ID | Check | Expected result |
|---|---|---|
| DM-01 | Resolve a pinned reference | Exact revision or explicit missing-reference error |
| DM-02 | Duplicate sample identifier | Reject trajectory revision |
| DM-03 | Unequal sample intervals | Preserve order; require alignment before shared section construction |
| DM-04 | Wrong coordinate dimension or non-finite value | Reject incompatible position |
| DM-05 | Missing coordinate | Preserve missing status; no fabricated zero |
| DM-06 | Incompatible frame or metric | Reject comparison or require qualified transform |
| DM-07 | Generated passage without observed origin | Preserve generated provenance even after qualification |
| DM-08 | Ambiguous multiple crossing | Retain alternatives or apply documented policy |
| DM-09 | Query outside supported channel coordinate | Unsupported or unresolved, not geometric No |
| DM-10 | Stale index revision | Reject index result or use compatible exact evaluation |
| DM-11 | Geometric Yes without domain evidence | Domain qualification remains not evaluated |
| DM-12 | Channel revision changes | Track affected dependencies and requalification |
| DM-13 | Restore prior snapshot | Resolve consistent historical dependencies |
| DM-14 | Round-trip serialization | Preserve identity, ordering, provenance and units |
| DM-15 | Similarity edge used as transition | Reject absent transition qualification |

These are proposed acceptance tests, not executed test results.

## 20. MVP implementation boundary

The first implementation SHOULD support two-dimensional Euclidean position views, ordered trajectories, explicit bundles, one alignment coordinate, observed and interpolated passages, three section construction plugins, discrete section coverage, version-pinned references, and simple evidence and qualification records. A local file or SQL implementation is sufficient.

Variable-size indexing, multi-perspective fusion, graph switching, method learning, and autonomous evolution can be introduced incrementally. No LLM, distributed registry, graph database, or autonomous code generation is required to establish the initial data contract.

Open engineering questions include compact storage of large trajectory bundles, uncertain coordinates, metric transformations, cross-domain UTN mapping, lineage compression, privacy-preserving evidence access, and schema evolution. These should be investigated through independently reproducible examples rather than prematurely fixed in the common model.

## 21. Research navigation

- [TCI-002 — CCC-Based Trajectory and Channel Representation](../papers/TCI-002-CCC-Based-Trajectory-and-Channel-Representation.md)
- [TCI-003 — Trajectory Alignment and Cross-section Extraction](../papers/TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md)
- [TCI-006 — Multi-Granularity and Multi-Perspective Channels](../papers/TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md)
- [TCI-008 — Residual-Driven Channel Evolution](../papers/TCI-008-Residual-Driven-Channel-Evolution.md)
- [TCI-009 — Trajectory Channel Graph Intelligence](../papers/TCI-009-Trajectory-Channel-Graph-Intelligence.md)
- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 22. Conclusion

The TCI data model separates native structural experience from its computational perspectives, channel constructions, acceleration artifacts, and qualification decisions. It provides a common basis for discrete and continuous computation, explicit method orchestration, and residual-driven growth without requiring every domain to adopt the same algorithms or semantics.

The proposed contracts remain subject to implementation, schema validation, cross-plugin interoperability tests, and cross-domain engineering qualification. Their purpose is to enable an open engineering relay, not to declare a completed universal data standard.
