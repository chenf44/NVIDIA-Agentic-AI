---
subtopic: "7.3"
domain: "7. NVIDIA Platform Implementation"
exam_weight: "7%"
objective: "Optimize workflows with the NVIDIA NeMo Agent Toolkit."
---

# NeMo Agent Toolkit Workflow Optimization

> **Sub-topic 7.3** · Optimize workflows with the NVIDIA NeMo Agent Toolkit.

## Naming and status
- The guide's **Agent Intelligence Toolkit** (AIQ toolkit, `aiq` CLI) is now the **NeMo Agent Toolkit** (`nvidia-nat`, `nat` CLI). *(Agent Toolkit overview, Improve AI Code Generation)*
- The docs say it was **deprecated in October 2026, with end of life by the end of 2026**. The GitHub README now says it **has reached end of life** and no longer takes contributions. Migration targets: **NeMo Relay** (observability, middleware, governance), **NeMo Helix** (one CLI for evaluation, optimization and hardening) and **NeMo Fabric** (one interface for agent harnesses). *(Agent Toolkit overview, Agent Toolkit GitHub, NVIDIA NeMo)*

## Features
| Feature | What it does |
|---|---|
| Framework-agnostic | Works alongside LangChain, LlamaIndex, CrewAI, Semantic Kernel, Google ADK and plain Python without replatforming |
| Reusability | Every agent, tool and workflow is a **function call** |
| **Profiling** | Workflow → agent → tool → **token**; input/output tokens, timings, bottlenecks |
| **Observability** | LangSmith, Phoenix, Weave, Langfuse, OpenTelemetry |
| **Evaluation** | Offline evaluation tools |
| **Optimizer** | Automatic hyper-parameter and prompt search |
| **RL fine-tuning** | Train workflow-specific knowledge into the model |
| **Dynamo** (experimental) | Runtime intelligence: per-request latency sensitivity → cache control, load-aware routing, priority serving |
| **Agent Performance Primitives** | Parallel execution, speculative branching, node-level priority routing |
| Protocols | **MCP** client and server (incl. FastMCP); **A2A** client and server with authentication |
| UI | Chat UI to interact, visualize and debug |
*(Agent Toolkit overview, Agent Toolkit GitHub)*

## Workflow and config
- Install: `pip install nvidia-nat` (extras like `[langchain]`). Set `NVIDIA_API_KEY` from build.nvidia.com. Run: `nat run --config_file workflow.yml --input "..."`. *(Agent Toolkit GitHub)*
- `workflow.yml`: `functions` (tools), `llms` (e.g. `_type: nim`, `temperature`, `chat_template_kwargs.enable_thinking`), `workflow` (`_type: react_agent`, `tool_names`, `llm_name`, `parse_agent_response_max_retries`). *(Agent Toolkit overview)*
- Optimizing means **editing config**: swap LLMs, add functions and rerun `aiq eval` against expected outputs. Use the **workflow profiler**, **parallel tool calling** and Dynamo integration, and deploy with `aiq serve`. *(Improve AI Code Generation)*
- In AI-Q, the toolkit provides **stateless REST APIs**, telemetry in **OpenTelemetry format**, and a profiler for tokens, response timings and latency per agent and tool, used for "workflow-specification forecasting". Pair it with the **data flywheel blueprint** to collect feedback and optimize models. *(AI-Q blueprint)*
- Results reported: Pangaea Data reached **98% retrieval accuracy** and cut configuration time from weeks to days; Therapyside's Maia saves clinicians up to **22 minutes per patient per day**. *(AI-Q blueprint)*
- Tutorials: Customize a Workflow, Add Tools to a Workflow, Create a New Tool and Workflow, Build a Demo Agent Workflow Using Cursor Rules. *(Agent Toolkit Tutorials)*

## Sources

- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — now the NeMo Agent Toolkit docs
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [NVIDIA NeMo Agent Toolkit | GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
- [NVIDIA NeMo](https://www.nvidia.com/en-us/ai-data-science/products/nemo/) — listed under Domain 5
- [AI Agents Blueprint: Designing Foundation Models and Agents for the Next Wave of AI](https://blogs.nvidia.com/blog/ai-agents-blueprint/) — redirects to the NVIDIA blog post on the AI-Q blueprint
- [NVIDIA Agent Intelligence Toolkit Tutorials](https://docs.nvidia.com/aiqtoolkit/latest/tutorials/index.html) — listed under Domain 3; page lists tutorial titles only
