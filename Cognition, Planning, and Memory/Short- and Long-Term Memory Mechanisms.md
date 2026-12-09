---
subtopic: "5.1"
domain: "5. Cognition, Planning, and Memory"
exam_weight: "10%"
objective: "Implement memory mechanisms for short- and long-term context retention."
---

# Short- and Long-Term Memory Mechanisms

> **Sub-topic 5.1** · Implement memory mechanisms for short- and long-term context retention.

## What agent memory is
- An AI system's ability to **store and recall past experiences** to improve decisions, perception and performance. It lets agents keep context, spot patterns over time and adapt. *(IBM AI Agent Memory)*
- **LLMs can't remember on their own**, so memory has to be added. Not every agent needs it: simple reflex agents act on current input (a basic thermostat vs a "smart" one that learns patterns). *(IBM AI Agent Memory)*
- The main design challenge is **retrieval efficiency**: storing too much slows responses, so keep only the most relevant information. *(IBM AI Agent Memory)*

## Memory types (CoALA framework, Princeton)
| Type | Purpose | Implementation | Example |
|---|---|---|---|
| **Short-term** | Recent inputs for immediate decisions | **Rolling buffer or context window**, overwritten; nothing kept beyond the session | Chatbot keeping a session's history |
| **Long-term** | Information across sessions; personalization | **Databases, knowledge graphs, vector embeddings**; **RAG** is one of the most effective techniques | Support agent recalling past interactions |
| **Episodic** | Specific past events (case-based reasoning) | Log of key events, actions and outcomes | Financial advisor recalling past investment choices |
| **Semantic** | Facts, definitions, rules | Knowledge bases, symbolic AI, vector embeddings | Legal assistant retrieving precedents |
| **Procedural** | Skills and learned behaviours, run without re-reasoning | Learned through training, often **reinforcement learning** | Automating repeated action sequences |
*(IBM AI Agent Memory)*

## Survey taxonomy: 3 dimensions, 8 quadrants
- **Object:** personal vs system memory. **Form:** non-parametric (contextual) vs **parametric** (in the weights). **Time:** short-term vs long-term. *(Memory survey)*
- **Quadrant I (personal, non-parametric, short-term):** multi-turn dialogue history, e.g. role-content format and **truncating turns** to fit context. *(Memory survey)*
- **Quadrant II (personal, non-parametric, long-term):** memory RAG across sessions, so the model **doesn't load every past conversation**. Even million-token windows make retrieval cheaper. Open-source frameworks include mem0, MemoryScope, Letta and LangGraph Memory. *(Memory survey)*
- **Quadrant VII (system, parametric, short-term):** **KV cache** management and reuse, e.g. vLLM's **PagedAttention** for near-zero KV waste, and ChunkKV compression. *(Memory survey)*
- Parametric long-term memory works through fine-tuning or **knowledge editing**. *(Memory survey)*

## Long-term memory pipeline: 4 stages
1. **Construction:** extract and refine raw dialogue into **key-value** (facts, preferences), **graph** (relationships) or **vector** (semantic meaning) form, e.g. MemoryBank's summaries of key events.
2. **Management:** **deduplicate, merge and resolve conflicts** (RMM, LD-Agent, A-MEM). MemoryBank forgets or reinforces memories on an **Ebbinghaus forgetting curve**.
3. **Retrieval:** **SQL** (ChatDB), triplet fuzzy search (RET-LLM), graph (HippoRAG), dense vectors indexed with **FAISS** (MemoryBank).
4. **Usage:** personalized dialogue and recommendation, software development, trading.
*(Memory survey)*

## Frameworks and long context
- **LangChain + vector DB** stores and retrieves large volumes of past interactions. **LangGraph** builds hierarchical memory graphs. *(IBM AI Agent Memory)*
- A **long context window** is an alternative to chunked memory. **Jamba 1.5** offers **256K tokens (about 800 pages)**. Its Mamba layers handle long context "with minimal computational overhead", and each Jamba block fits on one **H100 80 GB**. *(Jamba 1.5)*

## Sources

- [AI Agent Memory | IBM](https://www.ibm.com/think/topics/ai-agent-memory)
- [Understanding the Planning of LLM Agents: A Survey | HTML version](https://arxiv.org/html/2504.15965v1) — link resolves to the paper “From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs”
- [Jamba 1.5 LLMs Leverage Hybrid Architecture](https://developer.nvidia.com/blog/jamba-1-5-llms-leverage-hybrid-architecture-to-deliver-superior-reasoning-and-long-context-handling)
