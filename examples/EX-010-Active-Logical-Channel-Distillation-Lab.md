# EX-010 — Active Logical Channel Distillation Lab

**Trajectory Channel Intelligence (TCI) · v0.1.0**  
**Status:** Experimental protocol and executable synthetic fixture; neural distillation not yet performed.

## 1. Purpose

Investigate whether explicitly organized logical trajectory channels provide a learning advantage beyond answer supervision, individual rationales, and multiple unorganized rationales. The experiment connects TCI to Language Scaling, imitation-based method transfer (IBMT), and growing method intelligence. It does not assume that a transformer implements CCC objects internally.

![Active trajectory channel distillation](../figures/Fig-013-Active-Trajectory-Channel-Distillation.png)

Read [SPEC-008](../specs/SPEC-008-Method-Selection-and-Learning-Interface.md), [EXT-005](../extensions/EXT-005-Implicit-Logical-Trajectory-Channel-Intelligence-in-LLMs.md) and [EXT-006](../extensions/EXT-006-Active-Trajectory-Channel-Distillation-and-Validation.md).

## 2. Operational definitions

A logical trajectory is an ordered sequence of state occurrences and operations, with explicit preconditions, effects and evidence references. A logical channel is a versioned family of qualified trajectories sharing a task objective and an explicitly declared context. A channel may contain alternative paths, branches, constraints and qualified connectors. A method channel organizes the procedures that discover, select, repair or compose such trajectories.

A textual CoT is a rationale artifact, not necessarily a faithful trace of internal computation. A verified symbolic trace is evidence of a valid solution, not evidence of the neural mechanism producing it. Distillation here means training a student on teacher-derived supervision; an external registry or prompt-only experiment is a separate intervention.

![Implicit logical channels](../figures/Fig-012-Implicit-Logical-Trajectory-Channels-in-LLMs.png)

## 3. Experimental task family

Use finite directed state-transition problems with explicit guards, additive nonnegative costs and resource consumption. The task is to reach a target under a resource budget, minimizing cost. An exact enumerator supplies labels independently of the teacher. Initially use acyclic graphs, then introduce state-dependent guards and bounded cycles in separate experiments.

The base fixture has edges A→B (resource 1, cost 1, permit required), A→C (2,2), C→B (2,1), B→D (2,1), C→D (3,4). Without a permit, budget 5 admits A→C→D; budget 6 also admits the cheaper A→C→B→D. With a permit and budget 3, A→B→D is feasible. A graph adjacency relation alone is not a qualified transition.

Use randomized node names, graph motifs, edge weights and guard assignments. Include unreachable tasks and tasks with multiple equally optimal paths. The model must be allowed to abstain; abstention is scored separately from correctness.

## 4. Seven supervision arms

| Arm | Supervision | Primary contrast |
|---|---|---|
| G0 | Question and final answer | Answer baseline |
| G1 | Answer and relevant facts, without ordered solution | Knowledge exposure |
| G2 | Answer and one verified trace | Single trajectory |
| G3 | Answer and order-shuffled trace, explicitly marked unordered | Order contribution |
| G4 | Answer and multiple verified traces | Trajectory diversity |
| G5 | Same traces as G4 plus explicit shared nodes, branch and guard organization | Channel organization |
| G6 | G5 plus verified counterexamples, repair and switching supervision | Boundary and method learning |

G3 is a diagnostic control, not a claim that corrupted rationales are desirable. Include a separate unmarked-shuffle sensitivity arm only if its training semantics and noise exposure are documented. G5 must not silently receive additional task facts. Use equivalent serializations of the same facts for G4/G5, and a matched unstructured counterexample arm for G6. Otherwise content and organization are confounded.

## 5. Active teacher–organizer–student protocol

1. Generate tasks and exact reference answers.
2. Ask the teacher for diverse candidate traces, including alternatives and explanations of failure.
3. Parse operations into typed CCC-compatible state occurrences; retain the original text and source identity.
4. Replay every trace against the independent oracle. Reject invalid traces from positive supervision; retain labeled counterexamples separately.
5. Align traces by state and context, not textual position. Merge occurrences only when their relevant state, remaining resources and guards agree.
6. Build channel representations and matched flat representations.
7. Train independently initialized copies of the same student checkpoint under controlled budgets.
8. Evaluate on frozen held-out tasks and localize residuals.
9. Propose a new training-data delta, qualify it on development data and publish a new dataset version. Do not adapt to the frozen test set.

## 6. Two-Ways CCC

Forward: given state, guards and resources, enumerate candidate paths and replay their transitions. Reverse: given a target and desired cost, derive candidate prerequisite sets and minimum resource requirements. Reverse requirements are conditional, not facts already established. Active observation requests missing guard evidence; active imitation proposes a new trace; neither bypasses qualification.

For the base fixture, the target D has three candidate requirement sets: permit and budget ≥3 for A-B-D; budget ≥6 for A-C-B-D; budget ≥5 for A-C-D. These are path-specific requirements, not universal necessities.

## 7. Executable reference fixture

Python 3 standard library only. Save the following block as `logical_channel_lab.py` and run `python logical_channel_lab.py`. It validates the symbolic task generator, trace replay, conditional requirements, channel state identity and matched trace serialization. It does **not** train a neural model.

```python
from dataclasses import dataclass
from collections import defaultdict
import json

@dataclass(frozen=True)
class Edge:
    src: str
    dst: str
    resource: int
    cost: int
    permit: bool = False

EDGES = (Edge('A','B',1,1,True), Edge('A','C',2,2),
         Edge('C','B',2,1), Edge('B','D',2,1), Edge('C','D',3,4))
LOOKUP = {(e.src,e.dst): e for e in EDGES}

def paths(src='A', target='D', seen=()):
    if src == target:
        yield (src,)
        return
    for e in EDGES:
        if e.src == src and e.dst not in seen + (src,):
            for tail in paths(e.dst,target,seen+(src,)):
                yield (src,) + tail

def requirements(path):
    if len(path) < 2 or path[0] != 'A' or path[-1] != 'D':
        raise ValueError('invalid endpoints')
    es = [LOOKUP[a,b] for a,b in zip(path,path[1:])]
    return sum(e.resource for e in es), sum(e.cost for e in es), any(e.permit for e in es)

def replay(path,budget,permit):
    try:
        r,c,p = requirements(path)
    except (KeyError,ValueError):
        return False,None
    return r <= budget and (permit or not p), c

def oracle(budget,permit):
    valid = [(requirements(p)[1],p) for p in paths() if replay(p,budget,permit)[0]]
    return min(valid) if valid else None

def channel(budget,permit):
    graph = defaultdict(set)
    valid = [p for p in paths() if replay(p,budget,permit)[0]]
    for p in valid:
        remaining = budget
        for a,b in zip(p,p[1:]):
            e = LOOKUP[a,b]
            src = (a,remaining,permit)
            remaining -= e.resource
            graph[src].add((b,remaining,permit))
    return valid,graph

def serialize(budget,permit):
    valid,graph = channel(budget,permit)
    flat = {'traces':[list(p) for p in valid]}
    structured = {'traces':flat['traces'], 'links':[
        {'source':list(k),'targets':[list(t) for t in sorted(v)]}
        for k,v in sorted(graph.items())]}
    return flat,structured

assert len(list(paths())) == 3
assert oracle(5,False) == (6,('A','C','D'))
assert oracle(6,False) == (4,('A','C','B','D'))
assert oracle(3,True) == (2,('A','B','D'))
assert oracle(4,False) is None
assert not replay(('A','B','D'),6,False)[0]
assert not replay(('A','D'),9,True)[0]
assert not replay(('A','C','B','D'),5,False)[0]
assert replay(('A','C','D'),5,False)[0]
flat,structured = serialize(6,True)
assert flat['traces'] == structured['traces']
_,g = channel(6,True)
assert ('B',5,True) in g and ('B',2,True) in g
for budget in range(9):
    for permit in (False,True):
        valid,g = channel(budget,permit)
        assert all(replay(p,budget,permit)[0] for p in valid)
        assert bool(valid) == (oracle(budget,permit) is not None)
        for source,targets in g.items():
            for target in targets:
                assert target[1] <= source[1]
print('Symbolic fixture passed: 18 budget/permit contexts.')
print(json.dumps(structured,indent=2))
```

The graph key includes remaining resources and permit status; merging only by node name could create invalid recombinations. The structured serialization contains redundant links and is not token-matched. It is a fixture for representation construction, not the final controlled training dataset.

## 8. Dataset and leakage control

Split by graph family, not by individual trace. Keep all renamings and alternate traces of a graph in the same partition. Freeze train, development and test manifests before training. Hold out novel motifs, longer paths, guard combinations and alternative valid paths. For path-composition tests, withhold particular valid trajectories while exposing their constituent transitions only in training tasks; record precisely which components were seen.

Use a pilot of 1,000 training, 200 development and 400 test graph instances per task family, subject to a power analysis and compute budget. These are proposed counts, not collected data. Generate labels by oracle before teacher calls. Record rejection rates and avoid silently selecting only easy teacher successes.

## 9. Training controls

Use one open-weight student architecture and checkpoint, identical tokenizer, optimizer family, context limit and decoding policy. Run at least three independent seeds as a pilot; expand based on uncertainty. Compare both equal supervised-token budgets and equal unique-task budgets in separate experiments, because both cannot generally be held fixed simultaneously. Record actual training tokens, optimizer steps, wall time and hardware. Tune each arm under the same development budget. Use masked loss consistently for prompt and target fields. Report teacher generation costs separately.

For G4/G5, serialize identical propositions and traces with different organization; include a flat redundant-link control to isolate explicit structure from extra tokens. For G6, compare matched counterexample content without structured boundary labels. Randomize presentation order where appropriate. Do not claim a causal organization effect if these controls fail.

## 10. Evaluation metrics

| Metric | Operational definition |
|---|---|
| Answer accuracy | Correct optimal cost or correct infeasibility |
| Trace validity | Every transition and cumulative guard passes replay |
| Optimality | Valid trace achieves oracle cost |
| Novel path success | Valid held-out trajectory not present in training |
| Boundary discrimination | Valid/invalid candidate classification; FAR and FRR separately |
| Repair success | Invalid trace corrected under a fixed attempt budget |
| Switching success | Replanning after a guard or resource change |
| Transfer | Performance on held-out graph families and separately designed domains |
| Efficiency | Tokens, training compute, inference latency and memory |

Report denominators, invalid output rates and abstention coverage. An undefined FAR or FRR is not zero. Score final answers and traces independently. Report paired task-level differences, uncertainty intervals clustered by graph family, and seed variation. Pre-register primary contrasts G2−G0, G4−G2, G5−G4 and G6−matched-counterexample control; adjust for multiple primary comparisons. A null or negative result is a valid outcome.

## 11. Active interventions

Vary channel density, diversity, coverage, granularity, boundary examples and connector availability independently where possible. Include redundant paraphrases as a diversity control. Distinguish more traces from more distinct valid solution strategies. Use budget changes and guard flips as counterfactual interventions. Require a student to identify the failed transition, propose an alternative, and replay it. A correct final answer alone does not establish method learning.

## 12. Internal representation and causal validation

Three evidence levels must remain separate:

- Behavioral: systematic gains on novel valid paths, repair and switching.
- Representational: held-out probes or similarity analyses reveal state, branch or guard information in hidden activations.
- Causal: targeted interventions alter the predicted logical behavior more than matched random or unrelated interventions.

For open-weight students, collect activations at aligned semantic steps, control for token identity, sequence length and position, and compare pre/post-training representations. Fit probes on training families only. Evaluate multiple distance metrics and report embedding distortion. Use activation patching between matched tasks differing in one guard, with random-layer and random-direction controls. Probe success or clustering alone is not proof of a channel mechanism; causal effects may still admit competing explanations.

## 13. Evidence and CDE record

```yaml
experiment_id: EX-010
protocol_version: 0.1.0
artifact_kind: synthetic_symbolic_fixture
neural_training_status: not_run
reference_oracle: exhaustive_acyclic_path_enumeration
origin: generated
qualification_scope: symbolic_fixture_only
training_manifest: null
student_checkpoint: null
heldout_results: null
causal_intervention_results: null
candidate_delta:
  operation: add_boundary_supervision
  status: proposed
  required_evidence: matched_development_comparison
```

A teacher rationale is generated evidence until independently checked. A dataset delta may add, retract or relabel examples, refine a channel, or change a serialization. Preserve manifests, hashes, source lineage, qualification policy and checkpoints. Rollback restores a previous dataset/checkpoint reference; it does not erase experimental history. Keep the final test set sealed across development iterations.

## 14. Minimum conformance checklist

| Check | Expected behavior |
|---|---|
| C01 Valid path | Accepted by replay |
| C02 Missing edge | Rejected |
| C03 Failed guard | Rejected |
| C04 Exhausted resource | Rejected |
| C05 Exact budget | Accepted if guards pass |
| C06 Unreachable target | Explicit infeasibility |
| C07 Alternative path | Retained independently |
| C08 Resource-sensitive identity | Distinct occurrences retained |
| C09 Flat/structured trace parity | Same trace set |
| C10 Reverse prerequisites | Forward replay confirms sufficiency |
| C11 Split isolation | No graph-family leakage |
| C12 Token budget | Actual counts logged |
| C13 Counterexample control | Matched content |
| C14 Invalid teacher output | Not admitted as positive |
| C15 Held-out path | No exact training trace leakage |
| C16 Abstention | Separately scored |
| C17 Seed variation | Reported |
| C18 Probe control | Lexical and positional baselines |
| C19 Causal control | Matched unrelated intervention |
| C20 Rollback | Prior manifest restored with lineage |

C01–C09 are exercised in the symbolic reference code; C10 is partially exercised by the oracle examples. C11–C20 require additional dataset, training or lifecycle implementation and are not claimed passed.

## 15. Research hypotheses and relay

- H10A: ordered valid trace supervision improves held-out trace validity relative to matched answer/fact controls.
- H10B: diverse valid traces improve unseen-path success relative to redundant paraphrases.
- H10C: explicit channel organization yields independent gains over matched flat supervision.
- H10D: structured boundary and switching supervision improves repair and replanning over matched unstructured counterexamples.
- H10E: controlled training changes internal representations in ways that support causal tests of logical state and branch information.

Each hypothesis is weakened by a reproducible null effect under adequate power, or by an alternative explanation that accounts for the measured gain. No claim of universal CoT superiority is made. The symbolic fixture validates only a small experimental substrate; neural training, statistical inference, causal intervention, real-domain transfer and full SPEC-008 integration remain open.

The engineering relay is to implement the dataset generator and independent oracle first, then conduct matched small-model training, then internal causal analysis. This separates the cost of building an experimental instrument from the cost of testing the intelligence-development hypothesis.

**Research conclusion:** Learning a solution trajectory, learning a family of solution trajectories, and learning how to select and evolve that family are distinct experimental targets. TCI proposes to make these distinctions explicit and testable.
