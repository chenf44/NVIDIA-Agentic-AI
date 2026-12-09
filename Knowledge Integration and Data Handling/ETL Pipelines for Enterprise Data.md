---
subtopic: "6.3"
domain: "6. Knowledge Integration and Data Handling"
exam_weight: "10%"
objective: "Build extract, transform, and load (ETL) pipelines to integrate enterprise or client data sources."
---

# ETL Pipelines for Enterprise Data

> **Sub-topic 6.3** · Build extract, transform, and load (ETL) pipelines to integrate enterprise or client data sources.

## Why enterprise data integration
- Models can't reach internal guidelines or current documentation. RAG connects them to a store of **PDFs, wiki pages and internal FAQs**, e.g. a support bot answering HR and IT questions from current policies. *(TDS RAG and Fine-Tuning)*

## An agentic ETL pipeline (worked example)
- Goal: **extract, transform and integrate** structured data from unstructured customer reviews, merge it with transaction records, and **generate metadata** about data quality. *(Design Considerations)*
| Stage | Agent | Work |
|---|---|---|
| Setup | ColumnNameAgent | Parse column name and description pairs into a dictionary |
| Setup | ChainCreationAgent | Build a LangChain + local LLM **NER** chain |
| **Extract** | EntityExtractionAgent | Pull entities (e.g. CustomerName, PurchaseDate) from review text |
| **Transform** | DataCombinationAgent | **Merge** entities with the existing structured dataset |
| **Load** | DatabaseAgent | Store the merged data in **SQLite** |
| Profile | MetadataExtractionAgent | Column details and statistics |
*(Design Considerations)*

## Enterprise-scale ingestion
- **Customer-service blueprint:** pipeline administrators use the **ingestion pipeline** to load **structured** data (customer profiles, order history, order status) and **unstructured** data (manuals, product catalog, FAQs) into the databases. *(Three Building Blocks)*
- **AI-Q:** **NeMo Retriever extraction** ingests and indexes **structured, semi-structured and unstructured** data (text, PDFs, images, tables, databases), reported **up to 15x faster** and at **petabyte scale**. It connects to **ERP, CRM, data warehouses, documents, images and chat logs**. *(AI-Q blueprint)*
- **Streaming ETL:** **Apache Kafka and Kafka Connect** bring in data from many sources and **Apache Flink** communicates with other models, so agents stay grounded in **fresh** data. *(Confluent)*

## Loading data for fine-tuning
- Prepare input/response pairs. OpenAI-style **JSONL** chat format uses `system`, `user` and `assistant` roles. Other formats: CSV, JSON, PyTorch datasets. *(TDS RAG and Fine-Tuning)*

## Coverage gap

- None of the readings cover ETL tooling (schedulers, CDC, orchestration frameworks). The examples are agent pipelines and NVIDIA ingestion services.
- Filled in **Beyond the Guide** (outside the guide's readings): [ETL and Change Data Capture for RAG](../Beyond%20the%20Guide/ETL%20and%20Change%20Data%20Capture%20for%20RAG.md)

## Sources

- [How to Make Your LLM More Accurate with RAG and Fine-Tuning | Towards Data Science](https://towardsdatascience.com/how-to-make-your-llm-more-accurate-with-rag-fine-tuning/)
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/) — listed under Domain 1
- [AI Agents Blueprint: Designing Foundation Models and Agents for the Next Wave of AI](https://blogs.nvidia.com/blog/ai-agents-blueprint/) — listed under Domain 7; redirects to the NVIDIA blog post on the AI-Q blueprint
- [Agentic AI: The Top 5 Challenges and How to Overcome Them | Confluent](https://www.confluent.io/blog/agentic-ai-the-top-5-challenges-and-how-to-overcome-them/) — listed under Domain 3
