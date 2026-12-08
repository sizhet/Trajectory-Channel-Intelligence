# TCI-002 — CCC-Based Trajectory and Channel Representation

## Trajectory Channel Intelligence (TCI)

*From Cross-section Computation to Growing Method Intelligence and AI-Native Process Decision Systems*

**Version:** v0.1.0  
**Status:** Specification-first research proposal; implementation and empirical validation pending  
**Series:** Trajectory Channel Intelligence — Core Paper 002

## Abstract

This paper establishes the structural representation foundation of Trajectory Channel Intelligence (TCI). A trajectory is represented as an ordered sequence of CCC-based structural objects, each carrying a position under a declared perspective together with additional structural information. A trajectory bundle preserves multiple process experiences, whereas a trajectory channel organizes those experiences into a family of computable cross-sections, contextual constraints, and evidence relationships. The representation separates native evidence from derived geometry, observed passages from generated candidates, and geometric membership from domain qualification. It supports discrete and continuous perspectives, unequal sampling, multi-granularity organization, versioned evolution, and recursive construction of channel graphs. The proposed architecture treats channels as addressable intelligence objects whose construction and use may themselves become objects of method learning. Its cross-domain applicability and learning advantages remain hypotheses requiring independent validation.

**Keywords:** CCC, trajectory, trajectory bundle, trajectory channel, cross-section, structural intelligence, perspective, evidence, method learning, hybrid computation

## 1. Motivation and scope

A realized process contains more information than its initial and final states. Its intermediate states, transitions, constraints, and outcomes can provide reusable experience for subsequent decisions. Multiple realized processes may reveal shared structure, permissible variation, alternative routes, and conditions under which an apparently successful method fails.

TCI investigates how these experiences can be organized without reducing them either to isolated records or to an undifferentiated numerical distribution. Its foundational computing primitive, Trajectory Channel Cross-section Computation (TCC), constructs a local region from aligned passage points and evaluates a candidate position against that region. However, the meaning of the resulting judgment depends on the structural representation surrounding the geometry.

This paper defines that representation. It is complementary to [TCI-001](TCI-001-Overview-and-Research-Framework.md), which establishes the overall research program, and provides the conceptual basis for [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md). The field names and schemas below are proposed TCI-level contracts, not a redefinition of the inherited CCC ontology.

## 2. CCC as a shared structural carrier

CCC is inherited from Structural Intelligence (SI) as a general structural-object abstraction. For TCI, a CCC node is viewed through a projection

$$c_{k,j}=(p_{k,j},a_{k,j}),$$

where $p_{k,j}$ denotes its position under a declared perspective and $a_{k,j}$ denotes its remaining structural information. The latter may include identity, subject, event, state, constraints, provenance, and references to other CCC objects. The pair is an analytical projection, not an exhaustive CCC definition.

A position is not necessarily a physical location. It may be a vector of process measurements, an encoded semantic state, or another domain-specific coordinate. The representation must declare the meaning of its coordinates, units, metric, normalization, and applicable domain. An arbitrary embedding does not automatically preserve logical equivalence or physical distance.

A native CCC can exist before a usable Euclidean projection has been established. In that case the trajectory remains representable, but Euclidean TCC plugins are not applicable until a qualified projection is available.

| Component | Representation responsibility |
|---|---|
| Identity | Stable reference to the native object |
| Position | Perspective-dependent coordinate, when available |
| State and context | Domain meaning of the observation |
| Subject and event references | Participants and relevant process occurrences |
| Constraints | Conditions governing admissibility and interpretation |
| Evidence | Source records, observation quality, and derivation history |
| Relations | References to other CCC objects and transitions |

Two CCC nodes with equal positions need not be identical. Conversely, two nodes with different coordinates may be equivalent for a particular task. Neither coordinate equality nor metric proximity alone establishes structural equivalence.

## 3. Recursive organization of process experience

![CCC trajectory and channel representation](../figures/Fig-002-CCC-Trajectory-and-Channel-Representation.png)

*Figure 2. Proposed recursive organization from CCC nodes and ordered trajectories to bundles, constructed channels, and channel graphs. Derived geometry retains references to native evidence. The diagram is conceptual, not an empirical result.*

| Level | Object | Primary responsibility |
|---|---|---|
| L0 | CCC node | Local state and evidence |
| L1 | Trajectory | Ordered process experience |
| L2 | Trajectory bundle | Collection of candidate experiences |
| L3 | Trajectory channel | Computable organization of local variation |
| L4 | Channel graph | Candidate transitions among channels |
| L5 | Method object | Procedures for constructing, selecting, and evolving the preceding objects |

These levels describe compositional roles, not a mandatory global hierarchy. A channel can be referenced by a higher-level CCC; a sequence of channel traversals can form a new trajectory. Recursion must retain the identity, perspective, and provenance of its constituent objects rather than flattening them into anonymous vectors.

## 4. Trajectory representation

Define a trajectory as an ordered sequence

$$T_k=(c_{k,1},c_{k,2},\ldots,c_{k,n_k}).$$

The ordering may represent time, event precedence, execution order, or a declared logical progression. A trajectory need not have uniform sampling or a fixed number of nodes. A repeated position may represent a distinct occurrence. A loop is not an identity collision.

A trajectory also carries transition references

$$E_k=(e_{k,1},\ldots,e_{k,n_k-1}),$$

where each transition connects adjacent occurrences and may record an action, elapsed time, dependency, or transition evidence. Mere adjacency does not establish causality. A causal interpretation requires independent domain evidence.

A partial trajectory is valid as an observation object if its missing endpoints and coverage are explicitly recorded. A candidate future trajectory must remain distinct from a realized historical trajectory. Alternative histories and counterfactual trajectories may be represented using the same structural contract, but not the same evidence status.

### 4.1 Native and projected trajectories

For perspective $\pi$, let $f_\pi$ map supported native nodes into a declared coordinate space $X_\pi$:

$$p_{k,j}^{(\pi)}=f_\pi(c_{k,j}).$$

The projected trajectory is the ordered sequence of these positions with references to their source nodes. Projection may be partial, non-injective, uncertain, or lossy. A projection record must identify its method and version; a new embedding version must not silently reinterpret an existing channel.

### 4.2 Order and alignment are different

The native sequence index $j$ is an occurrence address. It is not necessarily a shared channel coordinate. Two trajectories with the same number of nodes can still be misaligned, and two with different lengths can represent comparable stages. Alignment is an independent computation described in [TCI-003](TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md).

## 5. Trajectory bundles

A bundle is a collection of trajectory references:

$$B=\{T_k:k\in K\}.$$

The collection is not necessarily homogeneous. It may contain different subjects, outcomes, operating conditions, and methods. Inclusion in a bundle indicates candidacy for joint analysis, not equivalence, success, or qualification.

Bundle metadata should declare its selection criteria, source population, observation window, known exclusions, and outcome labels where available. Duplicate or correlated observations should not automatically be treated as independent support. Failed trajectories may be retained as negative evidence rather than discarded or silently incorporated into a successful channel.

A bundle may support multiple channels. A trajectory may contribute to multiple channels under different perspectives or local intervals. This many-to-many relationship allows alternative hypotheses to coexist without copying native evidence.

## 6. Alignment and passage objects

Let $U$ denote a declared channel-coordinate domain. It may be a finite ordered set of event stages, a continuous interval of normalized progress, physical arc length, or another qualified alignment convention.

An alignment and extraction method $A$ produces passage records at coordinate $u$:

$$P_A(B,u)=\{q_{k,r}(u)\}.$$

Here $r$ distinguishes multiple passages from one trajectory at the same coordinate. Each passage record includes a position, source trajectory and occurrence or segment references, extraction method, and uncertainty or missingness information.

For a smooth reference curve with nonzero tangent, a physical section can be defined by a transverse hyperplane. For event-aligned or logical trajectories, a section may instead be a stage-conditioned collection of comparable states. The latter need not be a geometric hyperplane.

An interpolated intersection with an observed segment is a derived estimate supported by that segment, not an independently observed point. A missing passage must not be encoded as a zero vector. Ambiguous multiple crossings must be resolved by a declared policy or retained as alternatives.

### 6.1 Evidence semantics

| Passage category | Meaning |
|---|---|
| Observed | Directly recorded passage or state |
| Derived | Estimated from observed evidence using a declared transformation |
| Generated | Proposed by interpolation, simulation, or a generative method beyond direct observation |
| Qualified | Has passed a stated validation policy for a stated purpose |

Qualification is a separate status dimension: observed, derived, and generated passages may each be qualified or unqualified. A generated point does not become historical evidence after qualification. A directly observed point does not automatically become admissible for every task.

## 7. Cross-section representation

At coordinate $u$, a construction plugin $M$ maps an eligible passage set and configuration $\theta$ into a local region:

$$S_u=M(P_A(B,u),\theta).$$

For Euclidean plugins, $S_u\subseteq X_\pi$ or lies in a declared local section coordinate space. Local coordinates must include their transformation to the parent perspective. A section object contains more than its geometric region:

- Section identity, channel coordinate, and coordinate frame.
- Construction plugin, version, configuration, and source passage references.
- Region representation and optional spatial index.
- Applicable constraints, evidence status, uncertainty, and validity conditions.
- Version, derivation record, and optional links to neighboring sections.

A centroid-radius section, a union of local passage regions, and a convex section may all share this contract while retaining different geometric representations. Their construction assumptions must remain visible. An empty passage set is insufficient evidence for the three initial construction methods; it is not automatically a proven empty admissible region.

The geometry plugins are developed in [TCI-004](TCI-004-Open-Cross-section-Computation-Algorithms.md), and spatial indexing in [TCI-005](TCI-005-Variable-size-Block-Index-and-Hybrid-Qualification.md).

## 8. Trajectory channel as an intelligence object

A proposed channel representation is

$$\mathcal C=(id,B,\pi,U,A,\{S_u\},M,K,Q,V),$$

where $id$ is a stable channel identity, $B$ is its source bundle, $\pi$ is its perspective, $U$ is its coordinate domain, $A$ is its alignment method, $\{S_u\}$ is its family of sections, $M$ identifies construction methods, $K$ denotes contextual constraints, $Q$ denotes qualification policies and evidence, and $V$ denotes version and lineage information.

This tuple is a conceptual contract rather than a required storage layout. Sections may be materialized, lazily constructed, or generated by a validated function. Different sections may use different plugins, provided their semantics and configuration are explicit.

A channel is not simply a bundle, a mean trajectory, a probability distribution, or a convex envelope. Each of those may be a useful component or alternative representation. A channel becomes an intelligence object by retaining the relationships between local variation, evidence, constraints, methods, and its intended use.

### 8.1 Local membership and global trajectory qualification

For a query position $x$ at coordinate $u$, geometric membership is

$$g(x,u)=\mathbf 1[x\in S_u].$$

For valid inputs and a defined region this is a Boolean result. Missing sections, incompatible coordinate frames, or unresolved alignment should produce an explicit unavailable or indeterminate status outside that Boolean result.

Domain qualification additionally evaluates contextual constraints and evidence. Geometric inclusion is neither proof of safety nor proof of correctness. Geometric exclusion may indicate novelty, noise, a misaligned query, an inappropriate perspective, or a genuinely invalid state.

Even if every sampled point belongs to its corresponding section, continuous containment between samples is not established. A separate segment-level or swept-region check is needed when the application requires it. Likewise, pointwise membership cannot establish valid transition order, reachability, or causal feasibility.

### 8.2 Residual as a structural signal

For a centroid-radius section with center $C$ and radius $R$, one possible membership residual is

$$\Delta(x)=\|x-C\|-R.$$

Positive values indicate geometric exclusion under this convention. Other plugins may use different residual definitions. A residual is not automatically a probability, confidence score, or comparable distance across perspectives. Its interpretation and units must travel with the result.

Residuals can motivate investigation, local refinement, alternative perspectives, or candidate structural changes. They do not authorize unconditional channel expansion.

## 9. Discrete and continuous perspectives

The same source experience can support multiple complementary representations:

| Perspective | Typical representation | Purpose |
|---|---|---|
| Native discrete | CCC nodes and transition links | Evidence, identity, ordering |
| Continuous geometric | Interpolated paths and local regions | Distance, interpolation, qualification |
| Indexed discrete | Blocks and hierarchical addresses | Efficient localization |
| Logical | State predicates and transition rules | Domain validity |
| Hybrid | Linked geometric and logical objects | Joint evaluation |

A continuous channel region can be constructed from discrete passages and subsequently indexed using discrete blocks. Boundary blocks may require local continuous evaluation. The resulting evidence and residuals return to the structural representation.

This discrete–continuous cycle is a practical example of perspective transformation, not a proof that arbitrary discrete and continuous mathematical objects are equivalent. Transformation may lose information, introduce approximation error, or create unsupported generalization. The system should retain native evidence and record transformation residuals.

See [TCI-011](TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md) and [EXT-007](../extensions/EXT-007-Discrete-Continuous-Perspective-Unification.md).

## 10. Multi-perspective and multi-granularity organization

One bundle may yield channels under different coordinate systems, metrics, alignment conventions, or construction methods. A perspective identifies the interpretation under which a channel is meaningful; granularity identifies the resolution at which it is represented or evaluated.

A coarse channel may provide candidate localization, while a finer section or native CCC constraint provides qualification. A coarse acceptance must not override a finer rejection when the latter is required by the decision policy. Coarse-to-fine containment is not guaranteed unless the construction method explicitly establishes it.

Differential trees may organize local distinctions, variable-size blocks, or alternative structural interpretations. Geometric subdivision and semantic branching are distinct operations: a spatial cell split need not imply a new method, and a method split need not correspond to a spatial partition.

Perspective selection should be recorded as a method decision. Disagreement between perspectives is a residual to investigate rather than a reason to silently average incompatible judgments. See [TCI-006](TCI-006-Multi-Granularity-and-Multi-Perspective-Channels.md).

## 11. Channel graphs and recursive trajectories

A channel graph is a directed structural graph

$$G=(\mathcal V,\mathcal E),$$

where vertices reference channel versions and edges represent candidate or qualified transitions. A transition edge should record source and target conditions, applicable coordinate ranges, required actions or methods, constraints, evidence, and cost where meaningful.

Geometric overlap may help identify candidate transitions, but does not establish actual switchability. A transition requires a domain-specific feasibility check. Candidate, qualified, rejected, and superseded transitions should remain distinguishable.

A traversal of a channel graph can itself be represented as a higher-level trajectory of channel occurrences. This provides a recursive organization mechanism for process decision experience. The same graph may support forward exploration of feasible outcomes and reverse localization of candidate methods or preconditions, consistent with the Two-Ways CCC research direction. Reverse localization is not assumed to be a unique inverse or proof of causality.

See [TCI-009](TCI-009-Trajectory-Channel-Graph-Intelligence.md).

## 12. Proposed representation records

The following illustrative YAML is a conceptual example, not an implemented schema or a validated dataset. Identifiers are synthetic. The formal field types and validation rules are delegated to SPEC-001.

```yaml
perspective:
  id: pi-xy-v1
  coordinate_space: R2
  units: [m, m]
  metric: euclidean
  projection_version: native-xy-v1
trajectory:
  id: t-001
  version: 1
  kind: observed
  ordering: event_sequence
  nodes:
    - occurrence_id: occ-01
      ccc_ref: ccc-101
      position: [0.0, 0.1]
      evidence_ref: obs-101
    - occurrence_id: occ-02
      ccc_ref: ccc-102
      position: [1.0, 0.2]
      evidence_ref: obs-102
  transitions:
    - from: occ-01
      to: occ-02
      evidence_ref: transition-101
bundle:
  id: b-001
  trajectory_refs: [t-001@1, t-002@1]
  selection_policy: comparable-demo-process-v1
channel:
  id: ch-001
  version: 1
  bundle_ref: b-001
  perspective_ref: pi-xy-v1
  alignment_method: event-stage-v1
  coordinate_domain: [start, finish]
  sections:
    - id: sec-001
      coordinate: start
      passage_refs: [pass-001, pass-002]
      construction_plugin: centroid-radius-v1
      configuration:
        extension_margin_m: 0.1
      qualification_status: pending
  lineage:
    parent_version: null
  status: candidate
```

The example deliberately references external records rather than pretending that all source evidence is embedded. A complete instance must resolve those references and validate coordinate compatibility before construction or evaluation.

### 12.1 Representation invariants

| Invariant | Required behavior |
|---|---|
| Identity preservation | Derived objects retain source references |
| Occurrence order | Repeated nodes do not erase distinct occurrences |
| Perspective compatibility | Incompatible coordinates are not compared silently |
| Evidence separation | Generated evidence is not relabeled as observation |
| Explicit missingness | Missing or ambiguous data is not fabricated |
| Version consistency | Derived sections identify their source and plugin versions |
| Qualification scope | Membership is not conflated with domain validity |
| Reproducibility | Construction parameters and relevant transformations are retained |

## 13. Worked synthetic example

Consider three trajectories sampled at comparable event stages, with two-dimensional positions in meters:

| Trajectory | Start | Middle | Finish |
|---|---|---|---|
| T1 | (0, 0) | (1, 0.1) | (2, 0) |
| T2 | (0, 0.2) | (1, 0.3) | (2, 0.2) |
| T3 | (0, -0.2) | (1, -0.1) | (2, -0.2) |

At the middle stage the centroid is $(1,0.1)$ and the maximum distance is $0.2$ m. With extension margin $0.05$ m, the centroid-radius region in the ambient two-dimensional stage-conditioned space has radius $0.25$ m.

A query $(1,0.25)$ has distance $0.15$ m and is geometrically inside. A query $(1,0.5)$ has distance $0.4$ m and is outside, with residual $0.15$ m. If the intended section is the physical transverse line $x=1$, the corresponding intrinsic section is an interval on that line, not a two-dimensional disk; this distinction belongs in the section frame.

Suppose the first query violates a domain constraint carried by its CCC, such as an incompatible operating state. Its geometric result remains Yes, but domain qualification can be No. Suppose the second query is a newly observed successful state. It becomes evidence for investigating a candidate channel update, not automatic permission to expand the region.

The example demonstrates representation semantics only. It does not measure performance or establish generalization.

## 14. Incremental evolution and lineage

Native observations should remain distinguishable from corrected, derived, and superseded records. A channel update can be represented as a candidate delta referencing its base version and supporting evidence. The candidate may change local passages, section parameters, alignment, constraints, or perspective.

A qualified update creates a new version. Branches preserve alternative interpretations; merges require compatibility and evidence checks. Rollback restores a prior qualified representation without erasing the audit history. This is consistent with the CDE research direction and is elaborated in [TCI-008](TCI-008-Residual-Driven-Channel-Evolution.md).

Changes in source evidence and changes in construction method must be separately identifiable. Otherwise the system cannot determine whether a changed judgment results from new experience, a different perspective, or a different algorithm.

## 15. Cross-domain interpretation

| Domain | Native trajectory | Possible channel perspective | Qualification boundary |
|---|---|---|---|
| Industrial process | Sensor and control events | Process-state region | Equipment and operating constraints |
| MI-SESI | Market event sequence | Normalized feature trajectory | Temporal leakage, regime and execution constraints |
| AI Geometrics | Historical observation and discovery sequence | Spatial or evidence-state region | Geological evidence and sampling uncertainty |
| Engineering workflow | Design and verification steps | Method-stage space | Dependencies and verification rules |
| Logical reasoning | Explicit problem-solving steps | Aligned logical states or encoded features | Independent logical verification |

The shared representation is not intended to replace professional domain algorithms. Each domain must define its own admissible states, coordinate meaning, alignment, evidence standards, and qualification methods. Market proximity does not establish profitability; geological proximity does not establish discovery; semantic similarity does not establish logical correctness.

For LLM research, explicit CoT records may be organized as candidate logical trajectories. Hidden-state trajectories require separate layer, token, and alignment conventions. Neither representation establishes that a model internally implements TCI. See [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) and [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

## 16. Representation as a method-learning substrate

Once trajectories, channels, perspectives, and construction methods have stable references, the system can record which methods were used, under what conditions, and with what outcomes. A method candidate can then be compared against alternatives using independent qualification and residual evidence.

This creates two distinct learning targets:

1. Experience learning: improving the represented channel as qualified observations accumulate.
2. Method learning: improving how channels are constructed, selected, transformed, and used.

The first does not imply the second. A system that merely increases a radius has not necessarily learned when that algorithm is appropriate. The proposed representation makes method choices inspectable, but learning mechanisms and their benefits require further work. See [TCI-010](TCI-010-Channel-Based-Growing-Method-Intelligence.md).

## 17. MVP and validation boundaries

The initial representation MVP should support stable CCC references, ordered occurrences, explicit perspectives, bundle membership, aligned passage records, section objects, and evidence-aware evaluation. Manual selection of a fixed construction plugin is sufficient for this stage. Automated perspective learning, graph switching, and channel evolution are later capabilities.

| Test | Expected property |
|---|---|
| Round-trip serialization | Identity, order, and references are preserved |
| Unequal sampling | Native indices are not silently used as shared coordinates |
| Repeated position | Distinct occurrences remain distinguishable |
| Missing passage | Missingness remains explicit |
| Incompatible projection | Evaluation is rejected or marked unavailable |
| Generated passage | Provenance survives construction and qualification |
| Geometry versus constraints | Separate results remain visible |
| Version change | Old judgments can be traced to their original configuration |

These are proposed acceptance tests, not executed results. A cross-domain validation should compare the shared representation against domain-specific baselines using integration effort, information preservation, qualification correctness, and maintenance cost. The hypothesis that the common contract reduces engineering effort may fail when domain-specific semantics dominate.

## 18. Related foundations and open questions

Ordered sequences, graphs, sampled trajectories, geometric regions, spatial indexes, provenance records, and hybrid discrete–continuous models are established ideas. TCI does not claim novelty for these primitives. Its proposed contribution is their evidence-aware organization around reusable CCC-based channel objects and the explicit treatment of representation and construction choices as potential method-learning targets.

A systematic comparison with trajectory databases, hybrid automata, process mining, motion planning, and knowledge representation is deferred to [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md). No comprehensive literature search or novelty verification has been completed for this paper.

Open research questions include how to establish valid metrics for logical trajectories, how to preserve transition semantics under projection, how to quantify information loss between perspectives, and how to distinguish genuine channel structure from sampling artifacts. These questions should be addressed through controlled experiments rather than assumed away by a common data model.

## 19. Conclusion

TCI begins with discrete CCC-based process experiences and organizes them into computable channels while preserving the evidence, context, and methods that determine their meaning. The channel is a derived, versioned structural object rather than an unqualified geometric envelope. Its local cross-sections support lightweight membership computation; its constraints, transitions, and provenance support broader qualification and decision intelligence.

The representation provides a common substrate for discrete–continuous hybrid computation, multi-perspective localization, residual-driven evolution, and growing method intelligence. Its value depends on whether these interfaces preserve domain meaning and support measurable engineering or learning benefits. The next step is to define alignment and cross-section extraction independently of the construction algorithms.

## Research navigation

- Previous: [TCI-001 — Overview and Research Framework](TCI-001-Overview-and-Research-Framework.md)
- Next: [TCI-003 — Trajectory Alignment and Cross-section Extraction](TCI-003-Trajectory-Alignment-and-Cross-section-Extraction.md)
- Data contract: [SPEC-001](../specs/SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md)
- Evidence contract: [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- Research status: [CLAIMS-AND-EVIDENCE](../research/CLAIMS-AND-EVIDENCE.md)
- Repository entry: [README](../README.md)

*End of TCI-002 — v0.1.0*
