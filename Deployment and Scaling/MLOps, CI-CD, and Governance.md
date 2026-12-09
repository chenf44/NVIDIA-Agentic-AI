---
subtopic: "4.2"
domain: "4. Deployment and Scaling"
exam_weight: "13%"
objective: "Apply MLOps practices for continuous integration and continuous delivery (CI/CD) workflows, monitoring, and governance."
---

# MLOps, CI-CD, and Governance

> **Sub-topic 4.2** · Apply MLOps practices for continuous integration and continuous delivery (CI/CD) workflows, monitoring, and governance.

## Governance by design (AI Factory)
- Core layers named in the reference design include **Workloads, AI Platform, Platform Services, Cloud-Native Platform, Governance and Assurance, Operations**, and the Enterprise Hardware Reference Architecture foundation. *(Agentic AI in the Factory)*
- **Phase completion checkpoints:**
| Phase | Minimum evidence | Approver |
|---|---|---|
| Workload definition | Outcomes, data paths, service objectives, constraints | Business and workload owners |
| Profile and capabilities | Selected changes, affected interfaces, risks, non-goals | Architecture, security, industry reviewers |
| Provisional hardware | Reference architecture family, scale, facility envelope, open OEM choices | Infrastructure architecture owner |
| Implementation confirmation | Release-specific compatibility, support paths, exception list | Platform and service owners |
| Final design | Decision record, responsibility map, operational plan, approvals, review date | Deployment decision authority |
*(Agentic AI in the Factory)*
- **Decision record** for every deployment: workload and service objectives; hardware and scale; core-layer decisions and owners; applied capability designs and profile; implementation choices and support sources; **trust boundaries, identities, data paths and policy enforcement points**; **operations, incident, upgrade, rollback, backup and recovery ownership**; open risks, exceptions and review dates. *(Agentic AI in the Factory)*
- The design doesn't establish regulatory authorization or product support. Check those with the responsible organization. *(Agentic AI in the Factory)*

## Delivery mechanics
- Kubernetes **automates rollouts and rollbacks** to a desired state, monitors container health, **restarts failed containers**, and stores passwords and keys safely. *(Kubernetes Glossary)*
- **Declarative configuration** describes connections between services. Containers give **repeatable, reproducible pipelines** for processing, feature extraction and testing. **Kubeflow** streamlines ML workflows on Kubernetes. *(Kubernetes Glossary)*
- **Istio** (service mesh) adds load balancing, service-to-service authentication, monitoring, retries, failovers, **fault injection**, rate limits and quotas without changing service code. *(Kubernetes Glossary)*
- **Helm** charts package deployments: `chart.yaml` (name, version), `values.yaml` (GPUs, models, images, pull secrets) and a model-specific values file that overrides it, e.g. `helm install gpt2 --values values.yaml --values gpt2_values.yaml`. *(Scaling LLMs with Triton and TensorRT-LLM)*
- Secrets: `kubectl create secret generic hf-model-pull ...` for Hugging Face tokens, plus a docker-registry secret to pull private images. *(Scaling LLMs with Triton and TensorRT-LLM)*

## Monitoring
- **kube-prometheus-stack** (Prometheus Operator, Prometheus, Grafana, Alertmanager, kube-state-metrics, node-exporter) plus **DCGM Exporter** gives GPU telemetry. *(Kube Prometheus)*
- Debug failing pods (`Init:CrashLoopBackOff`, `ImagePullBackOff`) with `kubectl describe pod` and `kubectl logs <pod> -c init [--previous]`. Common causes: model or image download failure, bad secrets, out of memory. *(Scaling LLMs with Triton and TensorRT-LLM)*

## Keep the software current
- In 2024, NeMo Framework optimizations gave a **25% platform performance increase** with proportional cost savings. Continuous performance assessment checks that delivered throughput matches specifications. *(DGX Cloud Benchmarking)*
- TensorRT-LLM deprecation policy: notices go in release notes, there's a **3-month migration period** with runtime warnings, then removal following semantic versioning. *(TensorRT-LLM GitHub)*

## Coverage gap

- None of the Domain 4 readings describe a CI/CD pipeline for models or agents. Domain 2 and 3 readings mention running offline evals and fault-injection tests in CI/CD (see 2.4 and 3.1).
- Filled in **Beyond the Guide** (outside the guide's readings): [CI/CD, Model Registry, and Retraining](../Beyond%20the%20Guide/CI-CD%2C%20Model%20Registry%2C%20and%20Retraining.md)

## Sources

- [Agentic AI in the Factory | NVIDIA](https://docs.nvidia.com/ai-enterprise/planning-resource/ai-factory-white-paper/latest/agentic-ai-in-the-factory.html) — redirects to the NVIDIA Enterprise AI Factory Reference Design overview
- [Kubernetes Glossary | NVIDIA](https://www.nvidia.com/en-us/glossary/kubernetes/)
- [Scaling LLMs With NVIDIA Triton and TensorRT-LLM Using Kubernetes](https://developer.nvidia.com/blog/scaling-llms-with-nvidia-triton-and-nvidia-tensorrt-llm-using-kubernetes/)
- [Kube Prometheus for GPU Telemetry | NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-telemetry/latest/kube-prometheus.html)
- [Measure and Improve AI Workload Performance With NVIDIA DGX Cloud Benchmarking](https://developer.nvidia.com/blog/measure-and-improve-ai-workload-performance-with-nvidia-dgx-cloud-benchmarking/)
- [NVIDIA TensorRT-LLM | GitHub](https://github.com/NVIDIA/TensorRT-LLM)
