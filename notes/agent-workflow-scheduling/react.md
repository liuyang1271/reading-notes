---
status: reviewed
topic: agent-workflow-scheduling
paper: ReAct
owners: ["@liuyang1271"]
affiliations: ["Princeton University", "Google Research"]
venue: "ICLR 2023"
year: "2023"
updated: 2026-12-01
---

# ReAct: Synergizing Reasoning and Acting in Language Models

**Paper:** [ReAct](https://arxiv.org/abs/2210.03629) (2022)  
**Authors:** Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao

## Background

Chain-of-thought prompting improves reasoning but remains a static, closed-book process: the model cannot inspect the environment or update its plan after receiving new information. Tool-use work adds actions, but often separates planning from execution. ReAct combines both, making the interaction between reasoning and observation the core control mechanism.

## Main Idea

ReAct prompts the model to alternate between verbal reasoning and task-specific actions. Each observation is appended to the context and used to revise the next thought and action, producing a loop rather than a fixed plan.

```text
Thought -> Action -> Observation -> Thought -> Action -> ...
```

The model acts as the controller. There is no explicit dependency graph or global schedule; the execution structure emerges step by step.

<div align="center">
  <img width="760" alt="Comparison of Standard, CoT, Act-only, and ReAct prompting" src="../../assets/agent-workflow-scheduling/react/figure-1.svg">
</div>

*Figure 1: Comparison of Standard, CoT, Act-only, and ReAct prompting. Source: [ReAct](https://arxiv.org/abs/2210.03629), Figure 1. License: CC BY 4.0.*

## Key Mechanisms

- **Interleaved reasoning and acting:** reasoning traces track progress and update plans, while actions query tools or environments.
- **Observation-driven correction:** tool outputs can change the next action, which helps with errors and partial observability.
- **Few-shot prompting:** the paper uses only one or two in-context examples in several decision-making tasks.

## Results

- ReAct improves over chain-of-thought baselines on HotpotQA and FEVER by interacting with a simple Wikipedia API.
- On ALFWorld and WebShop, it reports absolute success-rate gains of 34% and 10% over imitation and reinforcement-learning baselines.

## Limitations

- Execution is serial; every tool call waits for the previous observation.
- Context grows with each step, increasing token cost and latency.
- The serving layer has no global view of dependencies, remaining work, or parallel branches.
- Long trajectories can repeat actions or stop early.

## Relation to Other Work

ReAct is the baseline that later systems try to accelerate. LLMCompiler replaces the sequential loop with a query-time task DAG, while serving systems such as Autellix, Continuum, and ThunderAgent optimize the program-level resources that ReAct leaves invisible.

## References

- [ReAct](https://arxiv.org/abs/2210.03629)
