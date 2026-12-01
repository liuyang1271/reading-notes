---
status: reviewed
topic: agent-workflow-scheduling
paper: LLMCompiler
owners: ["@liuyang1271"]
affiliations: ["UC Berkeley", "ICSI", "LBNL"]
venue: "ICML 2024"
year: "2024"
updated: 2026-12-01
---

# An LLM Compiler for Parallel Function Calling

**Paper:** [LLMCompiler](https://arxiv.org/abs/2312.04511) (2023; ICML 2024)  
**Authors:** Sehoon Kim, Suhong Moon, Ryan Tabrizi, Nicholas Lee, Michael W. Mahoney, Kurt Keutzer, Amir Gholami

## Background

ReAct-style function calling is sequential: the model calls one tool, observes the result, and then decides the next action. This is flexible but expensive when a task contains independent tool calls or a long dependency chain. LLMCompiler treats function calling as a compilation problem, separating planning from execution.

## Main Idea

LLMCompiler asks an LLM Planner to decompose a request into tasks with explicit dependencies, forming a DAG. A Task Fetching Unit dispatches tasks whose dependencies are satisfied, and an Executor runs independent tasks in parallel. The graph is static per request: it is generated once and can be regenerated when the execution flow cannot be determined in advance.

<div align="center">
  <img width="860" alt="LLMCompiler compared with ReAct on a parallel function-calling task" src="../../assets/agent-workflow-scheduling/llmcompiler/figure-1.png">
</div>

*Figure 1: Runtime dynamics of LLMCompiler compared with ReAct. Source: [LLMCompiler](https://arxiv.org/abs/2312.04511), Figure 1. License: arXiv non-exclusive distribution.*

## Key Mechanisms

- **Function Calling Planner:** emits tasks, arguments, and dependencies with placeholders such as `$1` and `$2`.
- **Task Fetching Unit:** replaces placeholders with completed outputs and dispatches ready tasks.
- **Executor:** runs independent tasks concurrently and forwards observations to dependent tasks.
- **Streamed planner:** starts dispatching as the planner emits tasks instead of waiting for the full plan.
- **Dynamic replanning:** sends intermediate results back to the planner for tasks with unpredictable branches.

<div align="center">
  <img width="860" alt="LLMCompiler planner, task fetching unit, and executor architecture" src="../../assets/agent-workflow-scheduling/llmcompiler/figure-2.png">
</div>

*Figure 2: LLMCompiler architecture with the Function Calling Planner, Task Fetching Unit, and Executor. Source: [LLMCompiler](https://arxiv.org/abs/2312.04511), Figure 2. License: arXiv non-exclusive distribution.*

## Results

- Up to 3.7x lower latency and 6.7x lower cost than ReAct.
- About 9% higher accuracy in the reported benchmarks.
- Up to 1.35x lower latency than the parallel function-calling feature available at the time.

## Limitations

- Planning adds overhead, especially when tool calls are short or the task has little parallelism.
- The plan can be wrong or brittle when tool behavior changes.
- The graph is a front-end artifact; it does not by itself manage GPU scheduling or KV cache.
- Stragglers and poor planner output can reduce the expected parallel speedup.

## Relation to Other Work

LLMCompiler is a query-level static DAG. Parrot and Halo move similar graph abstractions into serving and batch optimization, while Autellix and Nalar deal with graphs that are not fully known before execution.

## References

- [LLMCompiler](https://arxiv.org/abs/2312.04511)
