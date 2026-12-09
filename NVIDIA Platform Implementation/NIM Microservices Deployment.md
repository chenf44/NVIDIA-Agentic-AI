---
subtopic: "7.2"
domain: "7. NVIDIA Platform Implementation"
exam_weight: "7%"
objective: "Deploy NVIDIA NIM microservices for high-performance inference."
---

# NIM Microservices Deployment

> **Sub-topic 7.2** · Deploy NVIDIA NIM microservices for high-performance inference.

## What NIM is
- NIM **speeds deployment of performance-optimized generative AI models** with stable, secure APIs and enterprise support. It ships accelerated engines such as **TensorRT and TensorRT-LLM**, prebuilt for low latency and high throughput on NVIDIA infrastructure. *(NVIDIA AI)*
- NIM runs models in **optimized containers exposed as OpenAI-compatible APIs**. *(NVIDIA NeMo)*
- **OpenAI gpt-oss** models are available as NIM on any GPU-accelerated infrastructure, with data privacy and enterprise security. *(NVIDIA AI)*

## NIM in blueprints
- **AI-Q:** three building blocks, **performance-optimized NIM**, NeMo Retriever microservices and the NeMo Agent Toolkit. **Llama Nemotron** reasoning NIM can switch reasoning **on or off** to balance performance and cost, with **up to 5x faster inference**. *(AI-Q blueprint)*
- Developers deploy AI-Q with Docker, plus guides for RAG services, LLM models and frontend/backend. A **Launchable** gives a one-click GPU environment. *(AI-Q blueprint)*
- NVIDIA Blueprints include partner microservices, AI agents, reference code, customization docs and a **Helm chart** for deployment. *(NVIDIA AI)*

## Calling Llama Nemotron through NIM
| Model | Size | Target |
|---|---|---|
| Nano | 8B | Edge devices and PCs |
| Super | 49B | Single GPU |
| Ultra | 253B | Multi-GPU data-centre servers |
- Built on Llama with **distillation and RL** post-training; **128K** context. Reasoning can be **toggled on or off via the system prompt**: on for complex tasks, off for simple lookups, to save compute. *(Llama Nemotron API)*
- NIM deploys to **cloud, on-premises or edge**. Setup: join the NVIDIA Developer Program → get an API key → send a RESTful POST with `model`, `prompt`, `max_tokens`, `temperature` (0–1), `top_p`, `stop_sequences` and a reasoning flag. *(Llama Nemotron API)*
- Response fields: `text`, `tokens_generated`, `time_taken`. Practices: check the status code (400/500), add **retries or fallbacks**, monitor `time_taken`, store keys in env vars or a vault, and **batch requests**. *(Llama Nemotron API)*

## Self-hosting a model without NIM (comparison)
- Llama-3.1-Nemotron-70B-Instruct on a cloud VM: **A100 80GB or H100**, 150 GB disk, 128 GB RAM (the tutorial used **2× H100 SXM**). `pip install torch==2.4.0 transformers==4.44.0 accelerate` → `AutoModelForCausalLM.from_pretrained("nvidia/Llama-3.1-Nemotron-70B-Instruct-HF", torch_dtype=torch.bfloat16, device_map="auto")`. *(Nemotron 70B on a VM)*
- That model was trained with **RLHF (REINFORCE)** using HelpSteer2-Preference prompts and the Nemotron-70B-Reward model, and led Arena Hard, AlpacaEval 2 LC and MT-Bench as of 1 Oct 2024. *(Nemotron 70B on a VM)*

## Other NIMs in the readings
- Customer-service blueprint: Llama 3.1 70B Instruct NIM plus NeMo Retriever **embedding** and **reranking** NIMs. *(Three Building Blocks)*
- **Jamba 1.5** is on the NVIDIA API catalog, joining 100+ models supported by NIM. *(Jamba 1.5)*

## Coverage gap

- The guide's step-by-step NIM deployment page (Run:ai) now redirects to a docs home page, so container-level deployment steps (NGC key, docker run, ports, cache) aren't covered by any available reading.
- Filled in **Beyond the Guide** (outside the guide's readings): [Deploying a NIM Container](../Beyond%20the%20Guide/Deploying%20a%20NIM%20Container.md)

## Sources

- [Powering the Next Generation of AI Agents | NVIDIA](https://www.nvidia.com/en-us/ai/) — listed under Domain 3
- [NVIDIA NeMo](https://www.nvidia.com/en-us/ai-data-science/products/nemo/) — listed under Domain 5
- [AI Agents Blueprint: Designing Foundation Models and Agents for the Next Wave of AI](https://blogs.nvidia.com/blog/ai-agents-blueprint/) — redirects to the NVIDIA blog post on the AI-Q blueprint
- [How to Use the NVIDIA Llama Nemotron API for Advanced AI Agents](https://apidog.com/blog/use-nvidia-llama-nemotron-api/)
- [How to Deploy Llama-3.1-Nemotron-70B-Instruct on a Virtual Machine in the Cloud](https://dev.to/nodeshiftcloud/how-to-deploy-llama-31-nemotron-70b-instruct-on-a-virtual-machine-in-the-cloud-3777)
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/) — listed under Domain 1
- [Jamba 1.5 LLMs Leverage Hybrid Architecture](https://developer.nvidia.com/blog/jamba-1-5-llms-leverage-hybrid-architecture-to-deliver-superior-reasoning-and-long-context-handling) — listed under Domain 5
