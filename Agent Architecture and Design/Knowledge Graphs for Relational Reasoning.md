---
subtopic: "1.7"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Integrate knowledge graphs to enable relational reasoning."
---

# Knowledge Graphs for Relational Reasoning

> **Sub-topic 1.7** · Integrate knowledge graphs to enable relational reasoning.

## Graphs as a memory store
- Long-term memory is "often implemented using **databases, knowledge graphs or vector embeddings**". *(IBM AI Agent Memory)*
- Semantic memory, which holds facts, definitions and rules, is implemented with **knowledge bases, symbolic AI or vector embeddings**. Uses include legal assistants retrieving precedents, medical diagnostics and enterprise knowledge management. *(IBM AI Agent Memory)*
- **LangGraph** can build **hierarchical memory graphs** that track dependencies and help the agent learn over time. Paired with a vector DB, they support recall of earlier interactions, e.g. remembering a user's preferences and past edits when generating documents. *(IBM AI Agent Memory)*

## Graph formats and retrieval (memory survey)
- Personal memory uses **key-value, graph or vector** storage. **Graph formats capture relationships between entities**, such as people and events. *(Memory survey)*
- **RET-LLM** stores memories as **triplets**: two entities joined by a predefined relation, retrieved by fuzzy search. *(Memory survey)*
- **HippoRAG** builds **knowledge graphs over entities, phrases and summaries** to recall more relevant and complete memories. **HippoRAG 2** combines the original passages with phrase-based knowledge graphs, capturing both concepts and context. *(Memory survey)*
- Other graph-based methods named: **KGT** (knowledge-graph tuning for real-time personalization from human feedback), **EMG-RAG** (RAG over editable memory graphs) and **LangGraph Memory**. *(Memory survey)*

## Relational reasoning without a graph DB (Domain 1 readings)
- Structured enterprise data such as customer profiles, order history and order status sits in a **structured database**. The agent reaches it through **tool calling** alongside unstructured sources. *(Three Building Blocks)*
- Multi-agent systems connect to enterprise sources (documents, databases, logs, images, video) through RAG and other data tools. Orchestration decides **which agent searches which source** and how the evidence is combined. *(Multi-Agent Systems)*
- **Graph of Thought** is named as a technique that improves planning through reflective or evidence-based reasoning. *(arXiv:2502.05439)*

## Coverage gap

- None of the guide's readings explain how to build or query a knowledge graph (schema design, graph databases, query languages). The graph material here comes from two Domain 5 readings; the Domain 1 readings use vector stores and structured databases.
- Filled in **Beyond the Guide** (outside the guide's readings): [Knowledge Graphs in Practice](../Beyond%20the%20Guide/Knowledge%20Graphs%20in%20Practice.md)

## Sources

- [AI Agent Memory | IBM](https://www.ibm.com/think/topics/ai-agent-memory) — listed under Domain 5
- [Understanding the Planning of LLM Agents: A Survey | HTML version](https://arxiv.org/html/2504.15965v1) — listed under Domain 5; link resolves to the paper “From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs”
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/)
- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/)
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
