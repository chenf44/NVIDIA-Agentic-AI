---
subtopic: "3.2"
domain: "3. Evaluation and Tuning"
exam_weight: "13%"
objective: "Compare agent performance across tasks and datasets."
---

# Comparing Agent Performance

> **Sub-topic 3.2** · Compare agent performance across tasks and datasets.

## Setting up fair comparisons
- **Fixed offline datasets** with ground truth make version-to-version comparisons repeatable. Mix small smoke tests with larger sets. *(MS Production Patterns)*
- **Online comparison:** shadow tests and **A/B tests**, where a new agent version runs in parallel with the old one on live traffic. *(MS Production Patterns)*
- **Swap one component at a time:** in the NeMo Agent Toolkit, the config defines the whole workflow. Swapping LLMs or tools in the config and rerunning the evaluation harness gives side-by-side results without code changes. *(Improve AI Code Generation)*
- **LangSmith** integration in the toolkit supports evaluation experiments and **comparing outcomes**, plus managing prompt versions across development and production. *(Agent Toolkit GitHub)*

## Dimensions to compare
| Dimension | How to measure |
|---|---|
| Accuracy | Automated checks, eval scores, success/failure labels per trace |
| Latency | Per task and per step via tracing (e.g. a 20-second run sped up by a faster model or parallel calls) |
| Cost | Per run; tokens and API calls (e.g. is a fifth LLM call worth a marginal gain?) |
| Errors | API errors and failed tool calls |
| User feedback | Explicit ratings and implicit signals |
*(MS Production Patterns)*

## Comparing models for the same task
- **SLMs vs larger models:** build an evaluation system to compare them on your use case. Use SLMs for simple tasks (intent classification, parameter extraction) and larger models for complex reasoning. *(MS Production Patterns)*
- In the code-generation example, **three models** play different roles (Qwen coder, DeepSeek-R1 reasoner, Llama 3.3 70B supervisor), and any of them can be swapped through the config. *(Improve AI Code Generation)*

## Watching for change over time
- **Log actions and decisions over time** to spot unusual patterns that may signal **data drift or model degradation**. Monitor availability, task speed and output accuracy. *(Oracle)*

## Coverage gap

- None of the readings cover statistical methods for comparing agents (significance testing, benchmark suites) or comparing across datasets beyond the A/B and offline-set practices described.
- Filled in **Beyond the Guide** (outside the guide's readings): [Comparing Agents with Statistics](../Beyond%20the%20Guide/Comparing%20Agents%20with%20Statistics.md)

## Sources

- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/)
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [NVIDIA NeMo Agent Toolkit | GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
- [Agentic AI: The Next Big Thing in Artificial Intelligence | Oracle](https://www.oracle.com/artificial-intelligence/agentic-ai/)
