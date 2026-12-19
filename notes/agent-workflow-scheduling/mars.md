---
status: reviewed
topic: agent-workflow-scheduling
paper: MARS
owners: ["@liuyang1271"]
affiliations: ["Duke University"]
venue: "arXiv preprint"
year: "2026"
updated: 2026-12-19
---

# MARS: Towards High Goodput and Low KV Thrashing in Agent Serving under GPU Memory Constraints

**Paper:** [MARS](https://arxiv.org/html/2604.26963v3) (arXiv v3, 10 November 2026)\
**Authors:** Yifei Wang, Tsun-yu Yang, Hancheng Ye, Yechen Xu, Cong Guo, Chiyue Wei, Qinsi Wang, Dongting Li, Tingjun Chen, Hai “Helen” Li, Danyang Zhuo, Yiran Chen

## Background

While an agent waits for a tool, another request can reuse the GPU memory holding its key-value (KV) cache. When the tool returns, the engine may have to recompute the old prefix before it can process the result. Repeated eviction and reconstruction cause KV thrashing. On the paper's ILR-1 workload, rebuilds account for 37%–85% of all prefix tokens processed by the baselines ([Figure 1](https://arxiv.org/html/2604.26963v3#S2.F1)).

## Main Idea

MARS makes two decisions at different timescales. **Outside the engine**, it decides which new workflows can start given the KV demand of unfinished work. **Inside the engine**, it decides how many input tokens each ready call can process in the current iteration. Both decisions use live KV availability, so a workflow that returns with a large tool result can keep making progress while new admissions pause.

## Key Mechanisms

### Outside the engine — adapting admission as contexts grow

The [admission controller](https://arxiv.org/html/2604.26963v3#S4) counts each externally submitted task as one root workflow. The root keeps its slot across model turns and tool waits until it finishes. Child sessions inherit that admission, so a parent can wait for a child even when the window is full. The child's KV allocations still count toward memory pressure.

On a root arrival, a completion, or a timer tick with work waiting, the controller checks two limits.

| Limit | How MARS computes it | What it controls |
| --- | --- | --- |
| Root slots | `n = max(0, W − active_roots)` | The target window `W` decreases multiplicatively above the high KV utilization watermark and increases additively below the low watermark. Shrinking it leaves active roots in place. |
| KV blocks | `B = max(0, F − B_guard)` | The allocator reports `F` available blocks, including unreferenced cached blocks. A guard margin covers changes between updates. Each candidate's initial prefix gives its estimated block demand `b_s`. |

Under light pressure MARS scans in arrival order. Under contention it tries smaller prefixes first. For each candidate with `n > 0` and `b_s ≤ B`, the controller admits the root, consumes one slot, and deducts `b_s` from the budget. A candidate that does not fit stays queued while the scan continues.

When only large prefixes remain, [tail draining](https://arxiv.org/html/2604.26963v3#S5.SS3) returns to arrival order and admits at most one per opportunity while earlier roots are active. If the active set is empty and the guard margin would keep the oldest root waiting, MARS lets that root start alone.

The block check limits the demand introduced **now**. Later outputs, tool results, and child calls can increase KV usage even if the root count stays constant. The window responds to that growth through measured utilization, without predicting each workflow's peak context length.

### Inside the engine — fitting prefill to the remaining KV blocks

MARS [modifies the vLLM V1 scheduler](https://arxiv.org/html/2604.26963v3#S5.SS1) to build each batch in priority order. Small prefills start near the front. Long prefills lose priority as they consume token quanta, waiting calls regain priority over time, and decodes move to the highest queue.

During prefill the engine computes KV state for input tokens. For each proposed chunk, the scheduler checks how many additional blocks it needs. If the chunk is too large, the scheduler [reduces the token count and retries](https://arxiv.org/html/2604.26963v3#S5.SS2) until it fits or reaches the one-block minimum. The physical KV block size stays fixed. The scheduler rechecks capacity for the remaining tokens in subsequent iterations.

| If allocation still fails | Scheduler action |
| --- | --- |
| A waiting call cannot fit one block | Leave it queued and stop adding waiting calls to this batch. |
| A running call cannot fit its minimum prefill or next decode step | Reclaim active KV references from unfinished calls, lowest priority first. Skip calls already committed to this batch and stop once enough blocks are available. Preempted calls requeue and their roots keep admission. |

### Worked example

Suppose four roots are active and tool results push KV utilization above the high watermark. If the window falls from six to three, `n = max(0, 3 − 4) = 0`. All four roots remain admitted. Even if a new root's prefix fits in memory, it must wait.

Now suppose a returning call has 128 new tokens, starts at a block boundary, and needs one fresh block per 16 tokens. With three blocks available, the proposed eight-block prefill cannot fit. **The returning call can still process up to 48 tokens this iteration** without preempting another call. This is an illustrative upper bound. The paper leaves the shrink factor and exact choice of fitting chunk unspecified.

## Results

[Figure 11](https://arxiv.org/html/2604.26963v3#S7.F11) separates admission from in-engine scheduling on one H100 with Qwen3-Coder-30B, ILR-1, and 0.25 arriving workflows per second.

| Configuration | Mean total waiting time |
| --- | ---: |
| CONCUR admission + Continuum-Dy | 2,101 s |
| MARS admission + Continuum-Dy | 553 s |
| Full MARS | 375 s |

Changing admission alone cuts mean waiting by a factor of 3.80. The additional 1.47× reduction combines call priorities, elastic prefill, and KV reclamation. The experiment leaves the contribution of chunk resizing alone unresolved.

The paper also measures how many workflows finish within a deadline based on each workflow's isolated runtime. With a 3× deadline on ILR-4 at 0.5 requests/s, Qwen3-Coder-30B on H200 meets the deadline for 60% of workflows with MARS and 2% with the strongest baseline ([Figure 7](https://arxiv.org/html/2604.26963v3#S7.F7)). This percentage measures SLO attainment. [SLO-aware goodput](https://arxiv.org/html/2604.26963v3#S2.SS2) counts qualifying completions per unit time.

## Limitations

Admission persists across tool waits, but the engine can evict unreferenced prefix blocks. A returning call can still pay for a rebuild. Small-prefix preference can also delay large roots under sustained arrivals, since tail draining assumes a finite backlog. MARS manages a single serving replica and leaves cross-replica placement and tenant fairness open ([§8](https://arxiv.org/html/2604.26963v3#S8)).

## Relation to Other Work

[PASTE](paste.md) predicts when tool work can overlap generation and ranks returning sessions. MARS gives returning sessions continued access through their root, then checks what fits on each iteration. [Autellix](autellix.md) tracks service across a program's calls. MARS resets priority on each new call while keeping the root's admission across turns.

## Open Questions

- With admission and call priorities fixed, how much prefix rebuilding does elastic prefill avoid, and how many extra scheduling iterations does it cost?
- Under a continuous stream of short workflows, how long do large roots wait outside the engine at p95 and p99?

## References

- [MARS, arXiv:2604.26963v3](https://arxiv.org/html/2604.26963v3) · [System architecture](https://arxiv.org/html/2604.26963v3#S4.F4) · [Scheduler](https://arxiv.org/html/2604.26963v3#S5.F5)
- [Authors' preview implementation](https://github.com/Afterglow231/MARS_preview)
