---
subtopic: "7.5"
domain: "7. NVIDIA Platform Implementation"
exam_weight: "7%"
objective: "Manage and optimize multimodal input pipelines on NVIDIA hardware."
---

# Multimodal Input Pipelines on NVIDIA Hardware

> **Sub-topic 7.5** · Manage and optimize multimodal input pipelines on NVIDIA hardware.

## Ingesting multimodal enterprise data
- **NeMo Retriever extraction** ingests and indexes **structured, semi-structured and unstructured** data (text, PDFs, images, tables, databases) on accelerated computing, reported **up to 15x faster** and at **petabyte** scale. *(AI-Q blueprint)*
- Data is continuously extracted, **embedded and indexed** into a **cuVS-accelerated** vector DB (Docker Compose). Privacy controls apply throughout. *(AI-Q blueprint)*
- **NeMo Curator** cleans, filters and prepares **multimodal** data for agents and training. *(NVIDIA NeMo)*

## Preprocessing inside Triton
- **DALI backend:** runs NVIDIA DALI pipelines in Triton. DALI is a set of optimized building blocks that **accelerates input preprocessing** for deep learning. *(Triton Backend)*
- **Python backend:** pre- and post-processing logic in Python. Custom **C/C++ backends** can do any operation, e.g. **image preprocessing**. *(Triton Backend)*
- Ensembles and streaming query types are supported; Triton runs on GPU, x86 and ARM CPUs across cloud, data centre and edge. *(Scaling LLMs with Triton and TensorRT-LLM)*

## Speech and audio (NeMo Speech)
- The NeMo repo has become **NeMo Speech**: ASR, TTS and speech LLMs (v3.0.0; NGC container 26.07.00). *(NeMo GitHub)*
| Model | Capability |
|---|---|
| **Nemotron 3.5 Transcribe** | Offline speech LLM; **40 languages**; up to **1-hour** recordings; speaker attribution, timestamps, translation, Q&A |
| **Nemotron-3.5-ASR-Streaming-0.6B** | 40 languages; latency **80 ms–1 s**; 240–2,400 concurrent streams per H100 |
| **Nemotron 3 VoiceChat** | Full-duplex, interruptible voice conversations |
| **MagpieTTS** | Multilingual TTS (12 languages in v2607) |
| Parakeet / Canary | ASR and translation (Canary-Qwen-2.5B: 5.63% WER) |
*(NeMo GitHub)*

## Training multimodal models efficiently (Megatron Bridge guide)
- Start with **data parallel + distributed optimizer**. Add **tensor parallel** inside the NVLink domain when the model doesn't fit. Use **context parallel** when sequence length far exceeds hidden size. Use **pipeline parallel + virtual PP** when TP isn't enough. *(NeMo Performance Tuning Guide)*
- FP8 on linear layers gives about **1.2–1.5x** over BF16 (less for small hidden sizes). TP=2 + CP=2 can beat TP=4 for long sequences; TP4 + PP2 can beat TP8. *(NeMo Performance Tuning Guide)*

## Vision inputs in RAG
- NeVA 22B (general images) and DePlot (charts) convert visuals to text; GPU-accelerated Milvus stores the embeddings. *(Multimodal RAG video)*

## Sources

- [AI Agents Blueprint: Designing Foundation Models and Agents for the Next Wave of AI](https://blogs.nvidia.com/blog/ai-agents-blueprint/) — redirects to the NVIDIA blog post on the AI-Q blueprint
- [NVIDIA NeMo](https://www.nvidia.com/en-us/ai-data-science/products/nemo/) — listed under Domain 5
- [Triton Inference Server Backend | NVIDIA Documentation](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/backend/README.html)
- [Scaling LLMs With NVIDIA Triton and TensorRT-LLM Using Kubernetes](https://developer.nvidia.com/blog/scaling-llms-with-nvidia-triton-and-nvidia-tensorrt-llm-using-kubernetes/) — listed under Domain 4
- [NVIDIA NeMo: A Scalable Generative AI Framework | GitHub](https://github.com/NVIDIA/NeMo) — now NVIDIA-NeMo/Speech, focused on ASR, TTS and speech LLMs
- [Performance Tuning Guide—NVIDIA NeMo Framework User Guide](https://docs.nvidia.com/nemo-framework/user-guide/latest/performance/performance-guide.html) — redirects to the Megatron Bridge Performance Tuning Guide
- [Building Multimodal AI RAG With LlamaIndex, NVIDIA NIM, and Milvus (video)](https://www.youtube.com/watch?v=NaT5Eo97_I0) — listed under Domain 2; video description only
