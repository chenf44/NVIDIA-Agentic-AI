---
subtopic: "7.4"
domain: "7. NVIDIA Platform Implementation"
exam_weight: "7%"
objective: "Leverage NVIDIA TensorRT-LLM and Triton Inference Server for latency reduction."
---

# TensorRT-LLM and Triton Latency Reduction

> **Sub-topic 7.4** · Leverage NVIDIA TensorRT-LLM and Triton Inference Server for latency reduction.

## Where LLM latency comes from
- **Prefill** processes input tokens in parallel (matrix-matrix) and saturates the GPU. **Decode** generates one token at a time (matrix-vector) and is **memory-bound**: data transfer, not compute, dominates latency. Most optimizations target decode. *(Inference Optimization)*
- One token is about 4 English characters. Tokens/sec aren't comparable across different tokenizers. *(Inference Optimization)*
- **KV cache per token** = 2 × layers × (heads × head_dim) × bytes. Llama 2 7B in FP16: weights about **14 GB**; KV cache about **2 GB** at batch 1 and 4,096 tokens. It grows linearly with batch and sequence length. *(Inference Optimization)*

## Optimization levers
| Lever | Effect |
|---|---|
| **In-flight (continuous) batching** | Evicts finished sequences immediately and starts new ones, unlike static batching, which waits for the longest request |
| **Tensor / pipeline / sequence parallelism** | Split weights across GPUs. PP has "bubbles" (reduced by microbatching); SP shards LayerNorm and Dropout along the sequence |
| **MQA / GQA** | Share KV heads, so a smaller cache and bigger batches. MQA needs training or about 5% fine-tuning; GQA is in Llama 2 70B |
| **FlashAttention** | I/O-aware exact attention using **tiling**; drop-in |
| **PagedAttention** | Non-contiguous fixed-size KV blocks via a block table; less waste, larger batches |
| **Quantization** | Weights are easy (fixed); activations have outliers (LLM.int8()) |
| **Sparsity** | 2:4 structured sparsity is hardware-accelerated |
| **Distillation** | Student mimics teacher (DistilBERT: 40% smaller, 97% of ability, 60% faster). Watch licences that forbid training on outputs |
| **Speculative inference** | A draft model proposes tokens and the main model verifies them in parallel |
*(Inference Optimization)*
- TensorRT-LLM provides these: in-flight batching, custom kernels (attention, GEMM, MoE), **prefill-decode disaggregation**, wide expert parallelism and speculative decoding. It's PyTorch-based, scales single-GPU to multi-node, and integrates with **Dynamo and Triton**. *(Inference Optimization, TensorRT-LLM GitHub)*

## Triton tuning
- Baseline with `perf_analyzer -m <model> --percentile=95 --concurrency-range 1:4`. *(Triton Optimization)*
- **Dynamic batching** (`dynamic_batching { }`) is usually the biggest win: **272 infer/s at concurrency 8** versus about 73 unbatched, at latency comparable to running without it. *(Triton Optimization)*
- Rules of thumb: **minimum latency** means concurrency 1, no batcher, one instance. **Maximum throughput** means concurrency = **2 × max batch × instances**. *(Triton Optimization)*
- **Model instances:** `instance_group [ { count: 2 } ]` overlaps memory transfer with compute (73 → about 110 infer/s). Adding instances on top of dynamic batching barely helped in the example, because the batcher already saturated the GPU. *(Triton Optimization)*
- **ONNX + TensorRT (ORT-TRT)** in FP16 gave **2x throughput and half the latency**. Use **model warmup** because loading is slower. CPU ONNX uses OpenVINO. **NUMA** host policies pin instances to nodes and cores. *(Triton Optimization)*
- **Batcher tuning steps:** pick a max batch size → enable `dynamic_batching {}` → measure → raise max batch or `max_queue_delay_microseconds` until the latency budget is reached. **Don't set `preferred_batch_size`** unless one size clearly wins (e.g. TensorRT optimization profiles). *(Batchers)*
- **Sequence batcher:** for stateful models, routes a sequence to the same instance. **Iterative sequences** (`iterative_sequence: true`) allow continuous or in-flight batching at the backend. *(Batchers)*
- **Backends:** TensorRT, ONNX Runtime, TensorFlow, PyTorch, OpenVINO, Python, DALI, FIL, **TensorRT-LLM** and **vLLM** (depends on the Python backend). Set with the model config `backend` field. *(Triton Backend)*

## TensorRT production checklist
- Accept **only first-party or signed engines** (deserialization runs native code). Measure a reproducible baseline first. Bound memory. Plan for sticky CUDA errors (process restart, MPS or MIG). One context per thread. Wire up `ILogger` / `IErrorRecorder`. *(TensorRT Best Practices)*
- Optimization: batching, **CUDA graphs**, multi-streaming, layer, pointwise and Q/DQ fusion, Tensor Core alignment, precision control, timing caches. Global tuning with `trtexec --tuneBuildRoutes`. *(TensorRT Best Practices)*

## Sources

- [Mastering LLM Techniques: Inference Optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)
- [NVIDIA TensorRT-LLM | GitHub](https://github.com/NVIDIA/TensorRT-LLM) — listed under Domain 4
- [Optimization—NVIDIA Triton Inference Server](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/optimization.html)
- [Batchers—NVIDIA Triton Inference Server](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html)
- [Triton Inference Server Backend | NVIDIA Documentation](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/backend/README.html)
- [Best Practices—NVIDIA TensorRT Documentation](https://docs.nvidia.com/deeplearning/tensorrt/latest/performance/best-practices.html)
