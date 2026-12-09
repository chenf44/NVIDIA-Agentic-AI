---
subtopic: "6.4"
domain: "6. Knowledge Integration and Data Handling"
exam_weight: "10%"
objective: "Conduct data quality checks, augmentation, and preprocessing."
---

# Data Quality, Augmentation, and Preprocessing

> **Sub-topic 6.4** · Conduct data quality checks, augmentation, and preprocessing.

## Baseline
- RAG and fine-tuning **both require well-prepared data**. Fine-tuning needs a **high-quality** set of inputs and desired outputs, such as QA pairs, clinical reports, or legal texts and judgments. *(TDS RAG and Fine-Tuning)*

## Quality checks on incoming data (TDS monitoring)
| Check | What to look for |
|---|---|
| **Schema** | Same feature set (columns missing or new?); data types match (e.g. "low/medium/high" appearing in a numeric 1–10 column) |
| **Missing data** | Missing share within the normal range overall and per feature. Scan for disguised missing values: "N/A", "NaN", "undefined", "999" |
| **Feature range** | Numeric min/max, allowed categorical values, new categories. Define from training data, common sense or domain experts; say explicitly when nulls are allowed |
| **Feature statistics** | Mean, min-max ratio, quantiles (catch a broken sensor stuck on one value); category frequencies; % vocabulary words for text |
| **Pipeline steps** | Validate inputs and outputs **at each transformation step** to locate broken joins or feature code |
- Use **Evidently** to compare training and production distributions. *(TDS Monitoring)*

## Curation at scale (NeMo)
- **Quality classifiers**, from cheapest to most expensive: fastText (CPU, trains in seconds) → BERT-style classifier → LLM labelling → reward-model labelling, best for fine-tuning or synthetic data. *(NeMo curation best practices)*
- **Fuzzy deduplication** is among the most expensive steps. Tune `num_buckets` and `hashes_per_bucket` against the Jaccard threshold, and keep partitions under about 2 GB. Run on GPU with a Dask `LocalCUDACluster` and RMM async allocation. *(NeMo curation best practices)*

## Augmentation and privacy tools (NeMo)
| Tool | Purpose |
|---|---|
| **NeMo Curator** | Clean, filter and prepare safe multimodal data |
| **NeMo Data Designer** | Domain-specific **synthetic datasets** from scratch |
| **NeMo Safe Synthesizer** | Synthetic versions of sensitive data with **no one-to-one mapping** to original records |
| **NeMo Anonymizer** | Context-aware anonymization of **PII** that keeps the useful insights |
| **NeMo User Sim** | Multi-turn user trajectories for evaluating agents |
*(NVIDIA NeMo)*
- Before data reaches a model, **anonymize it and strip PII** (e.g. social security numbers, addresses), and containerize data within its domain. *(Confluent)*
- Fine-tuning cost reducers: **LoRA** (train a few added parameters) and **QLoRA** (LoRA on quantized, e.g. 4-bit, weights). *(TDS RAG and Fine-Tuning)*

## Sources

- [How to Make Your LLM More Accurate with RAG and Fine-Tuning | Towards Data Science](https://towardsdatascience.com/how-to-make-your-llm-more-accurate-with-rag-fine-tuning/)
- [Monitoring Machine Learning Models in Production: How to Track Data Quality and Integrity](https://towardsdatascience.com/monitoring-machine-learning-models-in-production-how-to-track-data-quality-and-integrity-391435c8a299/) — listed under Domain 8
- [Best Practices—NVIDIA NeMo Framework User Guide (data curation)](https://docs.nvidia.com/nemo-framework/user-guide/latest/datacuration/bestpractices.html) — listed under Domain 7; read on 2 Dec 2026; by 9 Dec the link redirected to a 404 page
- [NVIDIA NeMo](https://www.nvidia.com/en-us/ai-data-science/products/nemo/) — listed under Domain 5
- [Agentic AI: The Top 5 Challenges and How to Overcome Them | Confluent](https://www.confluent.io/blog/agentic-ai-the-top-5-challenges-and-how-to-overcome-them/) — listed under Domain 3
