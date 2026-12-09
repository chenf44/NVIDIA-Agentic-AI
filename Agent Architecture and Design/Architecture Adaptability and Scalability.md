---
subtopic: "1.8"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Ensure adaptability and scalability of the agent’s architecture."
---

# Architecture Adaptability and Scalability

> **Sub-topic 1.8** · Ensure adaptability and scalability of the agent’s architecture.

## Adaptability
- Agentic systems **adapt in real time** to changing data, business conditions and requirements, where traditional LLMs give static output. *(Agentic NeMo)*
- **Feedback Reflection** analyses the results of actions and feedback from the environment or user, then refines future plans. *(Agentic NeMo)*
- **Global Agent adaptability** varies by design: a hard-coded workflow is limited, a ReAct agent is fully adaptable, and a hybrid is partly adaptable but predictable. *(Design Considerations)*
- **Swap or tune parts, not the whole:** agents can be swapped or fine-tuned **per region or risk category**. Agent 6 adjusts each agent's prompts and weights from analyst overrides, fraud labels and disputes, **without full model retraining**. *(Catch Me If You Can)*
- **Modularity:** teams can add agents and reuse capabilities as demand grows, while roles, permissions, guardrails and monitoring keep control. *(Multi-Agent Systems)*
- **Customizable blueprint:** add NIMs (e.g. Nemotron 4 Hindi 4B Instruct for a local language), synthetic data generation or fine-tuning. Bring preferred or **sovereign LLMs** and run on any infrastructure. *(Three Building Blocks)*
- **Dynamic structures:** in multi-agent systems, collaboration strategy, roles, number of agents and their relations can change **at run time** to react to outside conditions. *(arXiv:2502.05439)*

## Latency in multi-hop agents
- Each step (planning, retrieval, tool execution, guardrail validation) adds delay. The main sources are **LLM inference time, vector DB retrieval, external API or tool calls, and guardrail overhead**. *(Agentic NeMo)*
- Fixes:
  - **TensorRT-LLM** quantization (FP8, INT8) and graph optimization.
  - **DeepSpeed ZeRO-3** for multi-GPU and multi-node communication in training and fine-tuning.
  - **Retrieval caching** of frequently used documents and embeddings.
  - **Parallel execution** of tool calls and RAG retrievals.
  - **Memory sharding**. *(Agentic NeMo)*

## Scaling for many concurrent users
| Strategy | What it does |
|---|---|
| Inference clustering | Triton across many GPUs and nodes to avoid bottlenecks |
| Load balancing | Envoy or Nginx spreads requests across backends |
| Elastic vector databases | Vector stores scale horizontally |
| Real-time observability | Tracks latency, error rates, memory use and throughput for proactive scaling |
*(Agentic NeMo)*
- The serving layer (**Triton + TensorRT-LLM**) runs on Kubernetes, cloud-native or hybrid infrastructure. *(Agentic NeMo)*

## Platform-level scalability (AI Factory)
- An AI Factory turns data, models and accelerated infrastructure into **governed AI services at repeatable scale**. It shares identity, data access, models, agents, APIs, artifacts and observability across many workloads. *(Agentic AI in the Factory)*
- **Preserve choice:** support many workloads and deployment models **without redesigning the platform for each project**. There is no required Kubernetes distribution, inference engine, gateway, observability backend or cloud. *(Agentic AI in the Factory)*
- Structure: one **core reference design** (five layers), optional **Capability Reference Designs** such as **Secure Agent Workspace** (governed agent execution) and **Inference Hub**, and **Industry Profiles** that record only sector-specific changes. *(Agentic AI in the Factory)*
- Enterprise agentic AI runs under **bounded authority, observable execution and human-governed controls**. *(Agentic AI in the Factory)*

## Sources

- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea)
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [Catch Me If You Can: A Multi-Agent Framework for Financial Fraud Detection](https://medium.com/@mariaprokofieva/catch-me-if-you-can-a-multi-agent-framework-for-financial-fraud-detection-03faa7caba7c)
- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/)
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/)
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
- [Agentic AI in the Factory | NVIDIA](https://docs.nvidia.com/ai-enterprise/planning-resource/ai-factory-white-paper/latest/agentic-ai-in-the-factory.html) — redirects to the NVIDIA Enterprise AI Factory Reference Design overview
