---
subtopic: "6.5"
domain: "6. Knowledge Integration and Data Handling"
exam_weight: "10%"
objective: "Enable real-time access and reasoning over structured and unstructured knowledge."
---

# Real-Time Reasoning over Structured and Unstructured Knowledge

> **Sub-topic 6.5** · Enable real-time access and reasoning over structured and unstructured knowledge.

## Real-time knowledge access
- RAG works "like we humans look up specific information in a library or Google search, but in real time". Answers stay accurate and current **without retraining**. *(TDS RAG and Fine-Tuning)*
- Decision rule: RAG when knowledge is **too large or too dynamic** to put in the model (FAQ bots, frequently updated docs, limited budget). Fine-tuning when you need **consistent, task-specific** behaviour. **RAFT** combines them. *(TDS RAG and Fine-Tuning)*

## Combining three kinds of store
| Store | Examples | Role |
|---|---|---|
| Structured (SQL) | Customer and order tables | Precise, deterministic queries; reference data |
| Unstructured (NoSQL, docs) | Reviews, emails, social posts | Raw LLM input; full-text search |
| Vector | Embeddings of reviews or FAQs | Semantic retrieval and similarity (e.g. cosine) |
- Flow: unstructured data → LLM extracts entities → merged with structured data → embeddings stored for contextual lookups during reasoning. *(Design Considerations)*

## Agents that reason over both
- The customer-service agent uses **Llama 3.1 70B Instruct NIM tool calling** to retrieve from **structured** (profiles, orders, status) and **unstructured** (manuals, catalog, FAQs) sources, then generates the answer. Answers use each customer's **profile and interaction history**. *(Three Building Blocks)*
- **AI-Q** reasons across **multimodal enterprise sources** using semantic search, RAG and web search. Data is continuously re-indexed so "the system always operates using the most current information". **Privacy controls** apply throughout the pipeline. *(AI-Q blueprint)*
- Multi-agent systems connect to documents, databases, logs, images and video via RAG. Orchestration decides **which agent searches which source** and how evidence is combined. *(Multi-Agent Systems)*

## Keeping it fresh and fast
- Agentic systems succeed and avoid hallucination "only if they are grounded in **reliable, fresh data**". A data streaming platform (Kafka, Flink) delivers it. *(Confluent)*
- Long context helps with scattered knowledge: Jamba 1.5's **256K** window reduces the need for continuous chunking. *(Jamba 1.5)*

## Sources

- [How to Make Your LLM More Accurate with RAG and Fine-Tuning | Towards Data Science](https://towardsdatascience.com/how-to-make-your-llm-more-accurate-with-rag-fine-tuning/)
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/) — listed under Domain 1
- [AI Agents Blueprint: Designing Foundation Models and Agents for the Next Wave of AI](https://blogs.nvidia.com/blog/ai-agents-blueprint/) — listed under Domain 7; redirects to the NVIDIA blog post on the AI-Q blueprint
- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/) — listed under Domain 1
- [Agentic AI: The Top 5 Challenges and How to Overcome Them | Confluent](https://www.confluent.io/blog/agentic-ai-the-top-5-challenges-and-how-to-overcome-them/) — listed under Domain 3
- [Jamba 1.5 LLMs Leverage Hybrid Architecture](https://developer.nvidia.com/blog/jamba-1-5-llms-leverage-hybrid-architecture-to-deliver-superior-reasoning-and-long-context-handling) — listed under Domain 5
