# Quick Review

One section per domain: the keywords that point to an answer, the common trap, and a few must-know facts. Built from the notes in this repo (and, where marked, the Beyond the Guide notes). Use it in the last week before the exam; follow the links when a row isn't obvious to you.

Weights are from NVIDIA's certification page; see the README for how they differ from the study guide PDF.

## 1. Agent Architecture and Design (15%)

| If the question says | Think | Trap |
|---|---|---|
| one supervisor coordinates everything | **Centralized orchestration** | Fine for control, but a bottleneck and single point of failure at scale |
| agent systems across companies | **Federated orchestration** | Decentralized (that's within one system) |
| higher agents supervise lower agents | **Hierarchical orchestration** | Centralized |
| agent picks tools at run time from observations | **ReAct (Thought → Action → Observation)** | Fixed class-based sequence |
| reliable + fast messaging across many nodes | **Event-driven, distributed broker cluster** | A single centralized broker |
| agent talks to another agent / to a tool | **A2A / MCP** | Mixing them up |
| pause for approval, then resume | **Checkpointed state graph (e.g. LangGraph + checkpointer)** | Stateless chains |

**Must know**

- Agentic cycle: goal → plan and reason → act → update memory → reflect on feedback.
- Short-term memory = current session (context window); long-term = across sessions (databases, knowledge graphs, vectors; RAG).
- A model router sends each call to the best-fit model in a "system of models" to control cost and latency.

**Notes:** [1.1](../Agent%20Architecture%20and%20Design/Human-Agent%20Interaction%20Interfaces.md) · [1.2](../Agent%20Architecture%20and%20Design/Reasoning%20and%20Action%20Frameworks.md) · [1.3](../Agent%20Architecture%20and%20Design/Agent-to-Agent%20Communication.md) · [1.4](../Agent%20Architecture%20and%20Design/Memory%20for%20Context%20Retention.md) · [1.5](../Agent%20Architecture%20and%20Design/Multi-Agent%20Orchestration.md) · [1.6](../Agent%20Architecture%20and%20Design/Logic%20Trees%2C%20Prompt%20Chains%2C%20and%20Stateful%20Orchestration.md) · [1.7](../Agent%20Architecture%20and%20Design/Knowledge%20Graphs%20for%20Relational%20Reasoning.md) · [1.8](../Agent%20Architecture%20and%20Design/Architecture%20Adaptability%20and%20Scalability.md) · Beyond the guide: [Inter-Agent Messaging Patterns](../Beyond%20the%20Guide/Inter-Agent%20Messaging%20Patterns.md) · [Logic Trees](../Beyond%20the%20Guide/Logic%20Trees%20and%20Tree-Search%20Reasoning.md) · [Knowledge Graphs](../Beyond%20the%20Guide/Knowledge%20Graphs%20in%20Practice.md)

## 2. Agent Development (15%)

| If the question says | Think | Trap |
|---|---|---|
| HTTP 429 or 5xx | **Retry with exponential back-off + jitter** | Retrying 400/401/403/404 |
| server sends Retry-After | **Honour it; it overrides client back-off** | Ignoring it |
| retries at several layers | **Retries multiply; fail fast at the lower layer, set a retry budget** | Adding even more retries |
| dependency keeps failing | **Circuit breaker (Closed → Open → Half-Open)** | Endless retries |
| task-specific behaviour, cheap, many tasks | **P-tuning (virtual tokens)** | Full fine-tuning per task |
| show reasoning steps | **Chain-of-thought (few-shot or zero-shot "let's think step by step")** | Zero-shot without reasoning |
| search text and images by meaning | **Multimodal embeddings (CLIP/SigLIP)** | OCR only / keyword metadata |
| stream intermediate steps in the toolkit UI | **/chat/stream** | /generate |

**Must know**

- A request may succeed and its response be lost, so retried steps must be idempotent.
- Agent loops: set clear termination conditions; inconsistent multi-agent results: distinct prompts + a routing agent.
- Implicit feedback = rephrasing, repeated queries, retry clicks; explicit = thumbs, stars, comments.

**Notes:** [2.1](../Agent%20Development/Prompt%20Engineering%20and%20Dynamic%20Prompt%20Chains.md) · [2.2](../Agent%20Development/Generative%20and%20Multimodal%20Model%20Integration.md) · [2.3](../Agent%20Development/Custom%20Tools%2C%20APIs%2C%20and%20Functions.md) · [2.4](../Agent%20Development/Error%20Handling%20and%20Retry%20Logic.md) · [2.5](../Agent%20Development/Dynamic%20Conversation%20Flows%20and%20Streaming.md) · [2.6](../Agent%20Development/Refining%20Agent%20Decision-Making.md) · Beyond the guide: [Multimodal Models and Embeddings](../Beyond%20the%20Guide/Multimodal%20Models%20and%20Embeddings.md) · [Streaming Responses](../Beyond%20the%20Guide/Streaming%20Responses.md)

## 3. Evaluation and Tuning (13%)

| If the question says | Think | Trap |
|---|---|---|
| repeatable comparison with ground truth | **Offline evaluation on a fixed dataset (can run in CI/CD)** | Only online metrics |
| compare versions on live traffic safely | **Shadow test, then A/B test** | Switching everyone at once |
| score helpfulness without labels | **LLM-as-a-judge** | BLEU/ROUGE for open-ended answers |
| evaluate a RAG agent | **RAGAS** | Generic accuracy only |
| most queries simple, cost too high | **Router to small models; caching** | More GPUs |
| version B beats A by a few points | **Paired comparison with error bars** | Shipping on the raw difference |

**Must know**

- Evaluation loop: offline eval → deploy → monitor online → collect failures → add to offline set → refine.
- Traces cover a whole task; spans cover single steps. They turn a "black box" agent into a "glass box".
- Track accuracy, latency, cost, errors and user feedback together; a fifth LLM call for a marginal gain may not be worth it.

**Notes:** [3.1](../Evaluation%20and%20Tuning/Evaluation%20Pipelines%20and%20Benchmarks.md) · [3.2](../Evaluation%20and%20Tuning/Comparing%20Agent%20Performance.md) · [3.3](../Evaluation%20and%20Tuning/Structured%20User%20Feedback.md) · [3.4](../Evaluation%20and%20Tuning/Tuning%20Accuracy-Latency%20Trade-offs.md) · [3.5](../Evaluation%20and%20Tuning/Analyzing%20Evaluation%20Results.md) · Beyond the guide: [Comparing Agents with Statistics](../Beyond%20the%20Guide/Comparing%20Agents%20with%20Statistics.md)

## 4. Deployment and Scaling (13%)

| If the question says | Think | Trap |
|---|---|---|
| timeline of CPU and GPU, multi-node | **Nsight Systems** | DCGM (monitoring) / Nsight Compute (one kernel) |
| autoscale Triton on Kubernetes | **HPA on the queue-time ÷ compute-time ratio** | CPU utilisation |
| GPU telemetry on Kubernetes | **DCGM Exporter + Prometheus + Grafana** | Nsight tools |
| many small jobs on one A100 | **MIG (up to 7 isolated instances)** | Time-slicing without isolation |
| application-level load balancing | **Layer 7 (Traefik, NGINX Plus)** | Layer 4 |
| instant rollback | **Kubernetes rollout/rollback or registry alias switch** | Rebuilding the image |
| cheapest training | **Compare total time × cost (more GPUs can cost about the same)** | Fewest GPUs |

**Must know**

- Triton ports: 8000 HTTP, 8001 gRPC, 8002 metrics.
- FP8 raises throughput over BF16 on Hopper; manage stability with per-tensor scaling and Transformer Engine.
- Kubernetes self-heals (restarts failed containers) and automates rollouts and rollbacks.

**Notes:** [4.1](../Deployment%20and%20Scaling/Production-Scale%20Multi-Agent%20Deployment.md) · [4.2](../Deployment%20and%20Scaling/MLOps%2C%20CI-CD%2C%20and%20Governance.md) · [4.3](../Deployment%20and%20Scaling/Performance%20Profiling%20Under%20Distributed%20Load.md) · [4.4](../Deployment%20and%20Scaling/Containerization%20and%20Load%20Balancing.md) · [4.5](../Deployment%20and%20Scaling/Cost%20Optimization%20and%20High%20Availability.md) · Beyond the guide: [CI/CD, Model Registry, and Retraining](../Beyond%20the%20Guide/CI-CD%2C%20Model%20Registry%2C%20and%20Retraining.md)

## 5. Cognition, Planning, and Memory (10%)

| If the question says | Think | Trap |
|---|---|---|
| several plans, majority vote | **CoT self-consistency (CoT-SC)** | Reflexion |
| explore and backtrack over thoughts | **Tree of Thoughts** | Plain chain-of-thought |
| guaranteed-valid plans in a formal domain | **External planner (LLM+P with PDDL)** | Zero-shot CoT |
| learn from failure without weight updates | **Reflexion (textual self-reflection)** | Fine-tuning after each failure |
| recall specific past events | **Episodic memory** | Semantic memory |
| skills that run without re-reasoning | **Procedural memory (often RL-trained)** | Episodic memory |
| KV-cache reuse across requests | **System parametric short-term memory (e.g. PagedAttention)** | Long-term RAG memory |

**Must know**

- CoT embeds reasoning in planning; ReAct separates reasoning (Thought) from acting (Action).
- More reasoning costs more: Reflexion beat ReAct on ALFWorld (0.71 vs 0.57) but cost more.
- Store only what matters: too much memory slows retrieval.

**Notes:** [5.1](../Cognition%2C%20Planning%2C%20and%20Memory/Short-%20and%20Long-Term%20Memory%20Mechanisms.md) · [5.2](../Cognition%2C%20Planning%2C%20and%20Memory/Chain-of-Thought%20and%20Task%20Decomposition.md) · [5.3](../Cognition%2C%20Planning%2C%20and%20Memory/Multi-Step%20Planning%20Strategies.md) · [5.4](../Cognition%2C%20Planning%2C%20and%20Memory/Stateful%20Orchestration%20and%20Knowledge%20Retention.md) · [5.5](../Cognition%2C%20Planning%2C%20and%20Memory/Adapting%20Reasoning%20from%20Experience%20and%20Feedback.md) · Beyond the guide: [Logic Trees and Tree-Search Reasoning](../Beyond%20the%20Guide/Logic%20Trees%20and%20Tree-Search%20Reasoning.md)

## 6. Knowledge Integration and Data Handling (10%)

| If the question says | Think | Trap |
|---|---|---|
| knowledge too large or changes often | **RAG** | Fine-tuning |
| consistent domain style and terminology | **Fine-tuning** | RAG only |
| both domain language and fresh facts | **RAFT (fine-tune + RAG)** | Either one alone |
| exact codes and natural language queries | **Hybrid keyword + vector search, fused with RRF** | Bigger embedding model |
| good passages ranked too low | **Reranker (e.g. NeMo Retriever reranking NIM)** | More chunks in the prompt |
| recall low, can't rebuild index | **Raise HNSW ef (or IVF nprobe)** | Raise M / efConstruction |
| knowledge base must track DB changes in seconds | **Change data capture (CDC) / streaming ETL (Kafka)** | Nightly batch |
| values like 999 or "N/A" in numeric data | **Disguised missing-value check** | Schema check only |

**Must know**

- RAG flow: embed query → ANN vector search → insert context → generate.
- FAISS for large-scale similarity search; ChromaDB for small and medium tasks; GPU-accelerated Milvus / cuVS on NVIDIA.
- In the guide's own reading, "hybrid" means RAG + fine-tuning; in search engineering it means keyword + vector.

**Notes:** [6.1](../Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md) · [6.2](../Knowledge%20Integration%20and%20Data%20Handling/Vector%20Database%20Configuration.md) · [6.3](../Knowledge%20Integration%20and%20Data%20Handling/ETL%20Pipelines%20for%20Enterprise%20Data.md) · [6.4](../Knowledge%20Integration%20and%20Data%20Handling/Data%20Quality%2C%20Augmentation%2C%20and%20Preprocessing.md) · [6.5](../Knowledge%20Integration%20and%20Data%20Handling/Real-Time%20Reasoning%20over%20Structured%20and%20Unstructured%20Knowledge.md) · Beyond the guide: [Hybrid Search](../Beyond%20the%20Guide/Hybrid%20Search%20and%20Reranking.md) · [Vector Index Tuning](../Beyond%20the%20Guide/Vector%20Index%20Tuning.md) · [ETL and CDC](../Beyond%20the%20Guide/ETL%20and%20Change%20Data%20Capture%20for%20RAG.md)

## 7. NVIDIA Platform Implementation (7%)

| If the question says | Think | Trap |
|---|---|---|
| programmable safety rails, Colang | **NeMo Guardrails** | Relying on model alignment only |
| stream but check every chunk first | **Guardrails stream_first: false** | Default stream_first: true |
| optimised model behind an OpenAI-compatible API, fast | **NIM** | Building a custom server |
| biggest Triton throughput win | **Dynamic batching** | Concurrency 1 (that's for minimum latency) |
| KV-cache fragmentation, larger batches | **PagedAttention** | FlashAttention |
| smaller KV cache via shared heads | **MQA / GQA** | Pipeline parallelism |
| draft model proposes, main model verifies | **Speculative decoding** | Distillation |
| profile tokens per agent and tool, swap models in config | **NeMo Agent Toolkit (profiler, eval, optimizer)** | Nsight Compute |

**Must know**

- Prefill is compute-bound (parallel over input); decode is memory-bound (one token at a time).
- TensorRT-LLM adds in-flight batching, custom kernels, prefill-decode disaggregation and speculative decoding.
- The guide's Agent Intelligence Toolkit (AIQ) is now the NeMo Agent Toolkit; its docs say it was deprecated in Oct 2026, with end of life by the end of 2026.

**Notes:** [7.1](../NVIDIA%20Platform%20Implementation/NeMo%20Guardrails%20Integration.md) · [7.2](../NVIDIA%20Platform%20Implementation/NIM%20Microservices%20Deployment.md) · [7.3](../NVIDIA%20Platform%20Implementation/NeMo%20Agent%20Toolkit%20Workflow%20Optimization.md) · [7.4](../NVIDIA%20Platform%20Implementation/TensorRT-LLM%20and%20Triton%20Latency%20Reduction.md) · [7.5](../NVIDIA%20Platform%20Implementation/Multimodal%20Input%20Pipelines%20on%20NVIDIA%20Hardware.md) · Beyond the guide: [Deploying a NIM Container](../Beyond%20the%20Guide/Deploying%20a%20NIM%20Container.md)

## 8. Run, Monitor, and Maintain (5%)

| If the question says | Think | Trap |
|---|---|---|
| one request, many calls, find the failing one | **Tracing with a shared trace ID and spans** | Bigger log files |
| inputs shift from training data | **Data drift** | Model drift |
| predictive power decays | **Model drift (statistical tests, performance monitoring)** | Data drift |
| no ground truth yet | **Proxy metrics such as prediction drift** | Waiting for labels |
| eval job hits rate limits | **Client-side limiter, back-off, concurrency cap** | Raising concurrency |
| service up but model silently on fallback | **Track model call counts, not just uptime** | Uptime only |

**Must know**

- Monitor data, model and code: functional (data quality, drift, versions, outputs) and operational (latency, memory, GPU, uptime).
- Sudden large dips need immediate investigation; gradual degradation is expected.
- Confirm the right model version is in production, with its history and predictions.

**Notes:** [8.1](../Run%2C%20Monitor%2C%20and%20Maintain/Monitoring%20Dashboards%20and%20Reliability%20Metrics.md) · [8.2](../Run%2C%20Monitor%2C%20and%20Maintain/Logs%2C%20Errors%2C%20and%20Root%20Cause%20Diagnosis.md) · [8.3](../Run%2C%20Monitor%2C%20and%20Maintain/Benchmarking%20Against%20Prior%20Versions.md) · [8.4](../Run%2C%20Monitor%2C%20and%20Maintain/Automated%20Tuning%2C%20Retraining%2C%20and%20Versioning.md) · [8.5](../Run%2C%20Monitor%2C%20and%20Maintain/Uptime%2C%20Transparency%2C%20and%20Trust.md) · Beyond the guide: [Tracing, Logs, and Audit Trails](../Beyond%20the%20Guide/Tracing%2C%20Logs%2C%20and%20Audit%20Trails.md) · [CI/CD and Retraining](../Beyond%20the%20Guide/CI-CD%2C%20Model%20Registry%2C%20and%20Retraining.md)

## 9. Safety, Ethics, and Compliance (5%)

| If the question says | Think | Trap |
|---|---|---|
| layered safety | **Input moderation → dialog rails → execution rails → output moderation** | Output moderation only |
| block jailbreaks before the LLM | **Input rail (self-check input)** | Output rail |
| answer must be grounded in retrieved evidence | **Fact-checking rail (self check facts)** | Toxicity filter |
| PII in inputs, outputs or retrieved content | **Sensitive-data rails (detect or mask)** | Prompt instructions only |
| EU AI Act risk levels | **Unacceptable / high / low-minimal, plus transparency duties** | Single risk tier |
| high-risk system record-keeping | **Automatic event logging (audit trail)** | Manual notes |
| distilling a teacher model | **Check the licence's output-use rules** | Assuming outputs are free |

**Must know**

- Programmable rails complement alignment; they work across LLM providers and are interpretable.
- Validate tool calls before execution and tool results after.
- Bias mitigation: data governance, regular bias audits, representative data; watch for automation bias in overseers.

**Notes:** [9.1](../Safety%2C%20Ethics%2C%20and%20Compliance/Security%20and%20Audit%20Trails.md) · [9.2](../Safety%2C%20Ethics%2C%20and%20Compliance/Compliance%20Guardrails%20%28Privacy%20and%20Enterprise%20Policy%29.md) · [9.3](../Safety%2C%20Ethics%2C%20and%20Compliance/Bias%20and%20Toxicity%20Mitigation.md) · [9.4](../Safety%2C%20Ethics%2C%20and%20Compliance/Layered%20Safety%20Frameworks.md) · [9.5](../Safety%2C%20Ethics%2C%20and%20Compliance/Licensing%20and%20Regulatory%20Compliance.md) · Beyond the guide: [Licensing](../Beyond%20the%20Guide/Licensing%20for%20Agents%2C%20Models%2C%20and%20Data.md) · [Escalation](../Beyond%20the%20Guide/Escalation%20and%20Human%20Oversight%20in%20Practice.md)

## 10. Human-AI Interaction and Oversight (5%)

| If the question says | Think | Trap |
|---|---|---|
| routine auto, high-stakes reviewed | **Tiered oversight** | Reviewing everything |
| autonomy changes with risk or confidence | **Adaptive autonomy** | Fixed autonomy |
| human must approve a specific tool | **Interrupt on that tool; resume after approve/edit/reject** | Warning in the prompt |
| human as part of the toolset | **Human-in-the-loop tool the agent can call** | Full hand-off to a live agent |
| why did the agent decide this? | **Explainable reasoning (CoT, XAI) + audit trail** | More logs only |
| self-improving loop from usage | **Data flywheel** | One-off fine-tune |

**Must know**

- Data flywheel: process data → customise (DAPT, LoRA, SFT) → evaluate → guardrails → deploy with RAG → collect logs and feedback → repeat.
- In agentic apps humans are engaged selectively, and automation continues after their input.
- Overseers need dashboards and the authority to intervene or override.

**Notes:** [10.1](../Human-AI%20Interaction%20and%20Oversight/User-in-the-Loop%20Interfaces.md) · [10.2](../Human-AI%20Interaction%20and%20Oversight/Structured%20Feedback%20Loops.md) · [10.3](../Human-AI%20Interaction%20and%20Oversight/Transparency%20and%20Decision%20Traceability.md) · [10.4](../Human-AI%20Interaction%20and%20Oversight/Human%20Oversight%20and%20Intervention.md) · Beyond the guide: [UI Design](../Beyond%20the%20Guide/UI%20Design%20for%20Human-Agent%20Interaction.md) · [Escalation](../Beyond%20the%20Guide/Escalation%20and%20Human%20Oversight%20in%20Practice.md)
