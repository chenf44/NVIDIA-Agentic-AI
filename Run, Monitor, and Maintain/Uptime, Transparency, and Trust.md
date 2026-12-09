---
subtopic: "8.5"
domain: "8. Run, Monitor, and Maintain"
exam_weight: "7%"
objective: "Ensure continuous uptime, transparency, and trust in live deployments."
---

# Uptime, Transparency, and Trust

> **Sub-topic 8.5** · Ensure continuous uptime, transparency, and trust in live deployments.

## Uptime
- Operational monitoring covers **system reliability (uptime)**, latency, IO, memory and disk, and **auditability**. *(NVIDIA Monitoring Guide)*
- Monitoring "is not a one-time action". A weak monitoring system leaves (1) poor models in production unsupervised, (2) models that no longer deliver value, and (3) bugs that grow over time. *(NVIDIA Monitoring Guide)*
- A service can be **up while the model isn't**, or it can quietly rely on a **fallback** such as a business rule. Track **model call counts** and requests vs responses. *(TDS Monitoring)*
- Batch models give you room to rerun after a pipeline fix. **High-load streaming** models (e-commerce, gaming, banking) multiply the impact of data problems. *(TDS Monitoring)*

## Silent failures that erode trust
- A **corrupted source can still deliver data**, e.g. a broken temperature sensor repeating its last value. Monitor for unusual constant values and patterns. *(TDS Monitoring)*
- Data quality monitoring is "the first line of defense" and a basic health check like latency or memory. It also reveals **abandoned or unreliable data sources**. *(TDS Monitoring)*

## Transparency and audit
- Evaluation sits inside an **observability framework**. It checks that agents act as designers intended, follow ethical principles, avoid harmful or unsafe behaviour, keep **predictable and verifiable outputs**, and **resist manipulation**. *(IBM Agent Evaluation)*
- Developers need the **"why"** behind agent decisions. Evaluate intermediate actions (database queries, API calls) separately, even when the final output is text. *(IBM Agent Evaluation)*
- Use Portkey **tags** to track and **audit** each user interaction. Trace IDs link every call behind a request, and **user feedback** can be attached. *(LangChain + Portkey)*

## Sources

- [A Guide to Monitoring Machine Learning Models in Production | NVIDIA](https://developer.nvidia.com/blog/a-guide-to-monitoring-machine-learning-models-in-production)
- [Monitoring Machine Learning Models in Production: How to Track Data Quality and Integrity](https://towardsdatascience.com/monitoring-machine-learning-models-in-production-how-to-track-data-quality-and-integrity-391435c8a299/)
- [What Is AI Agent Evaluation? | IBM](https://www.ibm.com/think/topics/ai-agent-evaluation)
- [Log, Trace, and Monitor (LangChain + Portkey)](https://python.langchain.com/docs/integrations/providers/portkey/logging_tracing_portkey/) — redirects to docs.langchain.com
