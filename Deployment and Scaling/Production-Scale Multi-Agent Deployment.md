---
subtopic: "4.1"
domain: "4. Deployment and Scaling"
exam_weight: "13%"
objective: "Deploy and orchestrate multi-agent systems at production scale."
---

# Production-Scale Multi-Agent Deployment

> **Sub-topic 4.1** · Deploy and orchestrate multi-agent systems at production scale.

## From pilots to production (AI Factory)
- Enterprises need an **AI Factory** "when isolated AI experiments become production services that must safely share infrastructure, data, models, lifecycle controls, and operating teams". *(Agentic AI in the Factory)*
- **Goals:** turn pilots into repeatable services with clear ownership and lifecycle controls; **reuse governed capabilities** (identity, data access, models, agents, APIs, artifacts, observability); **operate with control** (capacity, reliability, security, cost, change) through measurable service objectives; and keep implementation choices open. *(Agentic AI in the Factory)*
- **Enterprise agentic AI** uses models, tools, memory and enterprise context to plan and perform multi-step work under **bounded authority, observable execution and human-governed controls**. *(Agentic AI in the Factory)*

## Five-step design workflow
1. **Define the outcome and workload:** business outcome, workload family, data and trust boundaries, quality targets, demand, availability, constraints and risks.
2. **Apply profile and capability requirements:** start from the five-layer core; add an Industry Profile or Capability Reference Designs only if relevant.
3. **Select a provisional hardware foundation** from the NVIDIA Enterprise Reference Architectures and an OEM-supported configuration.
4. **Choose an implementation path:** **Path A**, start from a published example (e.g. **Secure Agent Workspace on Red Hat OpenShift Virtualization and Microsoft Azure**); or **Path B**, compose from Ecosystem Solution Catalog candidates.
5. **Confirm the complete design** against the **NVIDIA AI Enterprise Infrastructure Support Matrix**, publisher docs and OEM guidance.
*(Agentic AI in the Factory)*
- Capability designs: **Secure Agent Workspace** (governed agent execution) and **Inference Hub** (governed inference, connected to the core, SAW and Industry Profiles). *(Agentic AI in the Factory)*

## The serving stack under the agents
- Pipeline: **TensorRT-LLM** builds optimized engines → **Triton** serves them → Kubernetes **Deployment** (replicated Triton pods) + **Service** → **Prometheus** scrapes Triton metrics → **HPA** autoscales → a **load balancer** spreads requests. *(Scaling LLMs with Triton and TensorRT-LLM)*
- GPU discovery on Kubernetes needs **node feature discovery**, the **NVIDIA device plugin**, **GPU Feature Discovery** and **DCGM Exporter**. Managed options include AWS EKS, Azure AKS, GCP GKE and OCI OKE. *(Scaling LLMs with Triton and TensorRT-LLM)*
- Engine and plan files are stored on the **host node** and remapped to every pod on that node, so new pods don't regenerate them. *(Scaling LLMs with Triton and TensorRT-LLM)*
- Note: as of March 18, 2025, Triton is part of the **NVIDIA Dynamo Platform** and is now called **NVIDIA Dynamo Triton**. *(Scaling LLMs with Triton and TensorRT-LLM)*
- **TensorRT-LLM** runs from a single GPU to **multi-GPU and multi-node**, with prefill-decode **disaggregation**, wide expert parallelism and speculative decoding. Its LLM API integrates with **NVIDIA Dynamo** and **Triton**. *(TensorRT-LLM GitHub)*

## Agent-layer scaling patterns
- Horizontal scaling for many concurrent users: Triton **inference clustering** across GPUs and nodes, **Envoy or Nginx** load balancing, **elastic vector databases**, and real-time observability. *(Agentic NeMo)*
- Multi-agent systems should use a **system of models** with a **model router** instead of one model for every agent, which avoids bottlenecks and cost. Track cost, speed and resources per request. *(Multi-Agent Systems)*

## Coverage gap

- None of the Domain 4 readings describe how to deploy a multi-agent system specifically. They cover the governance platform (AI Factory) and LLM serving underneath. Agent-level patterns here come from Domain 1 readings.
- Filled in **Beyond the Guide** (outside the guide's readings): [Inter-Agent Messaging Patterns](../Beyond%20the%20Guide/Inter-Agent%20Messaging%20Patterns.md)

## Sources

- [Agentic AI in the Factory | NVIDIA](https://docs.nvidia.com/ai-enterprise/planning-resource/ai-factory-white-paper/latest/agentic-ai-in-the-factory.html) — redirects to the NVIDIA Enterprise AI Factory Reference Design overview
- [Scaling LLMs With NVIDIA Triton and TensorRT-LLM Using Kubernetes](https://developer.nvidia.com/blog/scaling-llms-with-nvidia-triton-and-nvidia-tensorrt-llm-using-kubernetes/)
- [NVIDIA TensorRT-LLM | GitHub](https://github.com/NVIDIA/TensorRT-LLM)
- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea) — listed under Domain 1
- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/) — listed under Domain 1
