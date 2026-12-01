---
status: reviewed
topic: agent-workflow-scheduling
paper: ThunderAgent
owners: ["@liuyang1271"]
affiliations: ["Georgia Institute of Technology", "Individual Researcher", "University of Illinois Urbana-Champaign", "Carnegie Mellon University", "Together AI"]
venue: "arXiv preprint"
year: "2026"
updated: 2026-12-01
---

# ThunderAgent: A Simple, Fast and Program-Aware Agentic Inference System

**Paper:** [ThunderAgent](https://arxiv.org/abs/2602.13692) (2026)  
**Authors:** Hao Kang, Ziyang Li, Weili Xu, Xinyu Yang, Yinfang Chen, Junxiong Wang, Beidi Chen, Tushar Krishna, Chenfeng Xu, Simran Arora

## Background

Agentic inference is often assembled from an LLM serving engine and a separate tool orchestrator. Both optimize individual requests rather than the whole workflow, which creates three problems: KV cache is evicted during tool waits, memory becomes imbalanced across data-parallel nodes, and tool environments leak or take too long to prepare.

## Main Idea

ThunderAgent represents each workflow as a program with context size, tool environments, placement, execution phase, and scheduling status. It uses this program-level view to coordinate KV cache, node placement, and tool resources across the entire workflow.

<div align="center">
  <img width="900" alt="ThunderAgent scheduling states and memory management overview" src="../../assets/agent-workflow-scheduling/thunderagent/figure-3.png">
</div>

*Figure 3: ThunderAgent scheduling-state transitions, global waiting queue, and memory management. Source: [ThunderAgent](https://arxiv.org/abs/2602.13692), Figure 3. License: CC BY 4.0.*

## Key Mechanisms

- **Program-aware waiting queue:** pauses programs when memory pressure is high and restores them when capacity returns.
- **KV thrashing control:** uses periodic memory checks and evicts programs with the shortest context first.
- **Time decay for acting programs:** progressively lowers the effective memory priority of programs that have been waiting on tools for a long time.
- **Global queue across nodes:** allows paused programs to resume on any node with available capacity instead of forcing them back to their original node.
- **Tool lifecycle management:** reclaims sandboxes and ports when a program terminates and prepares environments asynchronously while LLM reasoning continues.

## Results

- 1.5x-3.6x higher serving throughput.
- 1.8x-3.9x higher RL-rollout throughput.
- Up to 4.2x disk-memory savings through tool resource management.
- Near-100% KV hit rate on workloads with predictable tool execution; it trades some hit rate for better GPU utilization when tool times are random.

## Limitations

- ThunderAgent is not a DAG topology scheduler; it is a program-level resource state machine.
- It focuses on throughput and resource efficiency rather than planning or correctness.
- Its time-decay policy is designed around tool-wait behavior and may need tuning for other pause patterns.

## Relation to Other Work

ThunderAgent complements graph-aware schedulers. Autellix and Nalar decide which program or call should run next; ThunderAgent manages the KV and tool resources those programs consume. Continuum also targets tool-wait cache retention, but uses a KV TTL instead of a global program resource state machine.

## References

- [ThunderAgent](https://arxiv.org/abs/2602.13692)
