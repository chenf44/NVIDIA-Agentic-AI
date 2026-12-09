---
subtopic: "8.1"
domain: "8. Run, Monitor, and Maintain"
exam_weight: "5%"
objective: "Define monitoring dashboards and reliability metrics."
---

# Monitoring Dashboards and Reliability Metrics

> **Sub-topic 8.1** · Define monitoring dashboards and reliability metrics.

## Why ML monitoring differs from software monitoring
- System behaviour depends on **data, model and code**. ML adds **entanglement** ("changing anything changes everything") and **configuration** risk: a wrong but valid output raises no exception. *(NVIDIA Monitoring Guide)*
- **Responsibility challenge:** data scientists care about functional objectives, engineers about operational ones. Agree on shared definitions. *(NVIDIA Monitoring Guide)*

## What to put on the dashboard
| Level | Category | Metrics |
|---|---|---|
| **Functional** | Input data | **Data quality** (types, schema changes, lost data); **data drift** (shifts in feature statistics vs training) |
| | Model | **Model drift** (decay in predictive power; use statistical tests); **version** (right model running; history and predictions) |
| | Output | **Ground truth** where available (e.g. ad clicks); otherwise **prediction drift** (e.g. a sudden jump in fraud flags) |
| **Operational** | System | **Memory, latency, CPU/GPU use** |
| | Pipelines | Data pipeline and model pipeline (dependencies) health |
| | Costs | Spending vs budget; cloud budget alerts |
| | Other (engineer view) | IO/disk, **uptime**, **auditability** |
*(NVIDIA Monitoring Guide)*

## Agent-specific metrics (IBM)
| Group | Metrics |
|---|---|
| Task-specific | LLM-as-a-judge quality; **BLEU, ROUGE** (cheaper text comparisons) |
| Functional | **Success rate / task completion**, **error rate**, **cost** (tokens, compute), **latency** |
| Ethical | **Prompt-injection vulnerability**, **policy adherence rate**, **bias and fairness score** |
| Interaction | **CSAT**, engagement rate, conversational flow, task completion rate |
| Function calling (rule-based) | Wrong function name, missing parameters, wrong value type, disallowed values, **hallucinated parameter** |
| Function calling (LLM-judged) | Parameter value grounding, unit transformation |
*(IBM Agent Evaluation)*

## Basic health check: model call counts
- Track the **number of model responses** against the normal usage pattern. A drop to zero overnight signals an outage. Track **requests vs responses** separately to tell "not asked" from "failed to answer" or "fell back to a static rule". *(TDS Monitoring)*

## Tooling
- **Prometheus** scrapes real-time metrics into a time-series store and handles alerting. **Grafana** visualizes them as dashboards with alerts. **Triton** exports GPU/CPU, memory and latency in Prometheus format to help **scale and load-balance to meet SLAs**. Also named: **Evidently AI** and **Amazon SageMaker Model Monitor**. *(NVIDIA Monitoring Guide)*
- **Portkey** logs every request with timestamp, model name, **total cost**, request time and request/response JSON, viewable on its dashboard. *(LangChain + Portkey)*

## Sources

- [A Guide to Monitoring Machine Learning Models in Production | NVIDIA](https://developer.nvidia.com/blog/a-guide-to-monitoring-machine-learning-models-in-production)
- [What Is AI Agent Evaluation? | IBM](https://www.ibm.com/think/topics/ai-agent-evaluation)
- [Monitoring Machine Learning Models in Production: How to Track Data Quality and Integrity](https://towardsdatascience.com/monitoring-machine-learning-models-in-production-how-to-track-data-quality-and-integrity-391435c8a299/)
- [Log, Trace, and Monitor (LangChain + Portkey)](https://python.langchain.com/docs/integrations/providers/portkey/logging_tracing_portkey/) — redirects to docs.langchain.com
