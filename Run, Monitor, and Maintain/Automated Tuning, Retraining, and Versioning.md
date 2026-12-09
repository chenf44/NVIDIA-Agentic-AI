---
subtopic: "8.4"
domain: "8. Run, Monitor, and Maintain"
exam_weight: "7%"
objective: "Implement automated tuning, retraining, and versioning in production."
---

# Automated Tuning, Retraining, and Versioning

> **Sub-topic 8.4** · Implement automated tuning, retraining, and versioning in production.

## When to update a model
- **Data drift:** as the real world and the business context change, "it is time to update your machine learning model". *(NVIDIA Monitoring Guide)*
- **Model drift:** predictive power decays; detect it with statistical tests and performance monitoring. *(NVIDIA Monitoring Guide)*
- A real-time view of live performance tells stakeholders **when to update** the model. *(NVIDIA Monitoring Guide)*
- **SageMaker Model Monitor** alerts on quality deviations so you can **retrain, audit upstream systems or fix quality issues**. *(NVIDIA Monitoring Guide)*
- **Start monitoring in development**, not only after deployment, and track metrics and logs from the first experiments. *(NVIDIA Monitoring Guide)*

## Guards before acting on data
- **Data validation thresholds** decide when to **pause the model or use a fallback**, e.g. too many missing features; the threshold depends on the cost of an error. *(TDS Monitoring)*
- Rank features by **importance or Shapley values**. Missing critical features block the run; missing auxiliary ones are logged and investigated with the data owner. *(TDS Monitoring)*
- Losing data at the source can mean **permanently losing future retraining data**, so catch it early. *(TDS Monitoring)*

## Versioning
- Track the **model version** running in production, with its history and predictions. *(NVIDIA Monitoring Guide)*
- Monitor the **model pipeline's dependencies**, which can make a model fail in production. *(NVIDIA Monitoring Guide)*

## Coverage gap

- None of the Domain 8 readings describe automated retraining pipelines or model registries. Related material from other domains: the data flywheel (10.2), NeMo RL post-training (5.5) and the Agent Toolkit optimizer and RL fine-tuning (7.3).
- Filled in **Beyond the Guide** (outside the guide's readings): [CI/CD, Model Registry, and Retraining](../Beyond%20the%20Guide/CI-CD%2C%20Model%20Registry%2C%20and%20Retraining.md)

## Sources

- [A Guide to Monitoring Machine Learning Models in Production | NVIDIA](https://developer.nvidia.com/blog/a-guide-to-monitoring-machine-learning-models-in-production)
- [Monitoring Machine Learning Models in Production: How to Track Data Quality and Integrity](https://towardsdatascience.com/monitoring-machine-learning-models-in-production-how-to-track-data-quality-and-integrity-391435c8a299/)
