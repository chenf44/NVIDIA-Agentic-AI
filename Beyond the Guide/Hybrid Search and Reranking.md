---
type: "beyond-the-guide"
related_subtopics: ["6.1", "6.5"]
---

# Hybrid Search and Reranking

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [6.1 Retrieval Pipelines (RAG and Hybrid Approaches)](../Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md) · [6.5 Real-Time Reasoning over Structured and Unstructured Knowledge](../Knowledge%20Integration%20and%20Data%20Handling/Real-Time%20Reasoning%20over%20Structured%20and%20Unstructured%20Knowledge.md)

## Two meanings of "hybrid"
- In the guide's own Domain 6 reading, "hybrid" means **RAG plus fine-tuning** (RAFT) — see [6.1 Retrieval Pipelines (RAG and Hybrid Approaches)](../Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md).
- In search engineering, "hybrid search" means **keyword + vector** retrieval combined. Exam questions use both; read the options.

## Keyword vs vector *(general knowledge)*

| | Keyword (e.g. BM25) | Dense vector |
|---|---|---|
| Strong at | Exact terms: product codes, error IDs, names | Paraphrases and meaning |
| Weak at | Synonyms ("car" vs "vehicle") | Rare exact tokens, new jargon |

Hybrid search runs both and fuses the result lists.

## Reciprocal Rank Fusion (RRF)
- Each document's fused score is the sum of `1 / (k + rank)` over every result list it appears in (rank starts at 1). *(Elasticsearch RRF)*
- `k` (`rank_constant`) defaults to 60; a higher value gives lower-ranked documents more influence. *(Elasticsearch RRF)*
- RRF uses **positions only**, so BM25 scores and vector similarities never need to be normalised onto one scale, and there are no weights to tune. *(Elasticsearch RRF)*
- The alternative is a weighted sum of normalised scores, which needs tuning. *(general knowledge)*

## Reranking *(general knowledge)*
- Retrieve a wide candidate set (e.g. top 50) cheaply, then re-score the candidates with a slower, more accurate **cross-encoder reranker**, and keep the top few for the prompt.
- Reranking improves precision; it can't recover documents the first stage missed.

## Exam angle
- "Queries contain exact part numbers **and** natural-language questions" → hybrid keyword + vector with RRF.
- "Relevant documents retrieved but ranked too low" → add a reranker.

## Sources

- [Reciprocal rank fusion (Elasticsearch reference)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)
