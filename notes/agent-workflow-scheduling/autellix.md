---
status: reviewed
topic: agent-workflow-scheduling
paper: Autellix
owners: ["@liuyang1271"]
affiliations: ["UC Berkeley", "Google DeepMind", "Shanghai Jiao Tong University"]
venue: "arXiv preprint"
year: "2025"
updated: 2026-12-04
---

# Autellix: An Efficient Serving Engine for LLM Agents as General Programs

**Paper:** [Autellix](https://arxiv.org/abs/2502.13965) (2025)

**Authors:** Michael Luo, Xiaoxiang Shi, Colin Cai, Tianjun Zhang, Justin Wong, Yichuan Wang, Chi Wang, Yanping Huang, Zhifeng Chen, Joseph E. Gonzalez, Ion Stoica

## Background

LLM applications are moving from single-turn chatbots to agentic programs: dynamic, often multi-threaded workflows that combine many LLM calls with tool calls, code execution, and human input. The execution graph of such a program usually emerges at runtime, so the serving layer cannot assume that it knows the full DAG in advance.

Existing LLM serving engines optimize individual requests. vLLM, for example, uses FCFS by default, while preemptive baselines such as MLFQ still schedule at the granularity of an LLM call. Neither policy uses program-level state, so a long call can block short calls (call-level head-of-line blocking), and a long program can repeatedly block shorter programs with its later calls (program-level head-of-line blocking). Autellix addresses both by making the program, rather than the individual LLM call, the first-class scheduling entity.

## Main Idea

Autellix keeps a stateful session per program and records program-level progress in a global process table. Each LLM call carries its session, program, and thread IDs, allowing the scheduler to assign priorities from what the program has already consumed rather than from call arrival order or call-level history alone.

For single-threaded programs, Program-Level Attained Service (PLAS) prioritizes calls by the total runtime of the program's previously completed calls. For multi-threaded programs, Adaptive Thread-Level Attained Service (ATLAS) uses the longest observed critical path of the program instead. Both policies are non-clairvoyant: they need no prior knowledge of the program's DAG or total runtime.

## How the Algorithm Differs from FCFS and MLFQ

| Policy | Scheduling unit and priority source | Preemption | Main remaining problem |
| --- | --- | --- | --- |
| FCFS | Each LLM call, ordered by arrival; no program state | No | A long call at the head blocks every later call, so long programs delay short ones |
| MLFQ | Each LLM call; new calls enter the highest-priority queue, are demoted after a quantum, and may be promoted after waiting | Yes | A long program's later calls re-enter at the top and repeatedly preempt short programs, so program-level blocking remains |
| PLAS / ATLAS (Autellix) | The whole program; calls inherit the program's attained service or critical-path progress and are placed into corresponding priority queues | Yes, with program-level anti-starvation | Needs good queue boundaries and starvation tuning; still relies on runtime estimates rather than a known DAG |

The key difference is where the priority comes from. FCFS uses arrival order only, and MLFQ uses call-level recency and quantum history. Autellix keeps the MLFQ-style mechanism of discrete queues, time quanta, demotion, and preemption, but changes the priority source to program-level attained service. A call from a program that has already consumed a lot of service starts in a lower-priority queue, even if it has just arrived. Large priority values mean lower priority, so programs that have received less service, typically shorter ones, run earlier.

PLAS assigns a call `c_j` the sum of runtimes of all previously completed calls in the same program. ATLAS generalizes this to a DAG by estimating a critical-path priority from the call's parents, then keeping a single scalar per program: the longest observed critical path. Active calls inherit that scalar, and a completing call updates it only if its own path is longer. This groups parallel calls from the same program instead of letting a short straggler thread jump ahead and delay the program's completion.

Autellix also changes anti-starvation. Instead of promoting solely because an individual call has waited, it compares program-level waiting time plus call waiting time against program-level service time plus call service time. If the ratio exceeds a threshold, the call is promoted. After promotion, only the call's own wait and service counters are reset, which makes it likely that sibling threads are promoted together. This is why Autellix can reduce program-level head-of-line blocking while still bounding starvation.

## Figures

<div align="center">
  <img width="900" alt="Gantt charts comparing FCFS, MLFQ, and PLAS on four programs" src="../../assets/agent-workflow-scheduling/autellix/figure-2.png">
</div>

*Figure 2: (a) Four programs arrive at t=0 with different LLM-call counts and decode lengths. (b) FCFS suffers call-level head-of-line blocking, (c) MLFQ reduces call-level blocking but still incurs program-level blocking, and (d) PLAS uses program-level attained service to reduce total waiting time from 18 to 12 units. Source: [Autellix](https://arxiv.org/abs/2502.13965), Figure 2. License: CC BY 4.0; this third-party figure is not covered by the repository's CC BY 4.0 license.*

The example uses a maximum batch size of 2 and two long programs (A, B) plus two short programs (C, D). Under FCFS, A1 and B1 occupy the batch while C1 and D1 wait behind them. Under MLFQ, preemption lets C and D start earlier, but A2-A4 and B2-B3 are new calls that re-enter the highest-priority queue and delay D again. Under PLAS, A and B have already accumulated service, so their later calls are demoted and C and D can finish sooner. The reported total waiting time is 18 units for both FCFS and MLFQ, versus 12 units for PLAS.

## Key Mechanisms

- **Stateful program tracking:** the frontend opens a session per program and annotates every LLM call with session, program, and thread IDs. The process table stores total service time, active-thread metadata, waiting time, and recent arrival/completion timestamps.
- **Program-level priority:** PLAS uses cumulative completed-call runtime; ATLAS uses the longest observed critical path. Both feed a small number of priority queues rather than a continuous priority, avoiding excessive preemption and KV-cache swapping.
- **Preemption with program-aware anti-starvation:** calls are demoted after their quantum and promoted when the program-level wait-to-service ratio exceeds a threshold, which protects fairness without reverting to call-level MLFQ behavior.
- **Scheduling overhead control:** the scheduler runs once every N decoding steps instead of every step, and a batched GPU-CPU swap kernel gathers KV blocks into one contiguous transfer rather than issuing many small asynchronous copies.
- **Data-locality-aware load balancing:** requests at or below 2048 tokens go to the least-loaded engine; longer requests are pinned to the engine already serving their program so that prefix-cache reuse is preserved.

## Results

- The paper reports 4-15x higher program throughput at the same latency compared with vLLM; the evaluation uses LLaMA-3.1-8B, LLaMA-3.1-70B, and Falcon-180B on 1, 4, and 8 A100-80GB GPUs, respectively.
- On a single engine, Autellix reaches up to 8x the throughput of vLLM, 2x that of vLLM-opt, and 1.5x that of MLFQ for single-threaded workloads. On the multi-threaded LATS workload, the corresponding gains are up to 5x, 2x, and 2.5x.
- On mixed workloads, it reaches up to 15x the throughput of vLLM, 4x that of vLLM-opt, and 5.5x that of MLFQ.
- It keeps lower P95/P99 latency than MLFQ and vLLM-opt in 7 of 8 reported scenarios and improves tail-throughput by up to 1.7x.
- In offline batch inference, average makespan falls by 10-40%. The paper also reports up to 18x fewer swaps, 3-7x lower swap time, and 1.3x higher throughput from the batched swap kernel versus vLLM's implementation.

## Limitations

- Autellix is non-clairvoyant and deliberately avoids assuming a known execution graph. This limits compiler-style optimizations such as branch prediction or speculative execution of future calls.
- Preemption and queue management add scheduling and KV-swap overhead compared with naive FCFS, even though the paper reports lower overhead than MLFQ.
- The anti-starvation threshold and queue boundaries trade average latency against fairness and tail latency, so they need tuning for different workloads.
- The load balancer uses a simple 2048-token threshold and program pinning; other data-locality patterns or multi-tenant interference may require a richer policy.
- The prototype frontend assumes cooperative programs and does not protect against modification of the client library.

## Relation to Other Work

Autellix sits between request-level serving systems and full workflow-aware runtimes. ReAct and LLMCompiler expose or construct workflow structure before or during execution, while Autellix schedules the resulting LLM calls using program-level progress. Nalar reconstructs a richer runtime graph and manages routing, capacity, and KV placement; Autellix uses a lighter process table plus PLAS/ATLAS and a locality-aware load balancer. ThunderAgent treats the workflow as a resource state machine for KV, memory, and tool environments, whereas Autellix concentrates on call scheduling and engine selection. Continuum also uses program-level FCFS around tool waits, but Autellix replaces FCFS with attained-service priorities.

## Open Questions

- Can program-level attained service be combined with explicit dependency or tool-wait information without giving up non-clairvoyance?
- How sensitive are PLAS and ATLAS to queue boundaries, the anti-starvation threshold, and multi-step scheduling intervals across workloads?
- Can a learned or adaptive policy improve tail latency without starving long programs?
- How should the scheduler coordinate with KV-cache retention and tool execution when programs pause for long external interrupts?

## References

- [Autellix](https://arxiv.org/abs/2502.13965)
