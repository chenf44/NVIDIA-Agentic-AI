---
subtopic: "6.1"
domain: "6. Knowledge Integration and Data Handling"
exam_weight: "10%"
objective: "Implement retrieval pipelines (RAG, embedded search, hybrid approaches)."
---

# Retrieval Pipelines (RAG and Hybrid Approaches)

> **Sub-topic 6.1** · Implement retrieval pipelines (RAG, embedded search, hybrid approaches).

## Why retrieval
- LLM knowledge stops at training time; a model trained in 2024 doesn't know 2025 events. LLMs also can't easily reach **company-specific information** such as internal guidelines or current technical documentation. *(TDS RAG and Fine-Tuning)*
- **RAG:** the model stays unchanged and the input is improved. External data is added **at inference** so the model stays current **without retraining**. *(TDS RAG and Fine-Tuning)*

## The RAG pipeline
1. **Query embedding:** convert the question to a vector with an embedding model (e.g. `text-embedding-ada-002`, `all-MiniLM-L6-v2`). This matches **similar concepts**, not just exact words.
2. **Vector search:** compare it with stored vectors using **Approximate Nearest Neighbors (ANN)**. **FAISS** suits high-performance search over large data; **ChromaDB** suits small to medium tasks.
3. **Context insertion:** add the retrieved passages to the prompt.
4. **Generation:** the LLM combines that context with its general language knowledge.
*(TDS RAG and Fine-Tuning)*
- Frameworks: **LangChain** links LLM calls to retrieval. **Hugging Face Transformers** provides `RagTokenizer` (input plus retrieved docs), `RagRetriever` (semantic search) and `RagSequenceForGeneration` (generates from them). *(TDS RAG and Fine-Tuning)*

## RAG vs fine-tuning
| | RAG | Fine-tuning |
|---|---|---|
| Model weights | Unchanged | Updated with new knowledge |
| Analogy | Looking it up in a library or wiki | Knowing it after studying for the exam |
| Upfront cost | Low | High (time, GPUs, high-quality data) |
| Inference cost and latency | Higher | Faster; no external search |
| Best when | Content is large or changes often; budget is limited | You need consistent domain behaviour, terms or style |
- Both need well-prepared data and both **reduce hallucinations**. *(TDS RAG and Fine-Tuning)*
- **RAFT (Retrieval Augmented Fine-Tuning):** fine-tune for domain terms and structure, then add RAG for current facts. "Deep expertise and real-time adaptability." *(TDS RAG and Fine-Tuning)*

## Hybrid and multimodal retrieval in the guide's other readings
- **AI-Q blueprint:** fast **semantic search + RAG + web search (Tavily)**. NeMo Retriever continuously extracts, embeds and indexes enterprise data so answers use current information. A Llama Nemotron reasoning model improves **retrieval and reranking** through problem decomposition and iterative refinement. *(AI-Q blueprint)*
- **Customer-service blueprint:** NeMo Retriever **embedding NIM** plus a **reranking NIM** finds the most relevant passages before they go to the LLM. *(Three Building Blocks)*
- **Multimodal RAG:** NeVA 22B and DePlot turn images and charts into text before embedding into Milvus. *(Multimodal RAG video)*

## Coverage gap

- The Domain 6 reading uses “hybrid” to mean RAG plus fine-tuning (RAFT). None of the readings describe keyword-plus-vector hybrid search or ranking fusion.
- Filled in **Beyond the Guide** (outside the guide's readings): [Hybrid Search and Reranking](../Beyond%20the%20Guide/Hybrid%20Search%20and%20Reranking.md) · [Multimodal Models and Embeddings](../Beyond%20the%20Guide/Multimodal%20Models%20and%20Embeddings.md)

## Sources

- [How to Make Your LLM More Accurate with RAG and Fine-Tuning | Towards Data Science](https://towardsdatascience.com/how-to-make-your-llm-more-accurate-with-rag-fine-tuning/)
- [AI Agents Blueprint: Designing Foundation Models and Agents for the Next Wave of AI](https://blogs.nvidia.com/blog/ai-agents-blueprint/) — listed under Domain 7; redirects to the NVIDIA blog post on the AI-Q blueprint
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/) — listed under Domain 1
- [Building Multimodal AI RAG With LlamaIndex, NVIDIA NIM, and Milvus (video)](https://www.youtube.com/watch?v=NaT5Eo97_I0) — listed under Domain 2; video description only
