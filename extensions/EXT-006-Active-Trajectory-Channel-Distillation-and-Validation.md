# EXT-006 — Active Trajectory Channel Distillation and Validation

**Trajectory Channel Intelligence (TCI)**  
*Active and Controlled Development of Logical and Method Intelligence*  
Version: v0.1.0 | Status: Proposed research extension; neural experiments pending

## Abstract

This extension proposes active trajectory channel distillation as both an intelligence-transfer mechanism and an experimental instrument for investigating intelligence development in large language models (LLMs). Rather than treating teacher answers or individual chains of thought (CoTs) as the only units of supervision, it investigates qualified families of logical trajectories, their shared structures, alternative paths, capability boundaries, counterexamples, and conditional switching relations. A controlled experimental program separates knowledge coverage, ordered trajectory supervision, trajectory diversity, explicit channel organization, and boundary-aware method supervision. Behavioral, representational, and causal evidence are distinguished. The central hypothesis is that explicit structural organization may improve the acquisition and transfer of problem-solving methods beyond flat collections of reasoning traces. Neither this hypothesis nor a particular internal neural implementation is assumed to be established.

![Active trajectory channel distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

## 1. Motivation and research boundary

Language records not only facts but also transformations between problem states: proofs, programs, diagnostic procedures, engineering decisions and revisions. Large-scale language learning may therefore acquire some regularities of problem-solving paths. The hypothesis introduced in [EXT-005](EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) is that some such regularities may function as implicit logical trajectory channels.

CoT supervision provides a motivation for testing this hypothesis, not a proof. Gains from rationale supervision can arise from additional facts, intermediate targets, regularization, token exposure, optimization effects or teacher quality. CoT distillation is not universally superior to answer distillation. A fluent rationale is not necessarily faithful to a model's internal computation or logically correct.

The proposed research changes the question from whether a teacher can produce useful explanations to which structural properties of supervision contribute to which capabilities, under what conditions, and at what cost.

## 2. Five candidate levels of distillation

| Level | Supervision object | Intended capability |
|---|---|---|
| D1 | Answer or output distribution | Problem-to-answer mapping |
| D2 | One qualified logical trajectory | Reproduction of a valid path |
| D3 | Multiple qualified trajectories | Alternative path generation |
| D4 | Structured trajectory channel | Shared states, variation, composition and boundaries |
| D5 | Method intelligence records | Selection, repair, switching and method evolution |

These are distinctions between experimental treatments, not a proven hierarchy of neural development. Higher levels may cost more and may underperform simpler treatments. A teacher's output distribution and textual answer are also distinct forms of D1 supervision; the initial experiment uses textual targets to avoid conflating them.

## 3. Structural supervision object

Let a logical trajectory be an ordered sequence of CCC occurrences with state, operation, context, constraints and evidence references. Each transition has an independently checkable precondition and state update where the domain permits one.

A candidate logical channel is a versioned object containing a family of qualified trajectories, a state correspondence policy, a typed graph, applicability conditions, negative evidence, and lineage. A channel need not be Euclidean or convex. Graph connectivity is not automatically logical validity. In particular, merging nodes by their textual labels can erase resource, subject or context differences and introduce invalid paths.

An observed teacher trace is evidence of what the teacher emitted, not evidence of correctness. Derived correspondences and generated paths retain distinct provenance. Generated paths require independent replay before admission. A failed check is recorded with its scope; absence of evidence is not a negative label.

The initial graph representation uses complete symbolic states. Later learned encodings may support localization, but exact qualification remains independent of embedding proximity. See [SPEC-005](../specs/SPEC-005-Qualification-Residual-and-Evidence-Contract.md) and [SPEC-006](../specs/SPEC-006-Channel-Graph-and-Switching-Interface.md).

## 4. Active teacher elicitation and independent qualification

The teacher is queried under deliberately varied conditions: alternative valid methods, changed resource budgets, missing prerequisites, counterexamples, alternative representations, and requests to repair invalid paths. Record the teacher version, prompt, sampling configuration, seed when available, output and cost. Do not require access to private internal reasoning; externally produced solution traces suffice.

The qualification service replays each proposed step using an independently implemented domain oracle. It checks initial state, guards, state updates, cumulative resources and terminal goals. For tasks with incomplete formalization, expert review or empirical evidence may be necessary; uncertain labels remain indeterminate.

Active elicitation is adaptive only on the training or development partition. The sealed evaluation partition is not used to generate training counterexamples or to select prompts. Teacher errors, duplicate paths and rejected proposals are counted rather than silently discarded from cost accounting.

## 5. Seven controlled experimental groups

| Group | Treatment | Primary comparison |
|---|---|---|
| G0 | Question and answer | Reference baseline |
| G1 | Answer and relevant facts | Additional knowledge versus G0 |
| G2 | One ordered valid CoT | Ordered path supervision versus G1 |
| G3 | Same rationale content with shuffled intermediate steps | Order contribution versus G2 |
| G4 | Multiple valid CoTs, flat representation | Diversity versus G2 |
| G5 | Same valid trajectories, explicit channel organization | Structural organization versus G4 |
| G6 | Channel plus counterexamples, guards and switching supervision | Boundary-aware supervision versus G5 |

G3 is a diagnostic control, not a recommendation to train on false reasoning. Preserve the question and answer and shuffle only eligible intermediate units; report accidental valid permutations and exclude or separately analyze them under a predeclared rule. An additional coherent-but-irrelevant rationale control can distinguish ordering from general linguistic fluency.

G4 versus G5 is the primary structural contrast. Match the underlying qualified paths and factual content. Graph serialization introduces relational tokens; use a flat relational-content control with the same explicit relations but without graph grouping, and a format-only control with noninformative grouping. This separates relational information from presentation and organization as far as feasible. G6 adds information; its comparison with G5 alone cannot isolate the contribution of counterexamples from additional tokens. Add separate guard-only, negative-only and switching-only ablations.

## 6. Resource matching and experimental discipline

Use the same base checkpoint, tokenizer, optimizer family, context limit, task splits, evaluation decoding policy and tuning budget. Randomize training seeds and group assignment where appropriate. Report trainable parameters, supervised tokens, total processed tokens, optimizer steps, wall time and accelerator consumption.

Exact matching of unique examples, tokens and compute may be impossible simultaneously. Run complementary token-matched and task-matched comparisons; disclose remaining differences. For the primary contrast, avoid truncating structured targets or padding with meaningful new facts. Record the effective loss mask and target length distribution. Use the same answer extraction and independent oracle across groups.

Pre-register the primary endpoint, minimum practically relevant effect, sample size or power procedure, seed count, exclusion rules and analysis plan before opening the test set. Use a pilot on development data to estimate variance. Report per-seed results and paired task-level uncertainty; use hierarchical or cluster-aware resampling when tasks share a generator or graph. Correct or clearly label exploratory multiple comparisons. Do not treat failure to reach significance as evidence of equivalence.

## 7. Controlled channel variables

| Variable | Operational definition in a finite task family |
|---|---|
| Density | Number of distinct qualified paths per problem/context |
| Diversity | Distribution of method families or state-transition differences |
| Coverage | Fraction of a declared oracle-defined path or state universe represented |
| Resolution | Granularity of intermediate state and operation records |
| Connectivity | Number and type of independently qualified connectors |
| Boundary coverage | Coverage of specified guard failures and near-boundary cases |
| Transfer coverage | Diversity of source and target task families represented |

These variables are not independent by default. Increasing path count may increase coverage and tokens simultaneously. Use factorial or carefully matched interventions and report correlations. For large spaces, coverage is relative to a declared sampled universe, not the unknown set of all possible methods. Language Scaling is a complementary research perspective, not a replacement for empirical scaling laws.

## 8. Initial symbolic fixture

Reuse the finite-state resource-constrained tasks in [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md). Consider A to D with edges A→B (resource 1, cost 1, permit required), A→C (2,2), C→B (2,1), B→D (2,1), C→D (3,4). Resource is consumed monotonically; the permit is fixed within an episode.

With no permit and budget 5, A→C→D is feasible at cost 6. With budget 6, A→C→B→D is feasible at cost 4 and is preferred under minimum-cost selection. With permit and budget 3, A→B→D is feasible at cost 2. These are analytical fixture expectations, not neural training results.

A complete state includes node, remaining resource and permit. The same node reached with different remaining resource must not be merged without a proven equivalence. To test unseen path composition, withhold a complete valid path while exposing selected constituent transitions in training contexts. Keep a separate stricter split with unseen graph topology or operation semantics. Report these splits separately: recombination is not the same as cross-domain transfer.

A small oracle can enumerate all simple paths in the acyclic fixture, replay guards and resource updates, and compute minimum feasible cost. Larger cyclic tasks require bounded search or a complete solver with explicit termination assumptions. The fixture is deliberately simple enough to audit before introducing LLMs.

## 9. Evaluation beyond final-answer accuracy

| Endpoint | Measurement |
|---|---|
| Answer accuracy | Correct final result under independent oracle |
| Path validity | All intermediate transitions and terminal conditions valid |
| Unseen path generation | Valid held-out paths generated, excluding exact training traces |
| Invalid path detection | False acceptance and false rejection on labeled paths |
| Repair | Fraction of corrupted paths repaired within a fixed budget |
| Switching | Qualified alternative selected after a context or guard change |
| Method selection | Feasibility and regret relative to oracle optimum |
| Transfer | Performance on held-out task families without test adaptation |
| Calibration | Reliability of explicit confidence or abstention scores |
| Efficiency | Tokens, latency, oracle calls and compute per qualified outcome |

Use path validity as the proposed primary endpoint for the first G4/G5 experiment; designate unseen composition as a key secondary endpoint. Report answer-correct but path-invalid cases separately. For tasks without unique optimal solutions, accept any independently qualified path meeting the declared objective. Regret is defined only when a feasible reference optimum is available; infeasible outputs are reported separately. Distinguish abstention from error and report coverage-risk curves where appropriate.

## 10. Behavioral, representational and causal evidence

Behavioral evidence concerns what the student can do under controlled evaluation. Improved generalization supports a functional hypothesis, but does not identify an internal mechanism.

Representational evidence may use open-weight models to extract hidden states at aligned logical stages. Compare within-channel and between-channel distances, held-out probes and representational similarity across treatments. Control for token identity, sequence length, position, answer identity, task difficulty and lexical templates. Fit alignment and dimensionality reduction on training data only. Compare metrics and report distortion; a Euclidean projection is a perspective, not the native neural structure.

Causal evidence requires intervention. Candidate experiments include activation patching between matched contexts, ablation of candidate features and controlled changes to guard-related representations. Use random, norm-matched and unrelated-feature controls, multiple layers and independent tasks. Measure both target effects and general degradation. A successful intervention supports a causal role in the tested computation, not the existence of a universal channel module. A failed intervention may reflect an inadequate intervention rather than absence of the capability.

The three evidence levels must remain distinct. No hidden-state experiment or neural intervention is reported as completed in this extension.

## 11. Two-Ways CCC and active intelligence development

Forward CCC maps a problem state and candidate method to possible trajectories, outcomes and qualification evidence. Reverse CCC starts from a desired capability or a failed evaluation and proposes missing prerequisites, counterexamples, path families or training interventions. Reverse inference generates hypotheses; it does not uniquely recover the causes of a neural failure.

For example, a student that accepts an invalid connector may need guard supervision, finer state identity, more negative examples or a better verifier. Competing interventions should be compared rather than assuming that more CoT is the answer. A student that reproduces known paths but fails on held-out composition may benefit from connector supervision or may simply lack the relevant operation knowledge.

This creates a research loop: observe capability → localize residual → propose training delta → qualify data → train candidate → independently evaluate → retain, reject or revise. The loop connects to IBMT active imitation and DGML-IFL counterexample-driven method growth.

## 12. Residual-driven evolution and CDE

Maintain immutable versions of datasets, channel graphs, teacher outputs, qualification policies, student checkpoints and evaluation configurations. A candidate delta may add a qualified path, repair a state correspondence, add a counterexample, split a channel by context, change a serialization or revise a selection policy.

Stage candidate changes separately. Compare against no-change and simpler alternatives under a fixed development budget. Publish only after qualification and record the exact evidence and lineage. Rejected candidates remain useful evidence within the permitted data retention policy. A rollback restores a historical configuration or checkpoint under a new manifest; it does not undo external actions or guarantee reversal of all downstream effects.

Avoid repeated adaptive use of a single test set. Use development data for evolution and reserve independent final tests or fresh evaluation cohorts. Bound the number of iterations and report total teacher, verifier and training costs. See [SPEC-007](../specs/SPEC-007-Incremental-Channel-Evolution-and-Rollback.md).

## 13. Evidence and reproducibility contract

The following illustrative record is a proposed manifest, not a completed run:

```yaml
experiment_id: TCI-EXT006-G4-G5-PILOT
status: proposed
base_checkpoint: null
teacher_version: null
oracle_version: null
channel_version: null
training_split_digest: null
development_split_digest: null
sealed_test_split_digest: null
primary_contrast: G5_vs_G4
primary_endpoint: path_validity
resource_matching: [token_matched, task_matched]
seed_list: null
minimum_relevant_effect: null
qualification_status: not_evaluated
results: null
lineage: []
```

Each path record should retain task and context identifiers, source trace reference, origin, state and transition references, oracle result, rejection reason if any, and partition assignment. Keep evaluation predictions and oracle labels separately. Record software versions, hardware, hyperparameters, serialization templates, sampling policy, and dataset generation code. Publish reproducible artifacts subject to license, privacy and access restrictions. Do not expose confidential teacher data or assume rights to train on proprietary outputs.

## 14. Falsifiable hypotheses

| ID | Hypothesis | Failure or limiting condition |
|---|---|---|
| H-EXT6-A | Ordered qualified trajectories improve path validity beyond matched factual supervision. | No practically relevant gain over G1 or order controls. |
| H-EXT6-B | Diverse valid trajectories improve unseen path generation over single-path supervision. | Gains disappear after matching tokens, task coverage and knowledge. |
| H-EXT6-C | Explicit channel organization yields an independent benefit over flat multi-CoT supervision. | G5 does not outperform matched G4 and relational-content controls on the primary endpoint. |
| H-EXT6-D | Boundary and switching supervision improves repair, rejection and conditional method selection. | Gains are absent, attributable only to extra data, or offset by unacceptable false rejection. |
| H-EXT6-E | Controlled supervision changes identifiable internal representations that contribute causally to channel-related behavior. | Candidate effects fail held-out representational or intervention controls; the tested mechanism is unsupported. |

Each hypothesis is scoped to a model, task family, supervision regime and resource budget. Negative results refine capability boundaries rather than automatically refuting every possible formulation of TCI. Conversely, positive results do not establish a universal neural mechanism.

## 15. Bottom-up validation roadmap

**Phase I — Symbolic foundation.** Implement and independently test the oracle, state identity, path enumeration, graph serialization and split generator. Verify that flat and structured treatments contain the intended matched information. Use EX-010 as the initial reference.

**Phase II — Small-model controlled distillation.** Select an accessible open-weight checkpoint and run G0–G6 on synthetic tasks with multiple seeds. Prioritize the G4/G5 contrast and report all controls and costs. No specific checkpoint or training budget is mandated before a feasibility pilot.

**Phase III — Generalization and active development.** Add unseen topology, context changes, counterexamples, repair and transfer tasks. Compare fixed training sets against residual-driven active elicitation under equal total budgets. Preserve a sealed final test.

**Phase IV — Mechanistic investigation.** Conduct hidden-state alignment, probing and causal interventions with independent controls. Replicate across model families and task domains before making broad claims.

A phase may stop if its prerequisites fail. A reliable negative result is a successful research deliverable. Large-scale training is not required for the initial symbolic MVP.

## 16. Baselines and competing explanations

The research should compare answer-only supervision, rationale supervision, multi-path distillation, process supervision, graph-structured reasoning, curriculum learning, active learning, verifier-guided generation and retrieval-assisted inference. These are established or active research categories, not inventions claimed by TCI. A systematic related-work review is still required before novelty claims are made.

Potential competing explanations include extra knowledge, target length, teacher quality, formatting cues, memorization, search at inference time, optimization regularization and oracle leakage. A structured model may also perform worse because serialization increases cognitive or computational burden. Include matched flat relational supervision, format controls, inference-only channel retrieval, and an explicit symbolic solver baseline. Separate learned capability from external tool assistance.

## 17. Open residuals and research relays

- What is the appropriate logical state identity when complete symbolic states are unavailable?
- Which channel structures survive changes in language, representation or domain?
- Can channel density, diversity and boundary coverage be varied independently at useful scale?
- How can generated trajectories be qualified in open-ended tasks without a complete oracle?
- When does explicit organization become redundant with the student's implicit representations?
- Can active elicitation reduce total learning cost after teacher and verifier costs are included?
- How can method and meta-method supervision be separated experimentally without circular evaluation?
- What evidence would justify transferring a learned capability boundary to a new domain?

Research connections: [EXT-003](EXT-003-Cross-section-and-Channel-Method-Learning.md), [EXT-005](EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md), [EXT-007](EXT-007-Discrete-Continuous-Perspective-Unification.md), [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md), [TCI-010](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), and [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence). These links identify research relays, not independent empirical confirmation.

## 18. Conclusion

Active trajectory channel distillation proposes a shift from transferring isolated outputs toward investigating the transfer of organized problem-solving experience. Its scientific value depends on distinguishing the contributions of knowledge, path order, path diversity, structural organization and method boundaries through controlled experiments.

The immediate deliverable is a specification-first validation program with a small symbolic foundation. Neural training, statistical evaluation, mechanistic analysis and independent replication remain future work. The broader objective is to make intelligence development an experimentally addressable process: not merely observing what a model has learned, but deliberately varying the structure of learning experience and measuring what capabilities emerge, fail or transfer.

**Distillation may become not only a means of transferring intelligence, but also an instrument for investigating how intelligence develops.**
