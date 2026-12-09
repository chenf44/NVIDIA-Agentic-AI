---
subtopic: "4.4"
domain: "4. Deployment and Scaling"
exam_weight: "13%"
objective: "Scale deployments using containerization (Docker, Kubernetes) with load balancing."
---

# Containerization and Load Balancing

> **Sub-topic 4.4** · Scale deployments using containerization (Docker, Kubernetes) with load balancing.

## Containers and Kubernetes basics
- A **container image** packages the whole runtime: application, dependencies, libraries, binaries and config. Containers **virtualize the OS, not the hardware**, so they're lighter than VMs and start in seconds. Docker popularized them in 2013. *(Kubernetes Glossary)*
- Kubernetes automates container **deployment, scaling, management and failover**. It's governed by the **CNCF**, so branded versions (OpenShift, EKS) share the same code base. *(Kubernetes Glossary)*
| Concept | Meaning |
|---|---|
| **Pod** | Containers on one host sharing resources (directory, IP, storage) |
| **kubelet** | Node agent managing pods, containers and images |
| **Controllers** | Manage pod clusters and allocate resources |
| **Namespace** | A virtual cluster within a cluster |
- Services provided: **service discovery and load balancing**, storage mounting, rollouts and rollbacks, health monitoring and **restart of failed containers**, and secret storage. *(Kubernetes Glossary)*

## GPUs on Kubernetes
- **Device plug-ins** expose GPUs as schedulable resources. Kubernetes on NVIDIA GPUs specifies GPU type and memory for mixed clusters, monitors with **DCGM + Prometheus + Grafana**, supports **Docker and CRI-O**, and is supported on DGX. *(Kubernetes Glossary)*
- **Triton on Kubernetes:** Triton handles hardware abstraction within a node, while Kubernetes orchestrates the cluster to scale out. *(Kubernetes Glossary)*
- **MIG** splits one A100 into **up to seven** smaller GPUs, so one A100 (eight per DGX A100) can back up to seven nodes and scaling is more granular. *(Kubernetes Glossary)*

## Deploying and autoscaling Triton (worked example)
- **Deployment:** replicated Triton pods (`.spec.replicas`), each on a GPU. Ports **8000 HTTP, 8001 gRPC, 8002 metrics**. *(Scaling LLMs with Triton and TensorRT-LLM)*
- **Service:** `type: ClusterIP` exposes ports 8000, 8001 and 8002 as a network service. *(Scaling LLMs with Triton and TensorRT-LLM)*
- **Monitoring:** a `PodMonitor` (or `ServiceMonitor`) lets Prometheus scrape `/metrics` on port 8002. The **Prometheus adapter** translates between Prometheus and Kubernetes for HPA. *(Scaling LLMs with Triton and TensorRT-LLM)*
- **Custom metric:** `triton:queue_compute:ratio = rate(nv_inference_queue_duration_us[1m]) / clamp_min(rate(nv_inference_compute_infer_duration_us[1m]),1)`, recorded every **6s** by a `PrometheusRule`. *(Scaling LLMs with Triton and TensorRT-LLM)*
- **HPA:** `autoscaling/v2`, min **1** and max **4** replicas, `type: Pods`, `AverageValue` target **`1000m`**. Above 1 means queue time exceeds compute time, so add replicas; scale down when load falls. *(Scaling LLMs with Triton and TensorRT-LLM)*
- Larger models: set `model.tensorrtLlm.parallelism.tensor: 2` so each pod gets two GPUs. Building engines needs at least **TP × PP** GPUs. *(Scaling LLMs with Triton and TensorRT-LLM)*

## Load balancers
| Layer | How it decides | Examples |
|---|---|---|
| **Layer 4** | Transport level, network information | Cloud network load balancer |
| **Layer 7** | Application level, message content | **Traefik**, **NGINX Plus**, cloud application load balancer |
- On AWS, the load balancer controller provisions an NLB for `type: LoadBalancer` services or an ALB for an Ingress. *(Scaling LLMs with Triton and TensorRT-LLM)*
- Agent stacks can also use **Envoy or Nginx** to spread agent requests. *(Agentic NeMo)*

## Monitoring stack install
- `helm repo add prometheus-community ...` → `helm install prometheus-community/kube-prometheus-stack --create-namespace --namespace prometheus --set prometheus.service.type=NodePort --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false` (Prometheus on NodePort **30090**). *(Kube Prometheus)*
- `helm repo add gpu-helm-charts https://nvidia.github.io/dcgm-exporter/helm-charts` → `helm install --generate-name gpu-helm-charts/dcgm-exporter` (service on port **9400**). Chart options include `arguments` (e.g. `-c 1000` ms interval), `extraConfigMapVolumes` and `extraEnv`. *(Kube Prometheus)*
- Grafana: patch to NodePort or `kubectl port-forward`, then import NVIDIA dashboard **12239** with Prometheus as the data source. *(Kube Prometheus)*

## Sources

- [Kubernetes Glossary | NVIDIA](https://www.nvidia.com/en-us/glossary/kubernetes/)
- [Scaling LLMs With NVIDIA Triton and TensorRT-LLM Using Kubernetes](https://developer.nvidia.com/blog/scaling-llms-with-nvidia-triton-and-nvidia-tensorrt-llm-using-kubernetes/)
- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea) — listed under Domain 1
- [Kube Prometheus for GPU Telemetry | NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-telemetry/latest/kube-prometheus.html)
