---
subtopic: "1.2"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Implement reasoning and action frameworks (e.g., ReAct)."
---

# Reasoning and Action Frameworks

> **Sub-topic 1.2** · Implement reasoning and action frameworks (e.g., ReAct).

## The ReAct cycle
- Custom prompts let an agent follow **Thought → Action → Action Input → Observation → Final Answer**. *(Design Considerations)*
- In LangChain, the `ZERO_SHOT_REACT_DESCRIPTION` agent uses this cycle to decide **which tool to call**, based on the input and what it has observed so far, so it adapts to new scenarios **without retraining**. *(Design Considerations)*
- Worked example. Thought: "I need to create an NER chain for the column names." Action: call the `ChainCreation` tool. Action Input: column descriptions such as `{"CustomerName": "<Name of customer>", ...}`. Observation: an NER chain ready to use. *(Design Considerations)*
- Agents decide what to do; tools do the work. That split keeps each piece modular. *(Design Considerations)*

## Where ReAct sits among planning techniques
- In the general agent model (agent core, memory, tools, planning module), the **planning module** combines **task decomposition** with **reflection or critique**. **ReAct, Reflexion, Chain of Thought and Graph of Thought** strengthen planning through reflective or evidence-based reasoning. *(arXiv:2502.05439)*
- Agentic systems run a continuous cycle: **goal identification → planning and reasoning → action execution → memory update → feedback reflection**. *(Agentic NeMo)*
- In NeMo's layered design, the **Planning and Reasoning Layer** uses chain-of-thought prompting and task decomposition to produce structured multi-step plans instead of one-shot answers. The **Tool-Execution Engine** then calls APIs, queries databases, triggers workflows or generates documents, choosing tools as the context changes. *(Agentic NeMo)*

## Three ways to wire it
| Design | How tools are chosen | Strengths | Limits |
|---|---|---|---|
| Class-based agents in a fixed sequence | Hard-coded order | Transparent, easy to debug | Not adaptive; no reasoning-based tool selection |
| LangChain tools + ReAct agent | Chosen by reasoning at run time | Very flexible; handles new inputs | Depends on LangChain; harder to debug |
| Hybrid | Fixed agent order; ReAct picks tools | Transparency plus flexibility | Complexity of mixing static and dynamic parts |
*(Design Considerations)*

## ReAct in the NeMo Agent Toolkit
- Set `workflow: _type: react_agent` to use the built-in ReAct agent, described as an agent that "reasons" and "acts". It takes `tool_names`, `llm_name` and `verbose`. *(Agent Toolkit overview)*
- Use `parse_agent_response_max_retries: 3` (overview example) or `retry_parsing_errors: true` (code-generation example) to handle unparseable agent output. *(Agent Toolkit overview, Improve AI Code Generation)*
- The docs list other agent types: Reasoning, ReWOO, Router, Tool Calling, and Parallel and Sequential Executors. *(Agent Toolkit overview)*
- Real log from the code-generation example: `Thought: To solve this problem…` → `Action: code_gen_tool` → `Action Input: {"problem_statement": …}` → tool output → `Thought: … the unit tests have passed` → `Final Answer: …`. *(Improve AI Code Generation)*
- The ReAct **supervisor** can manage other agents (research, error localization, test generation) and launch them asynchronously. *(Improve AI Code Generation)*

## Tool-calling variant (customer-service blueprint)
- A **LangGraph** agent plans how to handle complex queries and solves them recursively. It uses the **tool-calling** feature of the **Llama 3.1 70B Instruct NIM** to pull from structured and unstructured sources, then generates the answer. *(Three Building Blocks)*

## Sources

- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea)
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — listed under Domains 2, 3, 7 and 10; now the NeMo Agent Toolkit docs
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/)
