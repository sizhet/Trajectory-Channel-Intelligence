# EXT-005 — Implicit Logical Trajectory Channel Intelligence in LLMs

**Trajectory Channel Intelligence (TCI)**  
**Version:** v0.1.0 | **Status:** Research hypothesis and open engineering relay

## Abstract

Language records not only what humans know but also how they move from problems to solutions. Proofs, explanations, programs, debugging histories, scientific arguments and professional workflows contain traces of problem-solving trajectories. This extension investigates whether large-scale language learning can induce implicit intelligence concerning families of such trajectories: their common structure, variation, applicability boundaries, branching and composition. We call this candidate capability *Implicit Logical Trajectory Channel Intelligence*. The hypothesis connects Language Scaling, chain-of-thought (CoT) supervision, Structural Intelligence (SI), and growing method intelligence. It does not assert that transformers implement explicit CCC objects or channel graphs. Behavioral, representational and causal evidence are distinguished, and controlled experiments are proposed to discriminate channel learning from knowledge acquisition, memorization and generic sequence learning.

![Implicit logical trajectory channels in LLMs](../figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

## 1. Motivation: language as a record of intelligence in motion

A corpus contains statements of fact, but also demonstrations of how facts are selected, combined, challenged and applied. A mathematical proof records intermediate obligations; a debugging dialogue records hypotheses, tests and repairs; an engineering report records constraints and decisions. These are imperfect observations of intelligence in motion, not transparent records of the underlying cognitive process.

The research question is whether learning from many such records develops more than a collection of answer mappings or isolated procedures. A model may acquire the ability to navigate a family of related solution paths, including paths not literally present in training. This is the proposed bridge from language-mediated knowledge to trajectory channel intelligence.

Language is only one medium. Code, structured event logs, diagrams and interaction histories may supply complementary evidence. Their relative contributions are open empirical questions.

## 2. From explicit geometric channels to logical channels

TCI begins with CCC-based trajectories and cross-section computation. A physical trajectory has a position perspective and other CCC components. A logical trajectory instead describes successive problem-solving states. Its coordinates need not be physical, Euclidean, or even numerical.

A candidate logical state is

`q = (subject, goal, established_claims, open_obligations, context, resources, evidence)`.

A trajectory is an ordered sequence of state occurrences and transitions. A transition may apply a rule, introduce a subgoal, retrieve evidence, invoke a tool or revise a hypothesis. Its validity depends on the state and applicable constraints, not merely on linguistic plausibility.

A logical channel organizes a family of related trajectories under an explicit perspective. It may retain shared subgoals, alternative methods, state-dependent transitions, counterexamples and evidence of applicability. Logical channel membership is not equivalent to geometric proximity or proof correctness. A metric can retrieve candidates; a verifier must establish the relevant logical claim.

The analogy with physical channels is functional: localization, qualification, selection, switching and evolution. It is not an assertion of identical mathematical topology or internal implementation.

## 3. The central hypothesis

**H-TCI-LLM:** Under suitable learning conditions, language models can develop reusable functional representations of families of problem-solving trajectories, supporting context-sensitive navigation, composition and repair beyond retrieval of individual training sequences.

Three increasingly demanding interpretations must be separated:

1. Functional: behavior exhibits systematic reuse of valid path families.
2. Representational: internal states encode aspects of path-family organization beyond superficial textual features.
3. Mechanistic: interventions on those representations selectively affect the corresponding navigation or selection behavior.

Evidence for the first does not establish the second or third. Even evidence for all three would not establish that the model uses the explicit SI data model.

## 4. Candidate levels of intelligence development

| Level | Learning object | Candidate capability |
|---|---|---|
| L0 | Knowledge / CCC-like semantic objects | Retrieve and relate relevant facts |
| L1 | Logical trajectory | Reproduce or construct a valid sequence |
| L2 | Logical trajectory channel | Navigate alternatives within a path family |
| L3 | Logical channel graph | Compose or switch between path families |
| L4 | Method intelligence | Select methods using context and capability boundaries |
| L5 | Growing method intelligence | Discover, qualify and improve methods and selection policies |

These are analytical levels, not established neural stages, a universal developmental sequence, or a ranking of model quality. A system may exhibit different levels in different tasks. L5 requires evidence of durable improvement in the method-learning process; a single successful answer is insufficient.

## 5. Language Scaling as a research perspective

Language Scaling may be investigated along several dimensions in addition to corpus size:

- Knowledge coverage: facts and concepts available for use.
- Trajectory coverage: demonstrated solution paths.
- Channel coverage: diversity of valid alternatives within a problem family.
- Resolution: granularity of intermediate states and explanations.
- Connectivity: demonstrations of valid transitions between methods.
- Boundary coverage: failures, exceptions and conditions of applicability.
- Transfer coverage: reuse of structural methods across domains.

These dimensions are candidate experimental variables, not replacements for empirical scaling laws. More tokens may add redundancy rather than new structural information. More diverse trajectories may also introduce errors or inconsistent conventions. Qualification and sampling design therefore matter.

A useful experiment varies path diversity while controlling token count, problem distribution, factual content and training compute. Another varies boundary coverage while holding positive examples fixed. Interaction effects should be reported rather than assuming monotonic gains.

## 6. What CoT distillation may tell us

Training on reasoning demonstrations can provide intermediate supervision unavailable in answer-only examples. This is compatible with the hypothesis that logical trajectories are learnable. It is not proof of channel intelligence, nor is CoT distillation universally the best training method.

Alternative explanations include additional factual information, easier optimization, output-format learning, regularization, longer supervision and memorization. A written rationale may also fail to faithfully describe the computation that produced an answer.

We distinguish answer distillation, single-trajectory distillation, multiple-trajectory distillation, structured channel distillation and method intelligence distillation. The last two are proposed research interventions, not established superior techniques.

The decisive comparison is not merely answer-only versus CoT. It is whether explicit organization of the same valid trajectories improves unseen-path generation, boundary recognition, repair and transfer relative to an unstructured presentation.

See [EXT-006](EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md) and [EX-010](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md) for the experimental relay.

## 7. An analytical logical-channel fixture

Consider a symbolic task with initial state `S`, goal `G`, and two demonstrated valid paths:

```
S -> A -> B -> G
S -> C -> D -> G
```

Suppose a separately qualified connector permits `A -> D` only when condition `p` is true. A candidate unseen path is `S -> A -> D -> G`. It is valid when `p` holds and all other transition obligations are satisfied. When `p` is false it must be rejected, even if its textual pattern is familiar.

Now add a resource budget of 4. Let `S -> A` cost 2, `A -> D` cost 2, and `D -> G` cost 1. The unseen path is infeasible even with `p=true`, because its total cost is 5. The occurrence of D with zero remaining resource cannot be merged with an occurrence of D with sufficient remaining resource merely because their names match.

This fixture illustrates why a logical channel needs state-dependent qualification rather than an unconditional union of observed edges. It is an analytical example, not a neural experiment or a measured result.

## 8. Functional correspondence with TCI computing primitives

| TCI primitive | Candidate logical analogue | Qualification boundary |
|---|---|---|
| Alignment | Match problem stages or obligations | Text position alone is insufficient |
| Cross-section extraction | Identify comparable intermediate states | Preserve context and provenance |
| Localization | Retrieve relevant path families | Similarity is not validity |
| Membership | Assess candidate state or path applicability | Requires task-specific verification |
| Selection | Choose a feasible method or path | Respect goals, resources and constraints |
| Switching | Move to an alternative method | Independently qualify the connector |
| Branching | Distinguish conflicting contexts | Require evidence beyond a residual |
| Evolution | Revise the organized method asset | Validate and version changes |

This table describes a proposed functional correspondence. It does not map attention heads, layers, or token embeddings one-to-one onto SI components.

## 9. Implicit versus explicit intelligence

LLMs can generate flexible contextual sequences without an externally specified channel registry. SI proposes explicit objects with identities, evidence, versions and qualification contracts. Their strengths may be complementary.

An LLM can propose alternative explanations, candidate alignments, methods and counterexamples. SI can organize these candidates, preserve provenance, localize residuals and invoke independent verifiers. A verified external structure can guide subsequent model inference or supply training examples.

An external registry update does not itself change model weights. Context augmentation, retrieval, tool use, fine-tuning and distillation are distinct mechanisms and should be evaluated separately.

Traditional software also performs dynamic search and planning; the proposed distinction is not static software versus intelligent LLMs. The research objective is to test whether explicit, evolving method organization adds value to existing computational approaches.

## 10. Two-Ways CCC and active imitation

Forward CCC asks which qualified paths can proceed from a current state. Reverse CCC asks which obligations, evidence and resources are required to reach a desired claim. Reverse computation need not be an inverse function; it can return multiple conditional requirement sets or no supported result.

A teacher model can be actively queried for alternative methods, missing conditions and counterexamples. An independent oracle checks the resulting candidates. The SI organizer records qualified paths and rejected claims separately. A student model receives controlled supervision derived from this record.

This connects TCI with Imitation-Based Method Transfer (IBMT): imitation is not passive copying, but a candidate source for qualified structural learning. Teacher confidence is not a substitute for evidence.

## 11. Controlled behavioral validation

Use synthetic tasks with exact transition semantics before introducing ambiguous professional tasks. Suitable families include resource-constrained planning, symbolic rewriting and small verifiable proofs. Generate disjoint training, validation and test families before training. Hold out entire graph templates or rule combinations as well as individual paths.

| Group | Supervision |
|---|---|
| G0 | Answers only |
| G1 | Answers and relevant facts |
| G2 | Single valid CoT |
| G3 | Shuffled CoT with matched content |
| G4 | Multiple valid CoTs in flat form |
| G5 | The same trajectories with structured channel organization |
| G6 | Channel structure with counterexamples and switching conditions |

G3 controls sequence organization imperfectly: shuffling may introduce contradictions or unnatural language. Include a coherent non-procedural control. For G5 versus G4, compare both content-matched and compute-matched conditions; explicit structure may add tokens. For G6, add a flat counterexample-matched control to isolate organization from new information.

Use identical base checkpoints, comparable optimization settings, multiple seeds, and documented teacher sampling. Report training tokens, compute, inference budget, and all exclusions. Keep the independent oracle outside the student training loop except for explicitly designated supervision.

Primary metrics: exact answer correctness, valid unseen-path rate, invalid-path acceptance rate, successful repair rate, feasible switching rate, and cross-family transfer. Report denominators, uncertainty intervals, seed variation and failure cases. Predefine the primary comparison and minimum practically meaningful effect before training.

## 12. Internal representation and causal validation

For an accessible open-weight model, collect hidden states at independently annotated logical stages. Align by state semantics rather than raw token index. Compare within-family and between-family distances using held-out templates and surface paraphrases.

Controls should include token identity, sequence length, position, answer identity, task difficulty and random or untrained representations. Fit probes only on training splits and evaluate on unseen families. Probe success establishes decodability, not necessarily use by the model.

Candidate causal tests include activation patching between matched contexts, targeted ablation and controlled interventions on candidate subspaces. Compare with random, norm-matched and unrelated-feature interventions. Measure selective effects on valid switching or boundary recognition alongside general language performance. Interventions may cause off-distribution damage; a performance drop alone is not evidence for a channel mechanism.

Embedding geometry can fold distinct logical states together or separate equivalent states. Multi-perspective alignment, local evidence and explicit verification are therefore essential. Negative findings must be retained; a channel-like representation may be distributed, nonlinear, absent, or inaccessible to the chosen method.

## 13. Residual-driven intelligence development

A failed student prediction should be localized before new supervision is generated. Possible residuals include missing knowledge, invalid transition, incorrect state alignment, insufficient resource tracking, unsupported method switching and poor transfer. Each suggests a different intervention.

A CDE-style training-data evolution cycle is proposed:

1. Record the failure with immutable model, dataset and verifier versions.
2. Localize the candidate residual without assuming its cause.
3. Propose competing data or method deltas, including no change.
4. Qualify generated examples independently and check leakage.
5. Train candidate checkpoints under matched budgets.
6. Compare on development data and publish only under predefined policy.
7. Preserve lineage and evaluate the final selected checkpoint on a sealed test set.

Checkpoint restoration can restore model parameters but cannot undo external actions already taken. Repeated test-set feedback invalidates its independence. Use fresh held-out families for subsequent research cycles.

## 14. Evidence record and reproducibility

Illustrative record (not an experimental result):

```yaml
experiment_id: TCI-LLM-001
status: proposed
base_model_ref: null
dataset_version: null
oracle_version: null
comparison: G5_vs_G4
matching_protocol: content_and_compute_separate_controls
heldout_unit: graph_template
primary_metric: valid_unseen_path_rate
secondary_metrics:
  - invalid_path_acceptance_rate
  - repair_success_rate
  - switching_success_rate
training_seeds: []
results: null
qualification: not_evaluated
```

A completed run should record model and tokenizer identifiers, licenses, dataset hashes, split manifests, teacher prompts, oracle code, training configuration, hardware, seeds, evaluation scripts and raw predictions. Do not publish private training records or proprietary model assets without authorization. Missing results are unknown, not zero.

## 15. Falsifiable hypotheses

| ID | Hypothesis | Disconfirming observation under the specified protocol |
|---|---|---|
| H-EXT5-A | Valid ordered trajectory supervision contributes beyond relevant facts | No reproducible gain over matched factual and order controls |
| H-EXT5-B | Diverse valid paths improve unseen-path generation | Gains vanish on held-out templates or after token matching |
| H-EXT5-C | Explicit channel organization contributes beyond flat multi-CoT | G5 fails to improve the preregistered metric relative to G4 |
| H-EXT5-D | Boundary and switching supervision improves context-sensitive method use | No gain over flat counterexample-matched supervision, or unacceptable regression |
| H-EXT5-E | Internal representations support channel-related behavior | Controlled probes and interventions fail to provide selective evidence |

A null result in one model or task does not rule out every possible formulation. It does constrain the tested claim. Report negative results, confidence intervals, and alternative explanations rather than redefining success after evaluation.

## 16. Bottom-up engineering roadmap

**Phase I — Symbolic substrate.** Implement state occurrences, guarded transitions, path replay, channel construction and exact reference labels. EX-010 supplies a starting fixture; its symbolic results cannot establish neural learning.

**Phase II — Controlled student training.** Train small accessible models on G0–G6 and matched ablations. Establish behavioral evidence before increasing scale.

**Phase III — Representation and mechanism.** Use held-out logical state annotations, probes and controlled interventions to investigate the internal hypothesis.

**Phase IV — Growing intelligence relay.** Test active teacher elicitation, residual-driven data evolution, cross-domain transfer and explicit SI assistance. Compare frozen-model retrieval, fine-tuning, and hybrid systems independently.

Advance only when the previous phase has a reproducible artifact and documented limitations. A large model is not a prerequisite for the first two phases.

## 17. Research connections and open residuals

TCI connects with [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence) through Language Scaling, [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer) through active imitation, [MET](https://github.com/sizhet/Method-Evolution-and-Transfer) and [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) through method evolution, and [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence) through rule and capability-boundary learning. These are research connections, not claims of independently established efficacy.

Relevant external baseline families include sequence learning, reasoning distillation, process supervision, search and planning, program induction, retrieval-augmented generation, graph-based reasoning and mechanistic interpretability. A systematic literature review and priority assessment remain open. No claim is made that these areas lack trajectory-like representations.

Open relay questions include the minimum sufficient logical state, whether channels can be discovered without explicit annotations, how to distinguish memorized templates from compositional generalization, how to preserve long-tail alternatives, whether channel granularity is learnable, and how to identify useful causal representations without imposing SI terminology on neural computation.

## 18. Conclusion

Knowledge learning can increase what a system knows. Trajectory learning can increase the ways it solves problems. Channel learning may organize families of those ways. Method learning may improve how those ways are discovered, selected and evolved.

The proposed contribution is a research bridge from implicit language-mediated intelligence to explicit, qualifiable and growing structural method intelligence. Its central hypothesis remains open. The purpose of active logical channel distillation is to make that hypothesis experimentally accessible, not to assume its truth.

### Internal reading path

- [TCI-010 — Channel-Based Growing Method Intelligence](../papers/TCI-010-Channel-Based-Growing-Method-Intelligence.md)
- [TCI-011 — Discrete-Continuous Hybrid Structural Computation](../papers/TCI-011-Discrete-Continuous-Hybrid-Structural-Computation.md)
- [SPEC-008 — Method Selection and Learning Interface](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md)
- [EXT-003 — Cross-section and Channel Method Learning](EXT-003-Cross-section-and-Channel-Method-Learning.md)
- [EXT-004 — AI-Native Structural Process Intelligence](EXT-004-From-Domain-Software-to-AI-Native-Structural-Process-Intelligence.md)
- [EXT-006 — Active Trajectory Channel Distillation and Validation](EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md)
- [EX-010 — Active Logical Channel Distillation Lab](../examples/EX-010-Active-Logical-Channel-Distillation-Lab.md)

**Research status:** specification-first extension. No new LLM training, hidden-state analysis, causal intervention, or statistical experiment was performed for this document. All neural claims remain hypotheses.
