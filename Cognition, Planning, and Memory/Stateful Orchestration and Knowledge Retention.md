---
subtopic: "5.4"
domain: "5. Cognition, Planning, and Memory"
exam_weight: "10%"
objective: "Manage stateful orchestration to coordinate complex tasks and knowledge retention."
---

# Stateful Orchestration and Knowledge Retention

> **Sub-topic 5.4** · Manage stateful orchestration to coordinate complex tasks and knowledge retention.

## Keeping state during a task
- **System non-parametric short-term memory** is the series of reasoning and action results produced during a task. Right or wrong, these intermediate results guide what happens next. **ReAct** alternates thoughts and actions; **Reflexion** adds dynamic memory and self-reflection. *(Memory survey)*
- **Shared state:** agents and tools track progress, intermediate results and context. It can be **explicit** (`GraphState`, updated by each agent) or **implicit** (`StatefulMemory`). Persisting state beyond a single tool call allows **retries and recovery**. *(Design Considerations)*
- **Checkpointed graphs:** a LangGraph `StateGraph` compiled with `checkpointer=MemorySaver()` can **pause at a breakpoint** (`interrupt_before`) and resume. Edges with conditions decide the next state. *(AI Agents With HITL)*

## Sharing state across agents
- **Memory stream** in multi-agent crews: agents store inputs and outputs, and later agents read them through the task **context parameter**. The stream holds delegations, **timestamps**, tool inputs, action inputs (e.g. generated code) and context. Results from several agents are chained toward the crew's goal. *(arXiv:2502.05439)*
- CrewAI memory includes short-term, long-term, **entity** and **contextual** memory. *(arXiv:2502.05439)*

## Retaining knowledge across sessions
- **Cross-session retrieval** fills in missing information (preferences, relationships) without loading every past session. *(Memory survey)*
- **Management:** deduplicate, merge and resolve conflicts. **A-MEM** builds Zettelkasten-style linked notes. MemoryBank **forgets or reinforces** memories over time. *(Memory survey)*
- **Long-term memory:** permanent storage in databases, knowledge graphs or vectors. **LangGraph** hierarchical memory graphs track dependencies over time. *(IBM AI Agent Memory)*

## NVIDIA tooling
- **NeMo Relay** captures **agent trajectories across tools, models, memory and handoffs** to debug, govern and optimize runs. *(NVIDIA NeMo)*
- The toolkit's run summary reports workflow type and counts of functions, LLMs, embedders, **memory** and retrievers. Its acknowledgements list **Mem0** and **Redis** among supported projects. *(Improve AI Code Generation, Agent Toolkit GitHub)*

## Sources

- [Understanding the Planning of LLM Agents: A Survey | HTML version](https://arxiv.org/html/2504.15965v1) — link resolves to the paper “From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs”
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [AI Agents With Human-in-the-Loop | Medium](https://cobusgreyling.medium.com/ai-agents-with-human-in-the-loop-f910d0c0384b) — listed under Domain 10
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — listed under Domain 1; link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
- [AI Agent Memory | IBM](https://www.ibm.com/think/topics/ai-agent-memory)
- [NVIDIA NeMo](https://www.nvidia.com/en-us/ai-data-science/products/nemo/)
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [NVIDIA NeMo Agent Toolkit | GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit) — listed under Domains 3 and 7
