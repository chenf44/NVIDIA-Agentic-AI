---
subtopic: "1.3"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Configure agent-to-agent communication protocols for collaboration."
---

# Agent-to-Agent Communication

> **Sub-topic 1.3** · Configure agent-to-agent communication protocols for collaboration.

## How agents exchange work
- Agents **share information and pass results** to each other while an orchestrator checks and manages their actions. Each agent's contribution is combined into a final result. *(Multi-Agent Systems)*
- Each agent can have its own **instructions, tools, memory and access permissions**. Depending on the design, agents work **in sequence, in parallel, or by asking other agents for help**. *(Multi-Agent Systems)*
- Before wiring agents together, define each agent's role, tools, permissions and information needs, and decide **how agents communicate** and how orchestration manages dependencies. *(Multi-Agent Systems)*

## Interoperability
- Agents built with **different frameworks** can work together if they exchange information through **compatible interfaces or protocols**. Each agent can then use the framework that best fits its role, at the cost of more integration and governance work. *(Multi-Agent Systems)*
- **Decentralized** orchestration needs sophisticated communication protocols. **Federated** orchestration, which spans organizations, depends on interoperability and **shared standards**. *(Multi-Agent Systems)*

## Collaboration mechanisms (CrewAI, financial crews)
- **Cooperation** in CrewAI means agents **share information, delegate tasks and give each other feedback**. *(arXiv:2502.05439)*
- It works through three mechanisms: **information sharing** (keeping every agent informed), **task assistance** (asking a specialist agent for help) and **resource allocation** (sharing out compute). *(arXiv:2502.05439)*
- Collaboration structures: **horizontal** (peers, no hierarchy; agents with opposing goals negotiate or debate), **hierarchical** (a leader directs followers), **nested** (both), and **dynamic** (structures that change at run time). *(arXiv:2502.05439)*
- **Knowledge transfer through a memory stream:** agents store their inputs and outputs, and later agents read them through the Task module's **context parameter**. The memory stream holds task delegations in natural language, **execution timestamps**, and the information the collaborating agent needs. *(arXiv:2502.05439)*
- Patterns from the paper's literature review: debate with a **moderator** that wraps up; **Addition-by-Subtraction** (one agent extracts, another removes redundancy and gives feedback); **Trilateral** (Action, Critique and Judge agents). *(arXiv:2502.05439)*

## Hand-offs in a pipeline (fraud detection)
- Agent 1 adds context → Agent 2 scores deviations from the user's profile → Agent 3 **fuses Agent 2's scores and flags** with industry risk signals into a human-readable rationale → Agent 4 **cites Agent 3's rationale** in an audit explanation → Agent 5 decides → Agent 6 feeds feedback back into each agent's prompts and weights. *(Catch Me If You Can)*

## Protocols in NVIDIA tooling
- **A2A:** the NeMo Agent Toolkit can act as an A2A **client** that delegates tasks to remote A2A agents, or as an A2A **server** that publishes workflows as discoverable A2A agents. *(Agent Toolkit overview)* The README describes this as building distributed agent teams with authentication. *(Agent Toolkit GitHub)*
- **MCP:** as an MCP client it uses tools from remote MCP servers; it can also publish tools through its MCP server runtime or a FastMCP server. *(Agent Toolkit overview)*
- **Function descriptions matter:** every agent or tool is registered as a callable function (`yield FunctionInfo.from_fn(..., description=...)`). A detailed, accurate description is "critical" for agents to work with each other. *(Improve AI Code Generation)*

## Sources

- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/)
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
- [Catch Me If You Can: A Multi-Agent Framework for Financial Fraud Detection](https://medium.com/@mariaprokofieva/catch-me-if-you-can-a-multi-agent-framework-for-financial-fraud-detection-03faa7caba7c)
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — listed under Domains 2, 3, 7 and 10; now the NeMo Agent Toolkit docs
- [NVIDIA NeMo Agent Toolkit | GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit) — listed under Domains 3 and 7
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
