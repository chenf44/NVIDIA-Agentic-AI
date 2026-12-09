---
subtopic: "3.1"
domain: "3. Evaluation and Tuning"
exam_weight: "13%"
objective: "Implement evaluation pipelines and task benchmarks to measure performance."
---

# Evaluation Pipelines and Benchmarks

> **Sub-topic 3.1** · Implement evaluation pipelines and task benchmarks to measure performance.

## Why evaluate continuously
- Agents are **non-deterministic** and change through updates or model drift. Without regular evaluation you can't tell whether an agent has regressed. *(MS Production Patterns)*
- Observability gives you the data; **evaluation** analyses it, plus tests, to judge how well the agent performs and how to improve it. *(MS Production Patterns)*

## Offline evaluation
- Run the agent on **curated test datasets with known correct outputs**, e.g. 100 math word problems with known answers. *(MS Production Patterns)*
- It's done during development and **can run in CI/CD pipelines** to check improvements and catch regressions. It's repeatable and gives clear accuracy because ground truth exists. *(MS Production Patterns)*
- Main risk: the test set falls out of date. Keep adding **new edge cases** from the real world. Use both **small "smoke test" sets** for quick checks and **larger sets** for broader metrics. *(MS Production Patterns)*
- Start with offline evaluation: it's "the minimum necessary step before deploying any agent". *(MS Production Patterns)*

## Online evaluation
- Monitor live traffic for success rates, user satisfaction and similar metrics. It catches **model drift** and unexpected queries. *(MS Production Patterns)*
- Methods: implicit and explicit **user feedback**, **shadow tests**, and **A/B tests** (new version runs beside the old one). The challenge is getting reliable labels for live interactions. *(MS Production Patterns)*

## The evaluation loop
**evaluate offline → deploy → monitor online → collect new failure cases → add to offline dataset → refine agent → repeat** *(MS Production Patterns)*

## What to score
- **Accuracy:** first define what success means for the agent, then track it with automated checks, eval scores or **"succeeded/failed" labels on traces**. *(MS Production Patterns)*
- **Automated evaluators:** an **LLM-as-judge** scores helpfulness and accuracy; **RAGAS** evaluates RAG agents; **LLM Guard** detects harmful language and prompt injection. *(MS Production Patterns)*
- Also track latency, cost per run, request errors and user feedback. Combined, these give the best picture of agent health. *(MS Production Patterns)*

## Benchmarks and KPIs over the lifecycle
- **Architect for robustness:** set performance **benchmarks and metrics spanning the lifecycle**, from training to implementation to live operation. Include security, compliance and quality reviews. Keep monitoring even when KPIs are met, and plan for failure points. *(Oracle)*

## Evaluation in NVIDIA tooling
- The NeMo Agent Toolkit **Evaluation System** validates and maintains accuracy with a suite of **offline evaluation** tools. *(Agent Toolkit GitHub)*
- The **evaluation harness** lets you define a set of **expected outputs**, then test different models, tools and workflows by **editing the config file**. Run it with `aiq eval`. *(Improve AI Code Generation)*
- **LangSmith** integration supports evaluation experiments, comparing outcomes, and managing prompt versions. *(Agent Toolkit GitHub)*

## Sources

- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/)
- [Agentic AI: The Next Big Thing in Artificial Intelligence | Oracle](https://www.oracle.com/artificial-intelligence/agentic-ai/)
- [NVIDIA NeMo Agent Toolkit | GitHub](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
