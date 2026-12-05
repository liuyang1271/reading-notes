---
title: "Agent Workflow Scheduling Reading List"
updated: 2026-12-04
maintainers: ["@liuyang1271"]
---

# Agent Workflow Scheduling Reading List

This page is the topic index for agent-workflow-scheduling notes. A checked box means a detailed note is complete; unchecked papers are still queued.

The topic focuses on how agent workflows expose dependency, dataflow, and resource structure to the runtime, and how the system co-schedules CPU-side tools, GPU inference, KV cache, memory, and tool waits across those workflows.

**Timeline:** ReAct (2022) -> LLMCompiler (2023) -> Parrot (2024) -> Halo / Autellix / Continuum (2025) -> ThunderAgent / Nalar / TraceCompiler (2026)

## Reading List

- [x] **ReAct (2022)** — [ReAct](https://arxiv.org/abs/2210.03629) replaces a static chain of thought with an observation-driven loop of reasoning and tool actions. It is flexible under partial observability, but execution is serial and exposes no dependency graph to the scheduling layer. [Detailed note](react.md).

- [x] **LLMCompiler (2023; ICML 2024)** — [LLMCompiler](https://arxiv.org/abs/2312.04511) compiles each request into a task DAG, dispatches ready tasks in parallel, and feeds results to dependent tasks. The graph is static per request but can be regenerated when execution flow is unpredictable. It exposes workflow-level parallelism to a runtime scheduler. [Detailed note](llmcompiler.md).

- [ ] **Parrot (2024)** — [Parrot](https://arxiv.org/abs/2405.19888) exposes application dataflow to the runtime layer through Semantic Variables. It uses a session-level DAG for dependency-aware execution, reverse-topological priority propagation, and prefix sharing.

- [ ] **Halo (2025)** — [Halo](https://arxiv.org/abs/2509.02121) treats structured agent workflows as static query-plan DAGs. It consolidates batch queries, schedules topological cuts, and places LLM/tool nodes across heterogeneous GPU and CPU resources.

- [x] **Autellix (2025)** — [Autellix](https://arxiv.org/abs/2502.13965) makes the agent program the scheduling unit. A process table tracks program-level attained service and waiting time; PLAS and ATLAS place calls into MLFQ-like queues according to program progress or critical-path service instead of call arrival or call-level history. This removes the program-level head-of-line blocking that persists under FCFS and MLFQ. [Detailed note](autellix.md).

- [ ] **Continuum (2025)** — [Continuum](https://arxiv.org/abs/2511.02230) targets the pause between an LLM call and a tool return. It pins KV cache with a time-to-live value and combines this with program-level FCFS to preserve multi-turn continuity.

- [x] **ThunderAgent (2026)** — [ThunderAgent](https://arxiv.org/abs/2602.13692) treats the whole workflow as a program-level resource state machine. It coordinates KV cache, cross-node memory, and tool environments, with pause/restore and shortest-context eviction. [Detailed note](thunderagent.md).

- [x] **Nalar (2026)** — [Nalar](https://arxiv.org/abs/2601.05109) reconstructs an execution graph at runtime from auto-generated stubs and semantic futures that carry producer-consumer metadata. Component-level controllers handle latency-sensitive events while a global controller periodically revisits routing, priority, resource allocation, migration, and KV placement. Its KV policy offloads only when expected idle time exceeds transfer cost and prefetches before dependencies resolve. [Detailed note](nalar.md).

- [ ] **TraceCompiler (2026)** — [TraceCompiler](https://arxiv.org/abs/2608.02680) mines recurring agent traces and compiles them into mostly deterministic workflows. It admits dependencies only when value provenance is unique and keeps ambiguous relations out of the execution order.

## Related Notes

- [ReAct](react.md)
- [LLMCompiler](llmcompiler.md)
- [Autellix](autellix.md)
- [ThunderAgent](thunderagent.md)
- [Nalar](nalar.md)
