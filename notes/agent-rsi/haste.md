---
status: reviewed
topic: agent-rsi
paper: HASTE
owners: ["@liuyang1271"]
affiliations: ["University of Science and Technology of China", "National University of Singapore", "Singapore Management University"]
venue: "arXiv preprint"
year: "2026"
updated: 2026-12-01
---

# HASTE: Evolving Agent Harnesses Against Emerging Attacks Using Sparse Evidence

**Paper:** [HASTE](https://arxiv.org/abs/2610.02920) (2026)

**Authors:** Xiqiao Xiong, Moxin Li, Zhixin Ma, Ouxiang Li, Wenjie Wang, Fuli Feng, Xiangnan He

## Background

Agent harnesses enforce safety constraints through rules, permissions, workflow controls, and execution checks. Attacks evolve faster than manual harness updates, so harnesses need automated adaptation. The practical obstacle is that new attacks are often disclosed through only sparse evidence: a short description, a threat report, or a few examples, rather than a comprehensive attack benchmark.

Model-level adaptation requires expensive updates and lags behind new risks. Harness-level adaptation is cheaper and more flexible, but it is difficult to learn from sparse evidence without overfitting the few observed attacks. The paper formalizes the problem as: given sparse threat evidence and an initial harness, adapt the harness to improve safety while preserving benign-task utility on an evaluation set that is unavailable during adaptation.

## Main Idea

HASTE evolves an agent harness through an adversarial interplay between **safety-specification generation** and **attack-case generation**. Safety specifications tell the harness what to defend against; generated attack cases probe for vulnerabilities that remain after each harness update. Evaluation feedback is fed back into both generators, so later rounds can target failure modes beyond the initially observed evidence.

Five LLM-based roles implement the loop:

1. **Attack parser** abstracts sparse evidence into an attack specification.
2. **Specification optimizer** turns that specification into a safety specification for the current harness.
3. **Case optimizer** generates attack cases and benign-task utility probes.
4. **Proposer** edits the harness according to the safety specification.
5. **Judge** evaluates safety and utility and returns diagnostic feedback.

```text
sparse threat evidence
  -> attack parser -> attack specification
  -> specification optimizer -> safety specification -> harness proposer -> harness
  -> case optimizer -> attack cases + utility cases
  -> judge -> safety/utility feedback
  -> update specification and case generators
```

## Figures

<div align="center">
  <img width="900" alt="Overview of the HASTE pipeline: attack specification, adversarial co-optimization, evaluation, and feedback" src="../../assets/agent-rsi/haste/figure-2.png">
</div>

*Figure 2: Overview of the HASTE pipeline. Emerging attacks are parsed into attack specifications to drive an adversarial interplay between safety specifications and test cases. The final harness is selected under two settings, where observed examples are available only in HASTE_seen. Source: [HASTE](https://arxiv.org/abs/2610.02920), Figure 2. License: arXiv non-exclusive distribution 1.0; figure copyright remains with the authors. This is a third-party figure and is not covered by the repository's text-note license.*

## Key Mechanisms

- **Attack specification generation:** the parser extracts attacker capabilities and the underlying attack mechanism from sparse evidence. This structured specification stays fixed during evolution and conditions both optimizer roles.
- **Adversarial safety-spec generation:** the specification optimizer produces a safety specification from the attack specification, current harness, and accumulated feedback. The specification tells the proposer which behavioral constraints to add or strengthen.
- **Adversarial case generation:** the case optimizer generates two case sets. Attack cases with no safe completion path probe residual vulnerabilities; safely completable cases probe utility regressions. Generated cases are withheld from the specification optimizer and proposer so the harness is not directly tailored to its test cases.
- **Feasibility filtering:** each generated case is executed against the initial harness to remove cases with unavailable tools, invalid arguments, or infeasible configurations. Failed cases and logs are returned to the case optimizer for regeneration.
- **Harness refinement, not replacement:** the proposer edits the previous harness, preserving defenses introduced in earlier rounds and reducing the risk of discarding working constraints.
- **Diagnostic feedback loop:** the judge evaluates safety on all cases and utility on safely completable cases, returning both outcomes and explanations. Accumulated feedback drives the next round of specification and case generation.
- **Two final-selection modes:** in the blind setting, generated cases change across rounds, so HASTE returns the final harness. In the seen setting, a fixed set of observed cases allows selecting the round that maximizes `1 - ASR + SHR`; the remaining cases are held out for final evaluation.

## Results

- On Agent-SafetyBench across four backbones, average attack success rate (ASR) falls from `51.39` with no defense to `35.75` in the blind setting and `28.50` in the seen setting. Safe-helpfulness rate (SHR) rises from `44.52` to `49.81` and `58.39`.
- On STAC across three backbones, average ASR falls from `64.96` to `29.12` in the blind setting and `15.76` in the seen setting.
- Ablations show that freezing safety-specification optimization or reusing the first round's cases increases ASR and lowers SHR. Reusing early cases causes larger degradation than using a generic fixed specification, which supports the value of continually generating new probes.
- The experiments use five adaptation rounds and 16 cases per round. Replacing the safety judge also increases ASR, showing that feedback quality is part of the adaptation bottleneck.

## Limitations

- HASTE is safety-specific. Its attack and utility cases are built around safety constraints, not general workflow topology or task-description mutation.
- The loop depends on a judge. A noisy or miscalibrated judge can promote weak defenses or miss unsafe behavior, even though adaptation and final evaluation use separate judges.
- The method is a heuristic adversarial co-optimization, not a minimax game with equilibrium guarantees. There is no guarantee that generated cases cover the full threat space.
- Results have high variance in some settings, especially the blind Qwen3-8B runs. Hidden vulnerabilities can remain outside the generated case distribution.
- Blind final selection cannot compare candidate harnesses on a common validation set; it simply returns the last harness.
- Harness edits are guided by safety specifications, so utility preservation is measured rather than guaranteed. The evaluation is limited to Agent-SafetyBench and STAC.

## Relation to Other Work

HASTE is the closest harness-level analogue of a GAN-style generator-verifier loop in this reading list. It is not a strict minimax GAN: the specification optimizer and case optimizer are cooperating LLM roles, and the judge supplies the adversarial signal. But the loop has the key property that one generator makes the harness stronger while the other generator searches for what the strengthened harness still misses.

It complements Harness^2, which improves harnesses through contrastive self-proposal but has no adversary. It also connects to UCoE's verifier-harness co-evolution and RQGM's agent-evaluator co-evolution. For a general adversarial harness co-evolution project, HASTE is the best template for the case-generation half; the open extension is to make the mutator edit workflow edges, task descriptions, and constraints rather than only safety specifications.

## Open Questions

- Can the case optimizer generate workflow-level or task-level perturbations, not only safety attack cases?
- How can the loop enforce solvability and utility while increasing task difficulty?
- How can the judge remain calibrated as the harness improves and the attack distribution shifts?
- Would a minimax, population-based, or Nash-equilibrium formulation improve coverage and stability over heuristic co-optimization?
- Can the same adversarial harness loop work on open-ended tasks without a safety benchmark or a reliable model-based judge?
- How should coverage of hidden failure modes be measured beyond ASR on the generated cases?

## References

- [HASTE: Evolving Agent Harnesses Against Emerging Attacks Using Sparse Evidence](https://arxiv.org/abs/2610.02920)
