# NCA-AIIO Cheat Sheet

Last updated: 8 Dec 2026

## Exam at a glance

50 multiple-choice questions in 60 minutes, so about 72 seconds per question. Infrastructure and AI basics make up almost 80% of the exam.

| Domain | Weight | About how many questions | What it covers |
| --- | --- | --- | --- |
| AI Infrastructure | 40% | 20 | Hardware, scaling GPUs, networking, DPUs, power and cooling, on-prem vs cloud |
| Essential AI Knowledge | 38% | 19 | AI vs ML vs DL, training vs inference, CPU vs GPU, the NVIDIA software stack |
| AI Operations | 22% | 11 | Monitoring, orchestration and scheduling, GPU metrics, virtualization |

Source: [NVIDIA NCA-AIIO study guide](https://dam-cdn.nvd.orangelogic.com/AssetLink/x874j05hy3m3r2sor84kpvp70750m468.pdf) and [certification page](https://www.nvidia.com/en-us/learn/certification/ai-infrastructure-operations-associate).

## How to read a tricky question

Most of a question is scene-setting. The answer depends on two or three words near the end.

1. **Read the last line first.** Find the real ask: "which tool…", "what is the best…".
2. **Cross out the background.** Phrases like "in a distributed agent deployment" rarely change the answer.
3. **Underline the deciding words.** Words like *timeline*, *monitor*, *single kernel*, *isolate*, *low latency* point to one option.
4. **Say what each option is for, in three words.** Then match those to the deciding words.
5. **Look up any word that stops you.** One unknown term can make the whole question unreadable.

**Worked example (Q5).** "In a distributed agent deployment across multiple nodes, which profiling tool provides the most comprehensive timeline of system-wide interactions to pinpoint latency bottlenecks between CPU dispatch and GPU execution?"

- Background, cross out: *distributed agent deployment across multiple nodes*
- Deciding words: *profiling*, *timeline*, *system-wide*, *CPU dispatch and GPU execution*
- Answer: **Nsight Systems**. DCGM is a trap: it monitors GPUs but has no timeline.

## Monitoring vs profiling

**Monitoring** tells you how things are overall. **Profiling** records exactly what happened and when. A question that says *timeline* or *pinpoint* wants profiling.

Restaurant picture: the CPU is the waiter who passes orders to the kitchen (**dispatch**). The GPU is the kitchen that cooks (**execution**). **Latency** is how long the customer waits.

| Tool | Type | Restaurant version | Pick it when the question says |
| --- | --- | --- | --- |
| Nsight Systems | Profiling, whole system | CCTV of the whole restaurant, with timestamps | timeline, system-wide, CPU and GPU interaction, multi-node bottleneck |
| Nsight Compute | Profiling, one kernel | Watching one chef cook one dish | single kernel, memory bandwidth, occupancy, optimize a CUDA kernel |
| DCGM | Monitoring, GPU health | Dashboard on the kitchen wall: busy %, temperature | GPU health, utilization, temperature, power, ECC errors, cluster-wide GPU monitoring |
| Prometheus + Grafana | Monitoring, any metric | General dashboard for the whole business | collect and graph metrics, alerts, dashboards (often fed by DCGM Exporter) |

To remember: **Systems** sees everything, **Compute** zooms in, **DCGM** watches health.

## Core AI concepts

| Term | Plain English |
| --- | --- |
| AI | Any machine doing something that looks smart. The biggest circle. |
| Machine learning (ML) | A subset of AI: the system learns patterns from data instead of following hand-written rules. |
| Deep learning (DL) | A subset of ML that uses neural networks with many layers. LLMs are deep learning. |
| Training | Teaching the model. Huge data, many GPUs, days to weeks. Needs the most compute, memory and fast networking between GPUs. |
| Inference | Using the trained model to answer. Each request is small, but there are many. Cares most about latency and cost per request. |
| CPU | A few powerful cores. Good at varied, step-by-step tasks and running the system. |
| GPU | Thousands of simpler cores working at once. Good at the same maths on lots of data in parallel, which is what AI needs. |
| Latency | How long one request takes. Matters for chatbots and real-time apps. |
| Throughput | How many requests or samples per second. Matters for batch jobs and training. |

Why AI grew so fast: much more data, much faster GPUs, and better algorithms such as the transformer.

## NVIDIA software stack

Read it bottom to top: drivers and CUDA at the base, libraries on top, then tools for serving models and managing clusters.

| Tool | What it does, in one line | Keyword in questions |
| --- | --- | --- |
| CUDA | The programming platform that lets software run on NVIDIA GPUs. Everything else sits on it. | GPU programming, foundation |
| cuDNN | Fast building blocks for deep learning (convolutions, attention) used by PyTorch and TensorFlow. | deep learning primitives |
| NCCL | Fast communication between GPUs and nodes during multi-GPU training. | all-reduce, multi-GPU communication |
| TensorRT | Optimizes a trained model so inference runs faster on NVIDIA GPUs. | optimize inference, lower latency |
| Triton Inference Server | Serves many models from many frameworks in production, with batching. | serve models, multi-framework |
| NIM | Ready-made containers that serve a model behind a standard API, already optimized. | deploy a model quickly, microservice |
| NeMo | Framework to build, customize and fine-tune large language and speech models. | train or customize LLMs |
| RAPIDS | GPU-accelerated data science: pandas-like and scikit-learn-like tools on the GPU. | data prep, ETL, data science |
| NGC | NVIDIA's catalog of containers, models and tools, ready to download. | where to get optimized containers |
| NVIDIA AI Enterprise | The paid, supported software bundle for running AI in production. | enterprise support, certified |
| GPU Operator | Installs and manages GPU drivers and tools on Kubernetes automatically. | Kubernetes + GPUs |
| Base Command | Manages AI clusters (DGX) and the jobs running on them. | cluster management on DGX |

## Hardware, networking and data center

The biggest domain (40%). Most questions ask which piece connects what, or why a data center needs it.

| Item | What it is | Keyword in questions |
| --- | --- | --- |
| DGX system (e.g. DGX H100) | NVIDIA's complete AI server: 8 GPUs, CPUs, networking and software in one box. | turnkey AI server |
| HGX | The GPU board design that other server makers build into their own servers. | OEM, partner servers |
| DGX SuperPOD | A reference design for linking many DGX systems into one large AI cluster. | scale out, reference architecture |
| NVLink | Very fast direct link between GPUs **inside** a server. | GPU-to-GPU, inside the node |
| NVSwitch | A switch chip that lets **every** GPU talk to every other GPU over NVLink at full speed. | all-to-all GPU connection |
| InfiniBand | Very fast, very low-latency network **between** servers. The usual choice for large training clusters. | low latency, between nodes, RDMA |
| Spectrum-X Ethernet | NVIDIA's Ethernet built for AI, for sites that prefer Ethernet. | Ethernet for AI |
| RDMA / GPUDirect | Lets data move straight to GPU memory without going through the CPU. | bypass the CPU, lower latency |
| BlueField DPU | A network card with its own processor. Takes networking, storage and security work off the CPU. | offload, isolate, security, DPU |
| Power and cooling | AI racks draw far more power than normal racks; dense racks often need liquid cooling. | rack density, liquid cooling |

**Scale up vs scale out:** adding GPUs inside one server (NVLink, NVSwitch) is scale up. Adding more servers (InfiniBand, Ethernet) is scale out.

**On-prem vs cloud:** on-prem means more control and lower cost when GPUs are busy all the time. Cloud means a fast start, no upfront purchase, and paying only for what you use.

## Operations

This domain is about running the cluster day to day: who gets which GPU, and how you know it is healthy.

| Item | What it is | Keyword in questions |
| --- | --- | --- |
| Kubernetes | Runs and scales containers across many machines. Common for inference services. | containers, microservices, auto-scaling |
| Slurm | A job queue for HPC clusters. Common for big training jobs that grab many GPUs at once. | batch jobs, HPC, job scheduling |
| Docker / containers | Packages an app with everything it needs so it runs the same everywhere. | portable, reproducible environment |
| MIG (Multi-Instance GPU) | Splits **one** physical GPU into up to 7 isolated smaller GPUs, each with its own memory. | share one GPU, isolation, small workloads |
| vGPU | Shares GPUs with virtual machines through a hypervisor. | virtual machines, VDI |
| BMC | A small chip on the server for remote power, reboot and health checks, even when the OS is down. | out-of-band, remote management |
| Out-of-band network | A separate management network, so admins can reach servers when the main network fails. | management network |

**GPU metrics to know:** utilization, memory used, temperature, power draw, clock speed, ECC (memory) errors and XID errors. DCGM collects all of these.

**Low GPU utilization** usually means the GPU is waiting: slow data loading, a CPU bottleneck, a slow network or a small batch size. Fix the bottleneck rather than adding more GPUs.

## Keyword to answer, and common traps

| If the question says | Think | Trap to avoid |
| --- | --- | --- |
| timeline, system-wide, CPU to GPU delay | Nsight Systems | DCGM (monitoring only, no timeline) |
| one slow kernel, memory bandwidth inside a kernel | Nsight Compute | Nsight Systems (too wide) |
| GPU health, temperature, utilization across a cluster | DCGM | Nsight tools (profiling, not monitoring) |
| make inference faster | TensorRT | Triton (serves models, doesn't optimize them) |
| serve many models in production | Triton or NIM | TensorRT |
| GPUs inside one server talking | NVLink / NVSwitch | InfiniBand (between servers) |
| servers talking in a training cluster | InfiniBand | NVLink (inside one server) |
| offload networking or security from the CPU | BlueField DPU | GPU or a regular NIC |
| share one GPU between several small jobs | MIG | vGPU (that's for virtual machines) |
| big batch training jobs on HPC | Slurm | Kubernetes (better for services) |
| GPU drivers on Kubernetes | GPU Operator | Base Command |
| manage a server when the OS is down | BMC, out-of-band | DCGM |

Tip: after each practice question, add a row here for any option you mixed up.
