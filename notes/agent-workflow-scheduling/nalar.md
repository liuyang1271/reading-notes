---
status: reviewed
topic: agent-workflow-scheduling
paper: Nalar
owners: ["@liuyang1271"]
affiliations: ["University of Texas at Austin", "Cisco Research"]
venue: "arXiv preprint"
year: "2026"
updated: 2026-12-02
---

# Nalar: Workflow-Aware Management of Agentic Applications

**Paper:** [Nalar](https://arxiv.org/abs/2601.05109) (2026)

**Authors:** Saurabh Agarwal, Marco Laju, Donghyun Son, Nitin Kedia, Myungjin Lee, Jayanth Srinivasa, Aditya Akella

## Background

Agentic applications compose LLM agents, tools, and external services, but their execution graph often emerges at runtime through branching, fan-out, retries, and model-driven decisions. Existing systems either simplify workflow specification, such as CrewAI and AutoGen, or optimize static graphs and request-scoped LLM inference, such as LangGraph, Parrot, Ayo, Autellix, and KVFlow. They do not jointly expose dynamic dependencies, heterogeneous tool execution, and long-lived KV cache state to the serving layer. The result is implicit parallelism that the runtime cannot see, head-of-line blocking across components with highly variable execution times, and KV cache left pinned in GPU memory while a workflow waits on a tool.

<div align="center">
  <img width="860" alt="OpenSWE workflow with program manager, software developer, and testing agents" src="../../assets/agent-workflow-scheduling/nalar/figure-1.png">
</div>

*Figure 1: An example agentic application: OpenSWE (LangChain, 2025) workflow for software development. Source: [Nalar](https://arxiv.org/abs/2601.05109), Figure 1. License: arXiv non-exclusive distribution; this third-party figure is outside the repository's CC BY 4.0 license.*

## Main Idea

Nalar keeps ordinary Python as the programming interface while separating workflow specification from execution. An AST-based stub generator intercepts cross-component calls and returns semantic futures that carry the creator, session, arguments, dependencies, consumers, executor, and readiness metadata. A two-level control plane uses this live workflow graph plus cluster telemetry to revise routing, priority, resource allocation, migration, and KV placement as execution unfolds. KV cache is treated as a first-class runtime object, so its placement and lifetime follow workflow progress rather than only per-request LRU behavior.

## Key Mechanisms

- **Stub-generated semantic futures:** generated client stubs preserve the original Python import path and call syntax, but each cross-component invocation returns a future instead of executing locally. The runtime fills in dependencies, consumers, readiness, and placement as execution proceeds, exposing parallelism that was implicit in the program.
- **Two-level control plane:** component-level controllers record lifecycle, queue, and resource telemetry and enforce fast local actions; the global controller periodically recomputes cluster-wide policy. A node-local store, implemented with Redis, decouples the two levels and keeps global control off the critical path.
- **Late-binding placement and dynamic capacity:** a queued stateless future migrates only when the queue imbalance exceeds 20% and the expected queueing-delay reduction exceeds the migration cost. Stateful sessions remain pinned for consistency. Separately, Nalar compares each component's workflow-normalized capacity, `mu_c / V_c`, and reallocates replicas only for a persistent bottleneck that lasts four control intervals.
- **Workflow-progress prioritization:** requests with more completed invocations in their session run first, which favors in-progress workflows and cyclic retries over newly arrived work. Ties use arrival order, and Nalar can additionally prefer a request whose KV cache is already resident at the target worker.
- **Workflow-aware KV cache:** each cache is associated with its originating session and future. Nalar extends vLLM with block-level interfaces for cache inspection, migration, offloading, prefetching, and invalidation, and transfers cache blocks incrementally to host memory.
- **Dependency-aware restoration and reclamation:** Nalar estimates the remaining time of unresolved dependencies from historical averages for the corresponding components. When that time falls below the cache restoration time, it prefetches asynchronously so restoration overlaps with the remaining dependency execution. When a session completes, the global controller invalidates its cache rather than waiting for memory pressure to trigger LRU eviction.

> "It offloads a KV cache only when the estimated time until reuse exceeds the combined cost of offloading and restoring it."
>
> — Nalar, Section 5.2, *Workflow-Aware KV-Cache Management*

## Results

- Across three agentic workloads, Nalar reduces tail latency by 34-74% and achieves up to 3.38x speedup.
- On the Financial Analyst workflow, it reduces average latency by up to 35% and P95-P99 latency by 34-74%. At 8 RPS, P99 latency falls from over 3,000 s to about 800 s, a 3.75x improvement; CrewAI fails on LLM-call timeouts.
- On the router-based workflow, branch load skew exceeds 90%. Nalar reduces average latency by up to 3.38x and keeps average latency below 50 s at 80 RPS, while AutoGen and Ayo fail to sustain 70 and 80 RPS.
- On the dynamic software-engineering workflow, Nalar improves end-to-end latency by up to 2.9x; baselines show up to 2.1x greater load imbalance.
- In the cyclic software-engineering ablation, disabling late-binding load balancing, dynamic resource allocation, request prioritization, or KV-cache management increases latency by 30.5%, 80.2%, 51.3%, and 83.2%, respectively.
- End-to-end experiments use 2 nodes with 4 NVIDIA A100 80GB GPUs each, 256GB DRAM, and a 100Gbps link, serving workflow-specific fine-tuned LLaMA-3-8B models. The control plane adds 5.4 ms average and 6.9 ms maximum overhead; at scale it handles 262,144 active futures, with global state aggregation under 20 ms and policy evaluation around 60 ms.

## Limitations

- The remaining-time estimator is intentionally simple: it uses the historical average for futures executed by each component rather than request-aware or learned prediction.
- The stub generator requires statically identifiable interfaces. It cannot export methods created through runtime reflection or monkey-patching, and it does not support native OS-level process forking.
- Stateful sessions stay bound to their assigned instance. If that instance fails, the session must wait for recovery or fail, and pending invocations are not transparently recovered.
- Large-scale control experiments beyond the available GPUs use CPU-based emulation with offline LLM profiles rather than full GPU serving.
- The evaluation uses workflow-specific fine-tuned models, so the reported gains may not transfer unchanged to general-purpose models or unseen workflow structures.

## Relation to Other Work

LLMCompiler, Parrot, and Halo expose a workflow graph to the runtime, but Nalar does not require that graph to be specified or compiled in advance; it recovers dependencies from ordinary Python through stubs and semantic futures. Autellix schedules at the agent-program level, while Nalar adds heterogeneous tool components, cluster-wide resource control, and workflow-aware KV state. ThunderAgent also uses a program-level view, but focuses on a resource state machine for KV, memory, and tool environments; Nalar exposes a more general control interface for routing, capacity, priority, migration, and cache management. Continuum retains KV with a time-to-live policy, whereas Nalar compares estimated idle time with transfer cost and prefetches from dependency progress.

## Open Questions

- How much would request-aware remaining-time prediction improve the offload and prefetch decisions, and what telemetry would it require?
- Could progress-based prioritization starve newly arrived workflows under sustained load, and how should fairness or SLO constraints be added?
- Can Nalar's runtime graph recovery be combined with static compilation so predictable paths use compiler optimizations while dynamic paths fall back to futures?
- How do KV migration and prefetch behave under cross-node bandwidth contention or multi-tenant interference?

## References

- [Nalar](https://arxiv.org/abs/2601.05109)
