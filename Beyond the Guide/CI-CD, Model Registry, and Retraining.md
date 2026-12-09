---
type: "beyond-the-guide"
related_subtopics: ["4.2", "8.4"]
---

# CI/CD, Model Registry, and Retraining

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [4.2 MLOps, CI-CD, and Governance](../Deployment%20and%20Scaling/MLOps%2C%20CI-CD%2C%20and%20Governance.md) · [8.4 Automated Tuning, Retraining, and Versioning](../Run%2C%20Monitor%2C%20and%20Maintain/Automated%20Tuning%2C%20Retraining%2C%20and%20Versioning.md)

## CI, CD and CT
- ML systems add **continuous training (CT)** to software CI/CD. *(Google Cloud MLOps)*
- Maturity levels: **level 0** manual process; **level 1** automated ML pipeline enabling continuous training; **level 2** full CI/CD automation of the pipelines themselves. *(Google Cloud MLOps)*

## Model registry
- A registered model has versions, **aliases** and tags. An alias is a mutable named pointer to one version, e.g. `models:/MyModel@champion`. *(MLflow Model Registry)*
- To change what production serves, reassign the `champion` alias to another version; **rollback** is pointing it back. *(MLflow Model Registry)*

## Applying this to agents *(general knowledge)*
- Version more than weights: **prompts, tool schemas, guardrail configs, retrieval index and embedding model** all change behaviour.
- CI pipeline: unit tests on tools → offline eval suite (see [Comparing Agents with Statistics](Comparing%20Agents%20with%20Statistics.md)) → safety tests → deploy behind a canary.
- Retraining triggers: drift in inputs, falling online metrics, accumulated user feedback (the data flywheel), or a new base model.

## Exam angle
- "Roll back a bad release instantly" → alias/pointer switch in a registry, not a rebuild.
- "Automatically retrain when new labelled data arrives" → MLOps level 1 (continuous training).

## Sources

- [MLOps: Continuous delivery and automation pipelines in machine learning (Google Cloud)](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry)
