---
subtopic: "3.4"
domain: "3. Evaluation and Tuning"
exam_weight: "13%"
objective: "Tune model parameters (e.g., accuracy, latency-efficiency trade-offs)."
---

# Tuning Accuracy-Latency Trade-offs

> **Sub-topic 3.4** · Tune model parameters (e.g., accuracy, latency-efficiency trade-offs).

## Latency levers
- Measure latency **per task and per step** via tracing. Example: an agent spending 20 seconds on model calls can be sped up with a **faster model** or by running **model calls in parallel**. *(MS Production Patterns)*
- **Router model:** an LLM, SLM or serverless function sends simple queries to small, fast models and only complex reasoning to large ones. *(MS Production Patterns)*
- **Response caching:** answer common requests before they reach the agent, using basic models to check similarity to cached requests. *(MS Production Patterns)*

## Cost vs quality
- If an agent calls an LLM **five times for a marginal quality gain**, decide whether that's worth it, or use fewer calls or a cheaper model. Real-time monitoring catches cost spikes such as bugs causing API loops. *(MS Production Patterns)*
- **SLMs** can cut costs significantly on suitable tasks. Confirm with evaluations against larger models. *(MS Production Patterns)*

## Model and inference choices (NVIDIA)
- **Nemotron and Cosmos** open reasoning models "think up to **9x faster**", speeding inference and lowering costs for agent platforms. NVIDIA also shows a **"Reasoning ON/OFF"** demo. *(NVIDIA AI)*
- **NIM** includes TensorRT, TensorRT-LLM and other engines, prebuilt for **low latency and high throughput**. *(NVIDIA AI)*
- Toolkit LLM parameters are set in config, e.g. `temperature: 0.0` and `chat_template_kwargs: {enable_thinking: false}` to turn off thinking, plus per-model `max_tokens` (8000 for the reasoning model, 2048 for others in the code-generation example). *(Agent Toolkit GitHub, Improve AI Code Generation)*
- The toolkit's **Hyper-Parameter and Prompt Optimizer** finds the best configuration and prompts automatically. **Agent Performance Primitives** add parallel execution, speculative branching and node-level priority routing. **Dynamo Runtime Intelligence** (experimental) infers each request's latency sensitivity from agent profiles. *(Agent Toolkit GitHub)*

## Reasoning compute vs results
- Reasoning models spend **extra inference time** exploring reasoning paths. In verifiable tasks like code, more test-time compute (more iterations) trades latency for accuracy, limited only by the compute budget. *(Improve AI Code Generation)*

## Resource caution
- Agentic systems "may also require significantly more resources". Expect up-front investment in GPUs, data infrastructure and memory management. *(Oracle, Confluent)*

## Sources

- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/)
- [Powering the Next Generation of AI Agents | NVIDIA](https://www.nvidia.com/en-us/ai/)
- [NVIDIA NeMo Agent Toolkit | GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [Agentic AI: The Next Big Thing in Artificial Intelligence | Oracle](https://www.oracle.com/artificial-intelligence/agentic-ai/)
- [Agentic AI: The Top 5 Challenges and How to Overcome Them | Confluent](https://www.confluent.io/blog/agentic-ai-the-top-5-challenges-and-how-to-overcome-them/)
