---
subtopic: "3.5"
domain: "3. Evaluation and Tuning"
exam_weight: "13%"
objective: "Analyze evaluation results to guide targeted optimization."
---

# Analyzing Evaluation Results

> **Sub-topic 3.5** · Analyze evaluation results to guide targeted optimization.

## Make the agent inspectable
- **Traces** cover a whole task (e.g. one user query); **spans** cover single steps (an LLM call, a retrieval). Without them an agent is a **"black box"**; with them it's a **"glass box"**. *(MS Production Patterns)*
- Instrument with **OpenTelemetry** (the industry standard for LLM observability). Add **manual spans** with custom attributes such as `user_id`, `session_id` and `model_version` (e.g. Langfuse `start_span`). *(MS Production Patterns)*
- What traces give you: **root-cause analysis** across multiple LLM calls and tools, **finding slow or costly** operations, an **audit trail** for safety reviews (prompt injection, harmful content, PII), and data for improvement. *(MS Production Patterns)*

## From symptom to fix
| Symptom in results | Targeted fix |
|---|---|
| Inconsistent task performance | Clarify the prompt and objectives; split into subtasks across agents |
| Continuous loops | Clear termination conditions; a reasoning-specialized larger model |
| Tool calls performing poorly | Validate tool output outside the agent; refine parameters, prompts and names |
| Multi-agent inconsistency | Specific, distinct prompts per agent; a routing or controller agent |
| Unexpected cost spikes | Look for bugs causing API loops; consider SLMs, routing and caching |
*(MS Production Patterns)*

## Profiling for bottlenecks (NVIDIA)
- The toolkit **profiler** covers workflows from agent level **down to individual tokens** to find bottlenecks and **analyse token efficiency**. *(Agent Toolkit GitHub)*
- Observability integrations: **LangSmith, Phoenix, Weave, Langfuse**, plus OpenTelemetry-compatible systems. *(Agent Toolkit overview)*
- The code-generation tutorial uses the **workflow profiler** together with Phoenix and the OpenTelemetry Collector. *(Improve AI Code Generation)*

## Analysis practices
- **Explainability:** make conclusions explainable so teams can see how and why decisions were made. This supports model improvement and troubleshooting when goals aren't met. *(Oracle)*
- Match monitoring **depth and frequency** to how critical the agent is. Use **multidisciplinary review** to reduce blind spots. *(Oracle)*
- Early agent tasks should be **low risk and easy to fix**. Monitor new agents "like a new employee" until results are consistently correct. *(Oracle)*
- Use **readiness assessments** (data quality, leadership alignment, AI literacy, governance) to target gaps. Learn from **successful pilots** and scale autonomy gradually. *(CapTech)*

## Sources

- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/)
- [NVIDIA NeMo Agent Toolkit | GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — now the NeMo Agent Toolkit docs
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [Agentic AI: The Next Big Thing in Artificial Intelligence | Oracle](https://www.oracle.com/artificial-intelligence/agentic-ai/)
- [Navigating the Challenges: 5 Common Pitfalls in Agentic AI Adoption | CapTech](https://www.captechconsulting.com/articles/navigating-the-challenges-5-common-pitfalls-in-agentic-ai-adoption)
