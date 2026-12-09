---
subtopic: "1.6"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Apply logic trees, prompt chains, and stateful orchestration for multi-step reasoning."
---

# Logic Trees, Prompt Chains, and Stateful Orchestration

> **Sub-topic 1.6** · Apply logic trees, prompt chains, and stateful orchestration for multi-step reasoning.

## Shared state
- Agents and tools rely on a **shared state** to track progress, intermediate results and workflow context. *(Design Considerations)*
- **Explicit state:** in a structured system, a `GraphState` object holds variables such as `column_names`, `chain` and `metadata`, and each agent updates it by hand. **Implicit state:** dynamic systems use a memory class (`StatefulMemory`) that stores, updates and retrieves state for the tools. *(Design Considerations)*
- **Persistence** keeps state beyond a single tool call, which allows **retries and error recovery**. Dynamic state handles errors more naturally; static systems need explicit error-handling logic. *(Design Considerations)*

## Graph-based orchestration (LangGraph)
- LangGraph is a **graph-based orchestration framework**. **Nodes** are tasks or steps, and **edges** link nodes, optionally with conditions that decide where the state goes next. *(AI Agents With HITL)*
- Minimal example: `StateGraph(State)` → `add_node` × 3 → `add_edge(START, "step_1")` … `add_edge("step_3", END)` → `compile(checkpointer=MemorySaver(), interrupt_before=["step_3"])`. The **checkpointer** saves state so the graph can **pause and resume**. *(AI Agents With HITL)*
- Code-generation graph with a conditional edge:
  - `code_generation` → `run_unit_test` → `should_continue` → `end` or `debug` → back to `code_generation`.
  - Nodes can be autonomous agents, tool calls or anything else. Here, Qwen writes the code, a sandbox runs the tests, and DeepSeek-R1 debugs. *(Improve AI Code Generation)*
- **Flow engineering** sits between a fully flexible agent and a fixed pipeline: you define **states and transitions**, and an agent or tool runs inside each state. *(Improve AI Code Generation)*

## Prompt chains
- `ChainCreationAgent` uses LangChain and a local LLM to build a chain for named-entity recognition. `EntityExtractionAgent` then **applies that chain** to the review text. *(Design Considerations)*
- The fraud pipeline is a chain in which each agent's output feeds the next (Agent 2's scores → Agent 3's rationale → Agent 4's explanation → Agent 5's decision). Agent 6 tunes each agent's prompts from feedback. *(Catch Me If You Can)*
- ChatDev's **chat chain** splits tasks into smaller subtasks so agents can collaborate. *(arXiv:2502.05439)*

## Decision points
- Fraud Agent 5 makes a weighted decision: risk score, confidence thresholds, customer tier and historical false-positive rate lead to **approve, soft decline (OTP), hard block or manual review**. *(Catch Me If You Can)*
- Multi-agent workflows can include **human touchpoints, decision trees and parallel workstreams**. *(Multi-Agent Systems)*

## Multi-step memory
- The Memory and Context Engine records **task progress and intermediate outputs** so the agent can refer to earlier steps mid-task. *(Agentic NeMo)*

## Coverage gap

- None of the readings teach logic trees as a reasoning technique. The only mentions are Graph of Thought (named in arXiv:2502.05439) and decision trees as one part of a multi-agent workflow (NVIDIA glossary).
- Filled in **Beyond the Guide** (outside the guide's readings): [Logic Trees and Tree-Search Reasoning](../Beyond%20the%20Guide/Logic%20Trees%20and%20Tree-Search%20Reasoning.md)

## Sources

- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [AI Agents With Human-in-the-Loop | Medium](https://cobusgreyling.medium.com/ai-agents-with-human-in-the-loop-f910d0c0384b) — listed under Domain 10
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [Catch Me If You Can: A Multi-Agent Framework for Financial Fraud Detection](https://medium.com/@mariaprokofieva/catch-me-if-you-can-a-multi-agent-framework-for-financial-fraud-detection-03faa7caba7c)
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/)
- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea)
