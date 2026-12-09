---
subtopic: "4.5"
domain: "4. Deployment and Scaling"
exam_weight: "13%"
objective: "Optimize deployment costs while ensuring high availability."
---

# Cost Optimization and High Availability

> **Sub-topic 4.5** · Optimize deployment costs while ensuring high availability.

## Pay for demand, not peak
- Autoscaling lets enterprises (online shops, call centres) handle **peak and off-peak** volumes and lowers total cost compared with **buying enough hardware for peak load**. *(Scaling LLMs with Triton and TensorRT-LLM)*
- In the test, 10 client replicas drove HPA from **1 to 4** Triton pods on four GPUs. When load dropped to one client, HPA went back to **1 replica after a few minutes**. *(Scaling LLMs with Triton and TensorRT-LLM)*

## Cost levers measured by DGX Cloud Benchmarking
| Lever | Finding |
|---|---|
| **GPU count** | Llama 3 70B on 1T tokens: **97% less time** (115.4 → 3.8 days) for **only 2.6% more cost**. Use the Performance Explorer to find the GPU count that minimizes time and cost |
| **Precision** | **FP8** gives more tokens/sec than BF16 on Hopper; lower cost from higher math or communication throughput and less memory bandwidth; can train larger models on fewer GPUs |
| **Framework** | Same model and hardware, different framework → different speed and cost. NeMo updates gave **+25%** in 2024 |
*(DGX Cloud Benchmarking)*
- FP8 risks: narrower dynamic range can cause instability or divergence. Mitigate with **per-tensor or sub-block scaling** and **Transformer Engine** (Hopper, Blackwell), using FP8 per layer only where accuracy holds. *(DGX Cloud Benchmarking)*
- FP8-trained models deploy straight to **FP8 inference**. BF16 models can be quantized to FP8 or INT8 with **QAT or PTQ**. *(DGX Cloud Benchmarking)*
- Evaluate **total cost of ownership** end to end, not raw FLOPs or hourly GPU price. *(DGX Cloud Benchmarking)*

## Utilization levers
- **MIG** partitions an A100 into up to seven instances for finer-grained scaling. *(Kubernetes Glossary)*
- Serverless containers spin up in milliseconds to cut VM provisioning cost and time. *(Kubernetes Glossary)*
- Engine files cached on the host node avoid rebuilding when pods scale out. *(Scaling LLMs with Triton and TensorRT-LLM)*

## High availability
- Kubernetes suits environments where **availability is critical**. It protects against failed instances, port conflicts and resource bottlenecks, **restarts failed containers**, and rolls back to a desired state. *(Kubernetes Glossary)*
- Kubernetes allows hybrid and multi-cloud deployment, so applications aren't tied to one platform. *(Kubernetes Glossary)*
- The AI Factory records **availability** and demand as workload requirements and manages capacity, reliability and cost through measurable **service objectives**. Each deployment's decision record names owners for **incident, upgrade, rollback, backup and recovery**. *(Agentic AI in the Factory)*

## Sources

- [Scaling LLMs With NVIDIA Triton and TensorRT-LLM Using Kubernetes](https://developer.nvidia.com/blog/scaling-llms-with-nvidia-triton-and-nvidia-tensorrt-llm-using-kubernetes/)
- [Measure and Improve AI Workload Performance With NVIDIA DGX Cloud Benchmarking](https://developer.nvidia.com/blog/measure-and-improve-ai-workload-performance-with-nvidia-dgx-cloud-benchmarking/)
- [Kubernetes Glossary | NVIDIA](https://www.nvidia.com/en-us/glossary/kubernetes/)
- [Agentic AI in the Factory | NVIDIA](https://docs.nvidia.com/ai-enterprise/planning-resource/ai-factory-white-paper/latest/agentic-ai-in-the-factory.html) — redirects to the NVIDIA Enterprise AI Factory Reference Design overview
