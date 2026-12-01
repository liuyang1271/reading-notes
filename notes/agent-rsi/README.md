---
title: "Agent RSI Reading List"
updated: 2026-12-01
maintainers: ["@liuyang1271"]
---

# Agent RSI Reading List

This page is the topic index for agent-rsi notes. A checked box means a detailed note is complete; unchecked papers are still queued.

**Timeline:** Harness^2 (2026) -> HASTE (2026) -> agent-evaluator / verifier-harness co-evolution (2026) -> general adversarial harness co-evolution (open)

## Reading List

### Harness-Level Recursive Self-Improvement

- [x] **Harness^2 (2026)** — [Harness^2](https://arxiv.org/abs/2610.14224) separates the execution harness from the improvement harness. Task-level recursion uses contrastive Propose-Probe-Compose to refine a harness without ground-truth verifiers, while harnessing-level recursion updates a reusable improvement library. [Detailed note](harness2.md).

- [ ] **Meta-Harness (2026)** — [Meta-Harness](https://arxiv.org/abs/2603.28052) is an outer-loop harness-code search system. An agentic proposer uses source code, scores, and execution traces from prior candidates; it is the main baseline Harness^2 improves on.

- [ ] **Self-Harness (2026)** — [Self-Harness](https://arxiv.org/abs/2606.09498) mines model-specific weaknesses from traces, proposes minimal harness edits, and accepts them only after regression testing. It is a clean non-adversarial harness-RSI baseline.

- [ ] **DarwinX (2026)** — [DarwinX](https://arxiv.org/abs/2608.07545) treats harness evolution as selection over a population with a preserve-and-extend contract, an archive for recombination, and benchmark-verifier fitness.

- [ ] **VERSE (2026)** — [VERSE](https://arxiv.org/abs/2610.02616) lets a harness optimizer improve its own prompts, tools, and procedures while using execution-based verification to test edits, replay failures, and track regressions.

### Adversarial and Co-Evolutionary Harnesses

- [x] **HASTE (2026)** — [HASTE](https://arxiv.org/abs/2610.02920) evolves a safety harness through an adversarial interplay between safety-specification generation and attack-case generation, using sparse threat evidence and judge feedback. [Detailed note](haste.md).

- [ ] **RQGM (2026)** — [The Red Queen Gödel Machine](https://arxiv.org/abs/2606.26294) co-evolves task agents and learned evaluators in a shared code workspace. Evaluators are replaced against a held-out ground-truth anchor, and dependent utility records are selectively erased when the utility changes.

- [ ] **UCoE (2026)** — [Verifier-Harness Co-Evolution](https://arxiv.org/abs/2610.17609) evolves an executable verifier program together with harness state while keeping model weights fixed. It selects verifiers by driving capacity on response contrasts with a known preferred side.

- [ ] **VbD (2026)** — [Verify by Doing](https://arxiv.org/abs/2611.15276) co-evolves Actor and Evaluator harnesses within a single task. The Evaluator actively inspects artifacts and environment state with tools, and its findings guide both output selection and updates to execution and verification procedures.

- [ ] **RuHarness (2026)** — [When the Critic Falls Behind](https://arxiv.org/abs/2610.36826) co-evolves a rubric frontier with the harness. It continually reprioritizes unresolved behavioral weaknesses and uses validation-gated harness updates to improve held-out generalization.

- [ ] **SafeCoEvo (2026)** — [SafeCoEvo](https://arxiv.org/abs/2609.36580) co-evolves a safety harness and a guard at test time. S-Harness externalizes recent experience into explicit safety knowledge, while GuardVPO internalizes longer-term experience into parametric risk judgment.

- [ ] **HarnessBank (2026)** — [HarnessBank](https://arxiv.org/abs/2607.13683) pairs a task agent with a separate evolver agent, maintains a gene bank of harnesses, and uses gated screening to filter candidates. It is useful as a gated-verification alternative to adversarial co-evolution.

### Surveys and System Studies

- [ ] **Harness Engineering (2026)** — [Harness Engineering](https://arxiv.org/abs/2609.00006) is a source-code anatomy of eleven production coding harnesses. It maps the runtime into seven subsystems and catalogs recurring design patterns across Claude Code, Codex CLI, Gemini CLI, OpenHands, and others.

- [ ] **Agent System and Harness Design Survey (2026)** — [From Question Answering to Task Completion](https://arxiv.org/abs/2606.20683) reviews LLM agents through a model-harness lens and decomposes the execution harness into observation, context, control, action, state, and verification responsibilities.

## Related Notes

- [Harness^2](harness2.md)
- [HASTE](haste.md)
