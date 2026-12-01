---
status: reviewed
topic: agent-rsi
paper: Harness^2
owners: ["@liuyang1271"]
affiliations: ["Northwestern University", "Google Cloud AI Research"]
venue: "arXiv preprint"
year: "2026"
updated: 2026-12-01
---

# Harness^2: Recursive Agent Harnessing for an Open World

**Paper:** [Harness^2](https://arxiv.org/abs/2610.14224) (2026)

**Authors:** Ruiyao Xu, Yanfei Chen, Zhongying CuiZhu, Bhavana Dalvi Mishra, Yifei Ming, Han Yu, Rujun Han, Chen-Yu Lee, Tomas Pfister

## Background

An LLM agent's capability depends on both the model and its execution harness: the prompts, memory, skills, tools, and orchestration that shape how the model observes, plans, and acts. Recursive self-improvement can evolve this harness, but open-world deployment exposes two problems. First, new tasks have no ground-truth verifier, so online harness edits cannot be selected by correctness alone. Second, harness improvements are often task-specific and do not transfer to later tasks.

Prior harness RSI methods usually optimize a candidate harness against fixed training tasks, unit tests, or validation feedback before deployment. A static harness selected this way generalizes poorly to evolving open-world tasks. Harness^2 instead treats harness improvement itself as a continual, two-level process.

## Main Idea

Harness^2 separates the **execution harness** being improved from the **improvement harness** that decides how to improve it. Task-level recursion refines the current task's execution harness using a contrastive Propose-Probe-Compose step. Harnessing-level recursion extracts reusable experience from that refinement and updates the improvement harness for future tasks. The model and environment remain unchanged.

The key design choice is that feedback comes from **behavioral contrasts**, not from a ground-truth verifier. A candidate harness is judged by how its trajectory and deliverable differ from a reference execution on the same task, not by whether the task is objectively solved.

```text
task t
  -> reference execution
  -> propose invariant + domain-specific harness candidates
  -> probe candidates on the same task
  -> compose a successor harness
  -> execute successor
  -> reflect on the improvement record
  -> update improvement harness / library
  -> task t+1
```

## Figures

<div align="center">
  <img width="900" alt="Harness^2 task-level and harnessing-level recursion pipeline" src="../../assets/agent-rsi/harness2/figure-3.png">
</div>

*Figure 3: The Harness^2 pipeline. Task-level recursion proposes invariant and domain-specific harness edits, probes their effects, and composes a successor execution harness. After each task, harnessing-level recursion updates the improvement harness with reusable harnesses and lessons from the refinement process. Source: [Harness^2](https://arxiv.org/abs/2610.14224), Figure 3. License: CC BY 4.0. This is a third-party figure and is not covered by the repository's text-note license.*

## Key Mechanisms

- **Reference execution and scoped proposals:** run the current harness once, then propose two candidates. The invariant candidate targets cross-domain agent deficiencies such as planning, tool use, context management, or delegation; the domain-specific candidate targets knowledge, procedures, and constraints of the current environment. Candidates are executable harness edits, not free-form advice.
- **Probe under matched conditions:** execute each candidate on the same task with the same model and environment. Compare its trajectory and deliverable against the reference to see whether the targeted deficiency improved, stayed unchanged, or regressed.
- **Selective composition:** compose a successor by merging supported edits, revising conflicting edits, adopting one candidate, or preserving the current harness. Each decision is tied to an observed behavioral contrast, and the composed harness is executed before being recorded.
- **Parallel recursion:** with budget `k`, collect `k` reference executions, propose `k` invariant and `k` domain-specific candidates, and run `k` independent composition sessions over the shared candidate pool. This increases search width.
- **Sequential recursion:** chain `k` contrastive steps, carrying the refined harness and accumulated execution history into each later step. This increases search depth.
- **Final selection:** for `k > 1`, an agentic selector compares anonymized deliverables against the task request and source materials. It cannot see which harness produced which output and cannot synthesize a new response, so selection is not verification of optimality.
- **Harnessing-level update:** after the task, reflect on the full improvement record, retain the adopted harness and supported lessons in a library, and update the improvement harness. Each library entry pairs an executable harness with an `EXPERIENCE.md` describing the applicable situation, lesson, and supporting evidence.

## Results

- A single step improves GLM-5 and Gemini 3.5 Flash over their base harnesses by up to `11.5` points on WorkBuddy-Bench, `4.5` points on JobBench, and `11.8` percentage points on LAB.
- With parallel recursion at `k=5`, WorkBuddy code rises from `76.5` to `80.8`, and WorkBuddy office rises from `79.5` to `83.4`.
- Both parallel and sequential recursion improve monotonically as the task-level budget grows from `1` to `5`; at `k=2`, both forms already outperform every plotted baseline at `k=5` on the two WorkBuddy domains.
- Weaker executors benefit more on WorkBuddy-Bench and LAB. Gains are not uniform: some JobBench step counts and LAB partial-pass results regress, and recursion does not close every gap between initial harnesses.

## Limitations

- Behavioral contrast is not correctness. Execution stochasticity and shared model biases can make a candidate look better without solving the task.
- The selector only chooses among existing deliverables; it cannot synthesize a new response or establish that the adopted harness is optimal.
- The method requires editable harness components, repeatable environments, and matched model/environment runs for probing. It is not directly applicable to black-box harnesses.
- Multiple proposals, probes, compositions, and selections increase inference cost and latency; parallel recursion helps concurrency but does not remove rollout cost.
- The improvement library can drift or overfit to the task stream. Lessons are retained only when supported by execution contrasts, but those contrasts are still proxy evidence.
- There is no explicit adversarial challenger or difficulty generator, so failure modes that the proposer never imagines may remain undiscovered.

## Relation to Other Work

Harness^2 is the harness-level RSI baseline for this topic. It is closer to Meta-Harness and Self-Harness than to model-training frameworks such as MetaAgent-X: it searches and edits runtime code/state while keeping model weights fixed.

It also defines the gap that adversarial harness work tries to fill. HASTE adds an explicit attack-case generator; UCoE co-evolves an executable verifier with the harness state; RQGM co-evolves evaluators under non-stationary utilities; VbD co-evolves actor and evaluator harnesses inside a task. Harness^2 shows what contrastive self-proposal can achieve before an adversary is introduced.

## Open Questions

- Can a separate challenger generate probes and response contrasts instead of having the same agent propose both candidates?
- How can the improvement library be validated across tasks without accumulating misleading lessons?
- Should task-level and harnessing-level recursion co-evolve, rather than updating the improvement harness only after each task?
- Can contrastive probing be combined with executable verifiers or dynamic rubrics to reduce false positives?
- What is the latency-quality frontier when `k` and the number of composition sessions grow?

## References

- [Harness^2: Recursive Agent Harnessing for an Open World](https://arxiv.org/abs/2610.14224)
