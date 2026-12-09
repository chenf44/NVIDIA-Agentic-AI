---
subtopic: "5.3"
domain: "5. Cognition, Planning, and Memory"
exam_weight: "10%"
objective: "Engineer planning strategies for sequential and multi-step decision-making."
---

# Multi-Step Planning Strategies

> **Sub-topic 5.3** · Engineer planning strategies for sequential and multi-step decision-making.

## Planning as a formula
- Planning generates an action sequence **p = (a₀ … aₜ) = plan(E, g; Θ, P)**, where E is the environment, g the goal, Θ the LLM parameters and P the prompts. Before LLMs, approaches used symbolic methods (**PDDL**), which needed experts and broke on small errors, or **RL**, which needed many samples. *(Planning survey)*

## Five planning directions (often combined)
| Direction | Idea | Representative works |
|---|---|---|
| **Task decomposition** | Divide and conquer into sub-plans | CoT, ReAct, HuggingGPT |
| **Multi-plan selection** | Generate several plans, then search for the best | **CoT-SC** (self-consistency, majority vote), **ToT** (BFS/DFS over thoughts), **GoT**, LLM-MCTS / RAP (Monte Carlo tree search), LLM A* |
| **External planner-aided** | LLM formalizes the task; a planner solves it | **LLM+P** (PDDL + Fast-Downward), LLM-DP, LLM+PDDL (adds human verification), LLM+ASP (CLINGO); neural planners: CALM, **SwiftSage** (fast DT vs slow LLM thinking) |
| **Reflection and refinement** | Reflect on failure, refine the plan | **Self-Refine**, **Reflexion** (evaluator plus self-reflection, extends ReAct), **CRITIC** (checks with knowledge bases and search), InteRecAgent, LEMA |
| **Memory-augmented** | Retrieve past experience to plan | **RAG memory** (Generative Agents, MemoryBank, **MemGPT**'s RAM/disk tiers, REMEMBER's Q-value table) and **embodied memory** (fine-tuning: CALM, TDT, AgentTuning) |
*(Planning survey)*
- Trade-offs:
  - **Multi-plan selection** explores more, but costs more compute and relies on an LLM to rank plans.
  - **External planners** add completeness, stability and interpretability.
  - **Reflection** helps escape "thought loops", but convergence isn't guaranteed.
  - **RAG memory** is cheap to update but depends on retrieval accuracy.
  - **Fine-tuned memory** holds more but is costly to update. *(Planning survey)*

## How planning is evaluated
- Environments: **interactive games** (Minecraft, ALFWorld, ScienceWorld), **retrieval** (HotPotQA, FEVER, WebShop, Mind2Web, WebArena) and **programming** (AgentBench, MiniWoB++). Most score only the final success rate and assume a single "golden" path. *(Planning survey)*

## Planning in agent implementations
- Planning means ordering actions so they run correctly and efficiently, handle errors, and adapt. **Structured** planning has a fixed order (e.g. data combination after entity extraction); **adaptive** planning chooses actions by reasoning; **hybrid** does both. Good plans build in **retries and alternative paths**. *(Design Considerations)*
- Test-driven coding agent: generate code → run tests → reason about failures → regenerate, until tests pass or `max_iterations` is reached. It's a flow-engineering middle ground between flexible and fully structured agents. *(Improve AI Code Generation)*

## Sources

- [Understanding the Planning of LLM Agents: A Survey | arXiv:2402.02716](https://arxiv.org/abs/2402.02716) — abstract page only
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
