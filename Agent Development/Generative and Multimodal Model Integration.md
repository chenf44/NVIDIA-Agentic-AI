---
subtopic: "2.2"
domain: "2. Agent Development"
exam_weight: "15%"
objective: "Integrate generative and multimodal models (text, vision, audio)."
---

# Generative and Multimodal Model Integration

> **Sub-topic 2.2** · Integrate generative and multimodal models (text, vision, audio).

## Multimodal RAG reference build (NVIDIA video, 16 min)
1. **Document processing:** vision-language models turn documents into text. **NeVA 22B** handles general images and **DePlot** handles charts and plots.
2. **Vector database:** GPU-accelerated **Milvus** stores and retrieves the embeddings.
3. **Inference:** the **Llama 3** model through the **NVIDIA NIM API** answers queries.
4. **Orchestration:** **LlamaIndex** connects the components for Q&A.
*(Multimodal RAG video)*

## Multimodal prompts
- Prompts can be text or images. Diffusion models take a text description and generate an image. Image prompts produce text, as in **image captioning**. *(Prompt Engineering and P-Tuning)*

## Unstructured data in an agent pipeline
- Unstructured data (text, image, audio) lives in document or NoSQL stores such as Elasticsearch or MongoDB. It is raw input for the LLM (summarization, NER, sentiment). Extracted entities are merged with structured data, and embeddings go to a vector DB. *(Design Considerations)*

## Speech and digital humans
- Customer-service builds add speech and faces with **NVIDIA Riva** (speech AI), **ACE**, **Audio2Face NIM** and **Tokkio**. Examples include Deloitte avatars, Quantiphi avatars, SoftServe Digital Concierge, Infosys Cortex and EXL Smart Agent Assist. *(Three Building Blocks)*

## Generative model choice inside agents
- One workflow can mix models. The code-generation example uses **Qwen2.5-Coder-32B** to write code, **DeepSeek-R1** to reason, and **Llama 3.3 70B** for the ReAct supervisor, all served through NIM (OpenAI and other providers are also supported). *(Improve AI Code Generation)*
- In the NeMo Agent Toolkit config, the LLM is set under `llms:` (e.g. `_type: nim`, `model_name: nvidia/nemotron-3-super-120b-a12b`, `temperature: 0.0`, `chat_template_kwargs: {enable_thinking: false}`). *(Agent Toolkit overview)*

## Coverage gap

- The guide's multimodal reading is a 16-minute video whose description gives only the four steps. The notebook it links to isn't one of the guide's sources, so audio and vision model integration details are thin.
- Filled in **Beyond the Guide** (outside the guide's readings): [Multimodal Models and Embeddings](../Beyond%20the%20Guide/Multimodal%20Models%20and%20Embeddings.md)

## Sources

- [Building Multimodal AI RAG With LlamaIndex, NVIDIA NIM, and Milvus (video)](https://www.youtube.com/watch?v=NaT5Eo97_I0) — video description only
- [An Introduction to Large Language Models: Prompt Engineering and P-Tuning | NVIDIA Technical Blog](https://developer.nvidia.com/blog/an-introduction-to-large-language-models-prompt-engineering-and-p-tuning/)
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1)
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/) — listed under Domain 1
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — now the NeMo Agent Toolkit docs
