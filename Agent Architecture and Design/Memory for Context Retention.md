---
subtopic: "1.4"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Manage short-term and long-term memory for context retention."
---

# Memory for Context Retention

> **Sub-topic 1.4** · Manage short-term and long-term memory for context retention.

## Short-term vs long-term (definitions in the readings)
| | Short-term | Long-term |
|---|---|---|
| Holds | Immediate context and actions in the current session | Information across multiple earlier sessions |
| Enables | Coherent multi-turn dialogue | Personalization over time |
| Typical implementation | Rolling buffer or context window that gets overwritten | Databases, knowledge graphs, vector embeddings; RAG |
*(arXiv:2502.05439, IBM AI Agent Memory)*

## NeMo agent memory
- **Memory and Context Management** tracks past interactions, intermediate results and **task progress across turns**, using short-term session memory or long-term user memory. *(Agentic NeMo)*
- The **Memory and Context Engine** stores session information, past interactions, task progress and intermediate outputs so the agent can refer back to earlier steps, keep long-term objectives, and adjust plans as new information arrives. *(Agentic NeMo)*
- **Memory sharding** spreads agent memory across clusters for faster lookups and updates at scale. *(Agentic NeMo)*

## Customer-service blueprint lifecycle
1. **During the conversation:** queries and responses are **embedded** and retrieved later in the same conversation as extra context, so the customer doesn't repeat themselves.
2. **At the end:** the agent **summarizes** the discussion, determines its **sentiment**, and stores the history in the **structured database**.
3. **Next session:** that history is retrieved as context. Summaries and history retrieval shorten calls, and sentiment tells administrators how well the agent is doing. *(Three Building Blocks)*

## Memory in multi-agent crews
- CrewAI memory has four types: **short-term, long-term, entity and contextual**. *(arXiv:2502.05439)*
- The **memory stream** is an object with a set capacity that stores **interconnected interactions from different agents**: tool input, action input (such as generated code) and context. Any agent can use it as input. *(arXiv:2502.05439)*
- TradingGPT (in the paper's review) layers memory into **long-, middle- and short-term** and ranks events by recency, relevancy and importance. *(arXiv:2502.05439)*
- Every agent can have its **own memory**, alongside its own tools and permissions. *(Multi-Agent Systems)*
- Per-agent memory in fraud detection: Agent 1 uses vector search over earlier labeled transactions; Agent 2 keeps a behavioural profile built from earlier embeddings; Agent 4 caches and indexes explanations for audits. *(Catch Me If You Can)*

## Design caution
- Storing too much slows retrieval. Keep only the most relevant information so latency stays low. *(IBM AI Agent Memory)*

See **5.1** for episodic, semantic and procedural memory.

## Sources

- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
- [AI Agent Memory | IBM](https://www.ibm.com/think/topics/ai-agent-memory) — listed under Domain 5
- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea)
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/)
- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/)
- [Catch Me If You Can: A Multi-Agent Framework for Financial Fraud Detection](https://medium.com/@mariaprokofieva/catch-me-if-you-can-a-multi-agent-framework-for-financial-fraud-detection-03faa7caba7c)
