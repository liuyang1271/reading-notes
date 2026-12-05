---
status: reviewed
topic: agent-workflow-scheduling
paper: PASTE
owners: ["@liuyang1271"]
affiliations: ["Shanghai Jiao Tong University", "Microsoft Research", "Stevens Institute of Technology", "Google", "HKUST"]
venue: "arXiv preprint"
year: "2026"
updated: 2026-12-05
---

# PASTE: Parallelizing Tool Execution and LLM Generation for Low-Latency Agent Serving

**Paper:** [PASTE](https://arxiv.org/abs/2603.18897) (2026)  
**Authors:** Yifan Sui, Han Zhao, Rui Ma, Zhiyuan He, Hao Wang, Kaiqiang Xu, Kai Chen, Jianxun Li, Yuqing Yang

## Background

LLM agents execute tasks through an iterative LLM–tool loop. In current agent runtimes, that loop is physically serialized: the model generates, emits a tool call, waits for the result, and only then resumes generation. Tool execution accounts for 45%–57% of end-to-end (E2E) latency in the paper's deep-research, coding, and scientific-agent workloads, so reducing exposed tool time is as important as accelerating token generation.

The paper observes that future tool calls are often predictable before the LLM emits them. Agent traces contain recurring sub-workflows such as search-then-visit, edit-then-test, and grep-then-edit; their arguments often come from earlier outputs rather than being invented at the current step. For example, 95% of web visits use a URL that is a substring of the preceding search output, and 55% of successful `file_editor` calls are followed by terminal execution. Existing serving systems are tool-unaware: they treat a tool call as an opaque blocking interval, so they neither hide tool latency nor anticipate when sessions will return to the LLM engine. Blind tool acceleration is also insufficient because LLM generation is load-sensitive; moving many returning sessions into the LLM phase at once can replace a tool bottleneck with GPU queueing or slower decoding.

## Main Idea

PASTE is a tool-aware agent-serving system that places a session-level control plane across the agent runtime, tool executor, and LLM serving engine. It mines recurring control flow and implicit dataflow from prior traces, instantiates concrete future tool invocations from live session state, executes them speculatively while the LLM is still generating, and isolates speculative results until the LLM confirms the authoritative call. A separate LLM–tool co-scheduler then paces sessions returning from tools so that hidden tool time is not converted into extra LLM queueing or decoding.

## Figures

<div align="center">
  <img width="860" alt="PASTE system architecture with pattern analyzer, tool speculation scheduler, and LLM-tool co-scheduler" src="../../assets/agent-workflow-scheduling/paste/figure-7.svg">
</div>

*Figure 7: PASTE places a session-level control plane across the agent runtime, tool executor, and LLM serving engine. Source: [PASTE](https://arxiv.org/abs/2603.18897), Figure 7. License: CC BY-NC-ND 4.0; this third-party figure is not covered by the repository's CC BY 4.0 license.*

## Key Mechanisms

- **Event stream and prediction records:** a middleware/proxy on the tool-dispatch path records LLM turns, tool calls, tool outputs, timing signals, and session metadata. Each event is normalized into a stable signature for control-flow matching plus a payload for concrete argument binding. A prediction record stores a recent context, a future tool target, an argument mapper, and an empirical confidence.
- **Pattern Analyzer:** mines recurring short contexts over event signatures and infers simple argument mappers such as field lookup in structured output, indexed selection with fallback, and light string normalization. Candidate patterns are validated against historical traces and retained only above a confidence threshold. Online matching uses the suffix of the live signature stream and late-binds arguments from current payloads, so the pattern supplies structure while the session supplies values such as the actual URL or working directory.
- **Concrete prediction, not just tool names:** the analyzer emits a fully instantiated invocation only when the tool name and arguments are known and can be canonicalized; otherwise it emits at most a preparation hint. Multiple matching patterns are forwarded to the scheduler for invocation-level arbitration, and predicted calls never mutate authoritative session state.
- **Tool Speculation Scheduler:** authoritative and speculative calls pass through the same executor interface, but speculative work is admitted separately, deduplicated at invocation granularity, and bounded by a speculation budget. Admission requires the call to be executable, policy-safe, sufficiently likely to hide exposed tool time, and affordable under current resources.
- **Lossless speculation lifecycle:** a speculative result stays outside the agent-visible session state until an authoritative invocation matches it. A completed match is reused, an in-flight match is promoted and becomes non-preemptible, and a miss is discarded or expires. Authoritative calls keep normal priority; speculative jobs run at lower priority and can be preempted under contention. Side-effecting tools require an explicit safe-speculation policy or a non-mutating transformed execution such as a dry run or staging target.
- **LLM–Tool Co-Scheduler:** the co-scheduler consumes tool-side completion, reuse, promotion, discard, and preemption signals, tracks whether each session is cold, active, returning, or likely to expose another tool wait, and estimates the exposed-tool-time gain of admitting a ready turn against its incremental LLM pressure. Its pre-engine admission rule is `priority(i) = ExposedToolGain(i) / LLMPressure(i, load) + Aging(i)`.
- **In-engine load shaping:** after admission, PASTE keeps the running batch near a task-optimal load region using `EnginePressure(B) = DecodeLoad(B) + gamma * KVLoad(B)` and a workload-aware band `[P_low, P_high]`. This preserves vLLM's normal token-level scheduling inside the admitted set while avoiding both GPU under-utilization and bursty overload.
- **Implementation:** a 5k-line TypeScript agent-side middleware/proxy and a 2k-line Python vLLM startup hook; the prototype does not modify vLLM source code, serving APIs, or native execution paths.

## Results

- Across VirtualLab, Qwen Deep Research, and gemini-cli on DeepResearchBench, SWE-bench, and ScholarQA, PASTE reduces average E2E latency by up to 43.5% and p99 E2E latency by up to 55.4% versus vLLM, Agentix, ORION, and SpecFaaS.
- It reduces average observed tool latency by up to 55.2% and p99 tool latency by up to 60.6%; aggregated tool-side speedup is 1.71x over ORION and 1.83x over SpecFaaS. About 97% of requests see positive tool speedup, while the worst cases stay close to parity.
- The time breakdown shows that PASTE reduces both sides of the loop: exposed tool time falls from 84–89 s to 34 s, and LLM-side time falls from 226–249 s to 186 s, roughly 60% less exposed tool time and 18%–25% less LLM-side time.
- Under concurrent sessions, PASTE sustains at least 1.27x speedup over vLLM and 1.24x over Agentix at each concurrency level; pooled across the sweep, the gains are 1.50x and 1.30x.
- The ablation is the clearest evidence for co-scheduling: PASTE-Tool-Only raises E2E latency to 419 s and LLM queueing to 65 s, PASTE-LLM-Only reaches 342 s, and full PASTE reaches 270 s with 45 s queueing. This cuts E2E latency by 21.1%–35.6% and queueing time by 13.5%–30.8% relative to the ablated variants and serving baselines.
- Prediction quality is modest at the top-1 level but useful under multi-candidate speculation: up to 27.8% Top-1 accuracy, 43.9% Top-3 recall, and 93.8% overall hit rate. Structured compile/test loops are easier to predict than open-ended research exploration.
- In the safety audit, PASTE detects 602 potentially side-effecting speculative actions among more than 20,000 speculative actions and prevents them from committing; no task produces a different final result. At a moderate budget, speculation saves 48% of tool latency with 1–3 otherwise idle CPU cores and 250 MB of extra memory, and the predictor plus scheduling policy add less than 100 ms of overhead.
- The evaluation uses 4 nodes with 96 vCPUs, 512 GB RAM, and 8× NVIDIA A100 80GB per node (32 GPUs total), vLLM, Qwen-DeepResearch-30B, and Qwen3-30B-A3B, with bursty arrivals replayed from an Azure Functions production trace.

## Limitations

- PASTE depends on recurring patterns mined from historical traces. Accuracy drops for open-ended exploration, novel tools, or workflows that drift away from the training corpus, and the paper does not characterize long-term pattern staleness.
- Only invocations whose arguments can be derived from the current session are fully speculated. Partial predictions are limited to preparation work, so not every tool call can be moved off the critical path.
- Speculation consumes otherwise idle resources and must be bounded by a budget. The safety argument relies on policy checks and sandboxing rather than a formal guarantee, and side-effecting tools require deployment-specific handling.
- The co-scheduler depends on estimates of exposed-tool gain and LLM pressure, plus tuned pressure bands. These parameters may need re-tuning across models, context lengths, and tenant mixes.
- Gain-aware admission can favor sessions with predictable next tool waits; the aging term is described as small, so starvation and fairness for unpredictable sessions are not fully evaluated.
- The prototype targets a local vLLM backend and a separate tool executor. Cross-node KV placement, heterogeneous NPU/GPU clusters, tool placement, and multi-tenant SLO isolation remain outside the main design.

## Relation to Other Work

PASTE is complementary to the other scheduling layers in this reading list. Autellix performs temporal scheduling: it makes the agent program the scheduling unit and uses program-level attained service or critical-path progress to approximate short-job-first. PASTE does not replace that choice; it predicts tool windows and decides when a tool-ready session should return to the LLM engine, using expected exposed-tool gain rather than only program progress.

ThunderAgent performs spatial scheduling: it treats the workflow as a resource state machine, manages KV cache, cross-node memory, and tool environments, and evicts programs with the shortest context under pressure. PASTE focuses on temporal overlap between tools and generation; a combined system could use PASTE to finish predictable tool work earlier and ThunderAgent to decide where the corresponding KV and tool state should reside or which program should be evicted.

Nalar reconstructs a runtime execution graph and manages routing, capacity, priority, migration, and KV placement. PASTE's predicted next-tool metadata could feed Nalar's graph and prefetch decisions, while Nalar's dependency estimates could improve PASTE's exposed-tool-gain estimate. Continuum retains KV across tool waits with a TTL; PASTE reduces the wait itself and provides better return-time signals, so the two mechanisms address different parts of the same pause. LLMCompiler, Parrot, and Halo expose or compile workflow structure ahead of time, whereas PASTE targets online, LLM-generated control flow and concrete argument binding. ORION and SpecFaaS accelerate the tool side but leave LLM-side pacing unchanged; PASTE shows that tool acceleration without co-scheduling can shift the bottleneck to the GPU.

## Open Questions

- Can temporal scheduling (Autellix), spatial residency and eviction (ThunderAgent), and prediction-driven admission (PASTE) be unified in one scheduler with a single objective and shared state?
- How robust are mined patterns under distribution shift, new tools, multi-agent workflows, and long-horizon tasks, and can online learning or LLM-based prediction improve recall without breaking the sub-100 ms overhead budget?
- What safety mechanism is strong enough for side-effectful tools: transactional sandboxes, rollback, capability policies, or a combination?
- How should the scheduler price speculative work against LLM pressure, energy, and tenant SLOs, and how should it prevent starvation of sessions with unpredictable tool behavior?
- How do these ideas extend to heterogeneous NPU/GPU clusters with cross-node tool execution and KV migration?

## References

- [PASTE](https://arxiv.org/abs/2603.18897)
