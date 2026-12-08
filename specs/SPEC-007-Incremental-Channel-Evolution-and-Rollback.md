# SPEC-007 — Incremental Channel Evolution and Rollback

**Trajectory Channel Intelligence (TCI)**  
Version: 0.1.0 | Status: Proposed engineering specification  
Companion: [TCI-008](../papers/TCI-008-Residual-Driven-Channel-Evolution.md)

## 1. Purpose and normative scope

This specification defines a candidate contract for incremental, evidence-preserving evolution of trajectory channels and their dependent artifacts. It applies Constrained Delta Evolution (CDE) to the TCI object hierarchy without requiring a particular database, programming language, or distributed transaction framework.

MUST denotes a required conformance property; SHOULD denotes a recommended property; MAY denotes an optional capability. These requirements describe proposed behavior, not an implemented or validated system.

![Residual-driven channel evolution](../figures/Fig-008-Residual-Driven-Channel-Evolution.png)

## 2. Architectural principles

1. Native evidence MUST remain distinguishable from derived and generated artifacts.
2. A residual MUST NOT by itself authorize a structural change.
3. Candidate changes MUST be isolated from the published state until qualification and publication succeed.
4. Local computation SHOULD be reused when its dependency and correctness conditions are established.
5. Structural rollback MUST NOT be represented as reversal of external physical or economic actions.
6. A valid no-change or defer decision MUST be supported.

The initial implementation may use immutable files and a transactional manifest. Autonomous method generation is not required.

## 3. Versioned state model

Let a published snapshot be

$$S_v=(E_v,A_v,P_v,C_v,I_v,G_v,M_v,Q_v,L_v).$$

Here E is evidence references, A alignment artifacts, P passages, C channels and sections, I indexes, G graph objects, M method references, Q qualification records, and L lineage. Each reference identifies an immutable revision or content digest. A snapshot is a coherent manifest, not necessarily a full copy of every artifact.

The active pointer identifies one published snapshot. Readers MUST pin that snapshot for a complete evaluation. An object identifier alone is insufficient to establish revision identity.

Evidence may be appended independently to an observation ledger; admission into a published channel is a separate operation. Revocation or correction of evidence MUST be recorded without silently rewriting historical provenance. Retention and lawful deletion policies remain external requirements; a tombstone may replace a reference when retention is prohibited.

## 4. Evolution lifecycle

```mermaid
flowchart TD
 A[Observe and register residual] --> B[Localize affected objects]
 B --> C[Propose candidate delta]
 C --> D[Apply in isolated workspace]
 D --> E[Recompute affected dependencies]
 E --> F{Independent qualification}
 F -->|Pass| G[Atomic publication]
 F -->|Fail| H[Reject and retain audit record]
 F -->|Unknown| I[Defer or acquire evidence]
 G --> J[Observe outcomes]
 J --> A
 G --> K[Qualified rollback if required]
```

Lifecycle states: proposed, staged, qualifying, qualified, rejected, deferred, published, superseded, aborted. A qualification is bound to the candidate digest, base snapshot, evidence set, method versions and policy version. Any change to these bindings invalidates that qualification unless an explicit reuse rule is established.

## 5. Residual intake and localization

Use the evidence and residual semantics of [SPEC-005](SPEC-005-Qualification-Residual-and-Evidence-Contract.md). A residual record MUST identify its target revision, observation context, expected and actual result, residual kind, units where applicable, provenance and uncertainty.

Localization returns candidate affected objects and competing diagnoses, not a guaranteed cause. A geometric false acceptance may arise from alignment, region construction, index corruption, perspective distortion, or a changed domain constraint. Repairing the wrong layer may conceal rather than resolve the problem.

The localization hierarchy is native CCC → sample → trajectory → passage → section → channel → graph → method. A differential tree MAY prioritize local investigation. Cross-perspective dependencies MUST also be considered.

## 6. Delta operation vocabulary

| Operation | Intended change | Principal obligation |
|---|---|---|
| add_evidence | Admit an evidence reference | Provenance and admission policy |
| retract_evidence | Remove active reliance on evidence | Preserve correction lineage |
| repair_alignment | Replace correspondence or extraction | Recompute affected passages |
| expand_region | Enlarge a region | Check false acceptance |
| contract_region | Reduce a region | Check false rejection |
| refine_block | Subdivide an index block | Preserve membership semantics |
| coarsen_block | Combine index blocks | Re-certify combined region |
| split_channel | Partition experience into channels | Coverage and routing qualification |
| fork_channel | Create alternative contextual model | Explicit applicability and ambiguity |
| merge_channels | Combine compatible channels | Preserve constraints and lineage |
| replace_perspective | Change computational expression | Requalify transformations |
| replace_method | Change plugin or parameters | Capability and regression checks |
| revise_edge | Change graph relation or transition | Requalify affected paths |
| retire_object | Remove from active selection | Dependency and reference checks |
| no_change | Retain published state | Record rationale |

Split denotes a proposed partition; fork denotes alternatives that may overlap. Neither operation guarantees that the resulting channels are valid or exhaustive. A merge MUST NOT infer executable transitions from geometric overlap.

## 7. Delta record

```yaml
schema_version: '0.1.0'
delta_id: delta-017
base_snapshot_ref: snapshot-004
status: proposed
trigger_residual_refs: [residual-031]
operations:
  - kind: expand_region
    target_ref: section-A@4
    parameters:
      add_passage_refs: [passage-103@1]
    preconditions:
      - expected_revision: 4
      - perspective_ref: metric-xy@1
read_set: [section-A@4, metric-xy@1, policy-admission@2]
write_intent: [section-A, index-A]
qualification_policy_ref: policy-evolution@1
proposer_ref: method-local-union-update@1
```

This is an illustrative logical record, not a finalized machine-readable schema. Operation parameters MUST be validated against their registered operation contracts. The write intent is a prediction; actual changed objects and dependencies MUST be recorded after staging. A candidate MUST NOT modify its base snapshot.

## 8. Dependency closure and invalidation

Maintain typed dependencies from evidence through alignment, passage extraction, construction, indexing, graph transition qualification and method qualification. A changed object invalidates every dependent claim whose assumptions are no longer established.

```text
stage(base, delta):
    require base.ref == delta.base_snapshot_ref
    check_preconditions(base, delta)
    candidate = isolated_overlay(base)
    changed = apply_operations(candidate, delta.operations)
    affected = dependency_closure(changed, base, candidate)
    for artifact in dependency_order(affected):
        if proven_reusable(artifact, candidate):
            record_reuse_certificate(artifact)
        else:
            recompute_or_mark_unavailable(artifact)
    verify_manifest(candidate)
    return immutable_candidate(candidate)
```

The closure MUST include dependencies introduced by the candidate as well as removed dependencies in the base. Cyclic derived dependencies require an explicitly bounded fixed-point method or rejection; ordinary MVP dependencies SHOULD form a DAG. Unavailable required artifacts prevent publication. Optional unavailable artifacts may be omitted only with explicit fallback semantics.

## 9. Incremental section computation

Follow [SPEC-003](SPEC-003-Cross-section-Computation-Plugin-Interface.md). Algorithm 11 may update a centroid using a count and sum, but the farthest-point radius generally needs reconsideration when the centroid moves. Retaining the old radius without a valid bound is prohibited.

Algorithm 12 can add a qualified ball locally to a union. Removal requires checking other supporting balls before changing membership. Duplicate geometric supports may have distinct evidence identities; deduplication MUST preserve provenance.

Algorithm 13 may use incremental convex hull algorithms, but deletions and changes to the hull can affect large regions. A generated interior passage MUST NOT become an observed passage by qualification alone. A full rebuild is a valid fallback whenever local equivalence cannot be established.

## 10. Incremental block index computation

Follow [SPEC-004](SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md). For a certified block B and regions S_old and S_new:

- If S_old is a subset of S_new, an old INSIDE certificate remains mathematically valid.
- If S_new is a subset of S_old, an old OUTSIDE certificate remains mathematically valid.
- Otherwise, neither certificate is generally reusable without further proof.

These rules require identical block geometry, coordinate semantics and boundary conventions. Certificates MUST be rebound to the new region revision with a recorded inclusion proof or conservative recomputation. A stale certificate MUST NOT be silently used.

For a union addition, blocks outside the new ball's conservative bounding box may retain their old membership classification if no other region change occurs. For removal, support counts or dependency lists can identify potentially affected blocks; a count of intersecting balls is not a proof of full coverage. Unresolved blocks use native evaluation or further subdivision. Missing index entries are not negative evidence.

## 11. Graph evolution and transition invalidation

Follow [SPEC-006](SPEC-006-Channel-Graph-and-Switching-Interface.md). Channel revisions can invalidate transition guards, target constraints, path costs, resource requirements and evidence. A graph snapshot MUST reference coherent channel revisions.

When a channel splits, incident edges are candidates for reassignment, not automatically inherited executable transitions. A fork MAY retain the original channel as a competing model. Merge and retirement MUST account for incoming and outgoing references. Historical graph paths remain interpretable against their original snapshots.

Geometric, correspondence and lineage edges may be recomputed separately from executable transitions. All affected transition claims MUST be requalified before they are used as qualified transitions.

## 12. Qualification policy

Qualification follows SPEC-005 and MUST distinguish geometric membership, evidence qualification, domain qualification and execution authorization. Evaluate hard constraints before soft objectives. Example objective vector:

$$J(S)=(FAR,FRR,L_{outcome},T_{query},T_{update},Memory,Complexity).$$

Metrics MUST identify dataset, denominator, units, policy and evaluation scope. FAR and FRR are undefined when their relevant denominator is zero; do not substitute zero. A candidate may trade objectives only under an explicit policy. Pareto dominance is one possible comparison, not a universal acceptance rule.

Qualification SHOULD include triggering cases, regression cases, independently held-out evidence, boundary fixtures, and index/native equivalence checks. Evidence used to construct a candidate is not independent validation. Split data by source trajectory or time where necessary to avoid leakage. A candidate that fixes the trigger but violates a hard constraint MUST be rejected. Insufficient evidence produces defer or indeterminate, not automatic approval.

## 13. Publication and concurrency

```text
publish(candidate, qualification, expected_active):
    require qualification.status == qualified
    require qualification.bindings_match(candidate)
    require candidate.base_ref == expected_active
    require all_required_artifacts_valid(candidate)
    persist_candidate_and_audit_record(candidate, qualification)
    atomic_compare_and_swap(active_pointer,
                            expected_active, candidate.ref)
```

The persistence and pointer protocol MUST ensure that a visible snapshot is complete and recoverable. Failed compare-and-swap returns a conflict, not success. A stale candidate may be rebased only after checking preconditions, rebuilding affected dependencies and requalifying. Disjoint write sets alone do not prove semantic independence.

Use idempotency keys for retried publication requests. Readers pinned to an earlier snapshot remain coherent. In the MVP, a single writer with transactional publication is sufficient; distributed consensus is out of scope.

## 14. Rollback and recovery

Rollback publishes a new manifest referencing a selected historical structural state. It does not erase the failed revision or reset the audit ledger. Record the source snapshot, restored artifact revisions, reason, policy, actor and qualification.

A historical state may no longer satisfy current constraints, evidence permissions or external context. Requalification MUST be performed before restoration is treated as operationally valid. Emergency suspension of a defective channel is distinct from restoring an older channel. If no historical state qualifies, suspend affected operations and defer.

```text
restore(active, historical, policy):
    candidate = new_manifest_from(historical)
    candidate.parent = active.ref
    candidate.restored_from = historical.ref
    check_current_constraints_and_evidence(candidate, policy)
    q = independently_qualify(candidate, policy)
    if q.status != qualified: return deferred_or_rejected(q)
    return publish(candidate, q, active.ref)
```

External execution effects are not undone by manifest rollback. Compensation, when possible, requires separate domain methods, authorization and outcome observation. Crash recovery MUST detect incomplete staging, preserve the last committed pointer, and reconcile audit records using the transaction protocol.

## 15. Deterministic worked fixture

Consider a two-dimensional section with observed centers (0,0) and (1,0), each with radius 0.6. A newly admitted observation is (3,0), also with radius 0.6. Assume independent domain labels identify (2,0) as invalid and the three observed centers as valid for this synthetic fixture.

| Query | Old union | Expanded local union | Global centroid envelope |
|---|---|---|---|
| (0,0) | Yes | Yes | Yes |
| (1,0) | Yes | Yes | Yes |
| (3,0) | No | Yes | Yes |
| (2,0) | No | No | Yes |

For the global envelope, the centroid is (4/3,0), maximum center distance is 5/3, and extension 0.6 gives radius 34/15. The invalid query lies 2/3 from the centroid and is accepted. For the expanded union its nearest center is distance 1, greater than 0.6, so it is rejected.

Candidate A adds a local ball; candidate B replaces the union with a global envelope; candidate C forks a new contextual channel. Under the fixture's hard constraint of rejecting (2,0), B fails. A passes the four listed cases but still requires independent qualification. C cannot be selected without evidence supporting a routing context. No-change is also a candidate if admission is uncertain.

An old OUTSIDE block near (3,0) must be reconsidered. Old INSIDE blocks can be retained under the proven pure expansion rule. Restoring the old union returns (3,0) to geometric No, but the new observation remains in the evidence ledger and the unresolved admission issue remains visible.

## 16. Proposed service interfaces

```text
observe(observation, snapshot_ref) -> EvidenceRef, ResidualRefs
localize(residual_refs, snapshot_ref, budget) -> LocalizationResult
propose(localization, method_ref, policy) -> DeltaCandidates
stage(delta, base_snapshot_ref) -> CandidateSnapshot
qualify(candidate_ref, policy_ref, evidence_refs) -> QualificationRecord
publish(candidate_ref, qualification_ref, expected_active) -> PublishResult
restore(historical_ref, expected_active, policy_ref) -> RestoreResult
```

All operations MUST return explicit status and diagnostics. Budget exhaustion is not proof that no solution exists. Propose and stage do not authorize publication. Qualification SHOULD be logically independent from proposal, with separate evidence and policy where appropriate. The caller MUST retain the distinction between proposed, qualified and published artifacts.

## 17. Two-Ways CCC and active observation

Forward CCC evaluates the possible consequences of a candidate delta: membership, dependencies, reachable channels, costs and constraints. Reverse CCC begins with a desired qualification and identifies candidate changes, missing prerequisites or discriminating evidence. Reverse computation is not assumed to be a mathematical inverse.

If expansion and branching explain the same observations, request evidence that distinguishes their applicability. Active observation proposals MUST identify expected information gain or a decision-relevant uncertainty, cost, permissions and stopping conditions. The MVP may use manual proposals and deterministic rules.

## 18. Growing method and granularity intelligence

Record evolution attempts as method trajectories: initial residual, localization, selected operator, parameters, evidence, qualification, cost and outcome. Successful and unsuccessful attempts can be organized into method channels. Learn candidate operator applicability, when full rebuild is cheaper, when to refine or coarsen, and when to defer.

Method learning MUST NOT bypass the same qualification and publication gates. Method revisions and domain revisions are distinct objects, with explicit dependency links. A method change may alter future proposals without retroactively changing historical decisions. See [SPEC-008](SPEC-008-Method-Selection-and-Learning-Interface.md).

## 19. Complexity and operational accounting

Let N be total artifacts, K the affected dependency closure, B affected index blocks and m the number of relevant passages. Local recomputation may reduce work from all N artifacts to K, but K can equal N. Dependency discovery, certificate checking, storage and qualification are part of the cost. Union evaluation without acceleration is O(md) for dimension d. Index update cost depends on address structure and support lookup; no universal constant-time update is claimed.

Benchmark full rebuild against incremental evolution using identical evidence, numerical conventions and qualification policies. Report update latency, query latency, peak memory, storage growth, certificate reuse rate, fallback rate, and correctness disagreement. Include worst-case global changes and sparse local changes. Compare results against an independent native evaluator, not only the previous index.

## 20. Minimum conformance fixtures

The following are proposed acceptance tests, not executed results.

| ID | Fixture | Required outcome |
|---|---|---|
| E01 | Residual without delta | Published state unchanged |
| E02 | Invalid target revision | Stage rejected |
| E03 | Candidate staging | Base immutable |
| E04 | Generated passage admitted | Origin preserved |
| E05 | Evidence retracted | Dependent claims invalidated |
| E06 | Local union addition | Native evaluation agrees with rebuild |
| E07 | Overlapping support removed | Remaining support retained |
| E08 | Centroid moves | Radius recomputed or bounded correctly |
| E09 | Hull changes globally | Full rebuild allowed |
| E10 | Proven pure expansion | Old inside certificates reusable |
| E11 | Proven pure contraction | Old outside certificates reusable |
| E12 | Changed metric | Old certificates not silently reused |
| E13 | Missing index entry | Native fallback or indeterminate |
| E14 | Boundary refinement | Membership unchanged |
| E15 | Channel split | Incident transitions requalified |
| E16 | Channel fork with ambiguity | Explicit routing uncertainty |
| E17 | Merge with incompatible guards | Reject or defer |
| E18 | Trigger fixed, regression fails | Candidate rejected |
| E19 | Missing independent evidence | Defer under required policy |
| E20 | Qualification digest mismatch | Publication rejected |
| E21 | Concurrent publication conflict | No lost update |
| E22 | Retried publication | Idempotent result |
| E23 | Reader pinned to old snapshot | Coherent historical evaluation |
| E24 | Crash before commit | Previous active snapshot recoverable |
| E25 | Historical state violates current policy | Restore not authorized |
| E26 | Qualified rollback | New manifest and preserved lineage |
| E27 | External action already performed | No claim of external reversal |
| E28 | Budget exhausted | Explicit incomplete result |
| E29 | No-change selected | Rationale retained |
| E30 | Method revision proposed | Independent method qualification required |

## 21. MVP implementation and research relays

Phase I: implement immutable manifests, manual delta proposals, Algorithm 12 local additions/removals, full rebuild oracle, block invalidation and single-writer publication. Execute E01–E14 and E18–E29 where applicable.

Phase II: add channel split/fork, graph dependency invalidation, contextual routing and restoration qualification. Execute graph fixtures and compare against static and unconditional expansion baselines.

Phase III: record method trajectories, learn operator selection, investigate active observation and granularity allocation. Compare learned selection against fixed policies on held-out cases. Test whether local updates reduce total cost without increasing qualification errors, whether branching preserves heterogeneous experience, and whether rollback reduces recovery time without weakening current constraints.

Open research issues include efficient inclusion proofs for complex regions, multi-perspective invalidation, evidence revocation, semantic concurrency, and the transfer of evolution methods between MI-SESI and AI Geometrics. These are research hypotheses, not demonstrated advantages.

## 22. Navigation and conclusion

- [SPEC-001 — Data model](SPEC-001-CCC-Trajectory-and-Channel-Data-Model.md)
- [SPEC-002 — Alignment and extraction](SPEC-002-Alignment-and-Cross-section-Extraction-Interface.md)
- [SPEC-003 — Computation plugins](SPEC-003-Cross-section-Computation-Plugin-Interface.md)
- [SPEC-004 — Block index](SPEC-004-Variable-size-Block-Index-and-Boundary-Evaluation.md)
- [SPEC-005 — Qualification and evidence](SPEC-005-Qualification-Residual-and-Evidence-Contract.md)
- [SPEC-006 — Graph and switching](SPEC-006-Channel-Graph-and-Switching-Interface.md)
- [SPEC-008 — Method learning](SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EX-008 — Branching lab](../examples/EX-008-Residual-Driven-Channel-Branching-Lab.md)
- [EXT-002 — Branching intelligence](../extensions/EXT-002-Residual-Driven-Channel-Branching-Intelligence.md)

TCI evolution is not unconditional accumulation. It is a controlled process of localizing differences, proposing constrained changes, preserving evidence, qualifying alternatives and publishing coherent versions. Incremental computation and reversible structural organization provide the engineering substrate for growing experience and method intelligence. The proposed interfaces require implementation, schema reconciliation, conformance testing and empirical comparison before claims of operational reliability or performance can be made.
