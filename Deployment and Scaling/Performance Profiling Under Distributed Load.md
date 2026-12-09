---
subtopic: "4.3"
domain: "4. Deployment and Scaling"
exam_weight: "13%"
objective: "Profile performance and reliability under distributed system loads."
---

# Performance Profiling Under Distributed Load

> **Sub-topic 4.3** · Profile performance and reliability under distributed system loads.

## Nsight Systems
- A **system-wide** performance tool that shows CPU and GPU activity on **one timeline** to find the biggest optimization opportunities. It scales from SoCs to large servers. *(Nsight Systems)*
- It reveals CPU parallelization and core utilization, **GPU SM** optimization, CUDA library traces, **network communications** and OS interactions. Compute tracing covers CUDA, cuBLAS, cuDNN and **TensorRT**. *(Nsight Systems)*
- **GPU Metrics Sampling:** PCIe throughput, **NVLink**, DRAM activity, SM utilization, **Tensor Core activity**, instruction throughput and warp occupancy. *(Nsight Systems)*
- **Multi-node profiling** automatically diagnoses performance limiters across many nodes. Network metrics and **Python backtrace sampling** cover GPUs, CPUs, DPUs and internode traffic. *(Nsight Systems)*
- Other features: Python call-stack sampling, a **JupyterLab** extension, plugins whose NVTX events share the timeline. **Nsight Compute** is the companion interactive **CUDA kernel profiler**. *(Nsight Systems)*
- Example from the page: a Quadro P6000 server that was "starved" during training reached over 90% GPU utilization, cutting training from 600 to 90 minutes. *(Nsight Systems)*

## Profiling TensorRT-LLM runs
- Toggling the **CUDA profiler API** on and off shows exactly which region was profiled and keeps files small. The PyTorch workflow can also toggle the **PyTorch profiler**. *(TensorRT-LLM Perf Analysis)*
- NVTX markers are on by default in the PyTorch workflow. In C++/TensorRT, build with `scripts/build_wheel.py --nvtx`. *(TensorRT-LLM Perf Analysis)*
| Setting | Effect |
|---|---|
| `TLLM_PROFILE_START_STOP=A-B` + `nsys profile -c cudaProfilerApi` | Profile iterations A–B only |
| `TLLM_NVTX_DEBUG=1` | More NVTX markers |
| `TLLM_PROFILE_RECORD_GC=1` | Garbage-collection markers |
| `-t ...,python-gil` | GIL info in NVTX |
| `TLLM_TORCH_PROFILE_TRACE=<path>` | Save the PyTorch profiler trace (view at `chrome://tracing`) |
- Example: `TLLM_PROFILE_START_STOP=100-150 nsys profile -o trace -t 'cuda,nvtx,python-gil' -c cudaProfilerApi --cuda-graph-trace node ... trtllm-bench --model deepseek-ai/DeepSeek-V3 ... throughput --streaming` writes `trace.nsys-rep` and `trace.json`. *(TensorRT-LLM Perf Analysis)*

## Benchmarking at cluster scale
- **DGX Cloud Benchmarking** measures **end-to-end** training and inference performance and total cost of ownership across infrastructure software, cloud platforms and configurations, **not just raw FLOPs or GPU-hour price**. *(DGX Cloud Benchmarking)*
- Questions to ask: Is the implementation correct versus reference architectures? What cluster size is optimal? Which framework choices speed up time to market? *(DGX Cloud Benchmarking)*
- **Scaling efficiency:** Llama 3.1 70B training scales almost linearly. The slight loss at high GPU counts is "typically due to increased **communication overhead**". *(DGX Cloud Benchmarking)*

## Load-testing the serving tier
- Scale the client Deployment (`kubectl scale deployment/client-gpt2 --replicas=10`) to raise load, then watch HPA add Triton pods. **Grafana** charts GPU utilization against the queue-to-compute ratio. *(Scaling LLMs with Triton and TensorRT-LLM)*
- GPU telemetry: **DCGM Exporter** is scraped by Prometheus (the page's example `gpu-metrics` job uses `scrape_interval: 1s`). Check data is flowing by querying **`DCGM_FI_DEV_GPU_UTIL`**. *(Kube Prometheus)*

## Sources

- [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems)
- [TensorRT-LLM Performance Analysis Documentation](https://nvidia.github.io/TensorRT-LLM/performance/perf-analysis.html)
- [Measure and Improve AI Workload Performance With NVIDIA DGX Cloud Benchmarking](https://developer.nvidia.com/blog/measure-and-improve-ai-workload-performance-with-nvidia-dgx-cloud-benchmarking/)
- [Scaling LLMs With NVIDIA Triton and TensorRT-LLM Using Kubernetes](https://developer.nvidia.com/blog/scaling-llms-with-nvidia-triton-and-nvidia-tensorrt-llm-using-kubernetes/)
- [Kube Prometheus for GPU Telemetry | NVIDIA Docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-telemetry/latest/kube-prometheus.html)
