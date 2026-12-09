---
type: "beyond-the-guide"
related_subtopics: ["1.7", "6.5"]
---

# Knowledge Graphs in Practice

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [1.7 Knowledge Graphs for Relational Reasoning](../Agent%20Architecture%20and%20Design/Knowledge%20Graphs%20for%20Relational%20Reasoning.md) · [6.5 Real-Time Reasoning over Structured and Unstructured Knowledge](../Knowledge%20Integration%20and%20Data%20Handling/Real-Time%20Reasoning%20over%20Structured%20and%20Unstructured%20Knowledge.md)

## Basics *(general knowledge)*
- A knowledge graph stores **entities** (nodes), **relationships** (edges) and their properties, e.g. `(Supplier A)-[SHIPS_TO]->(Plant 3)`.
- Common stores: property-graph databases (queried with languages such as Cypher) and RDF triple stores (queried with SPARQL).
- Graphs answer **multi-hop** questions ("which plants depend on suppliers in region X?") that similarity search handles poorly.

## GraphRAG: building a graph from documents
- Indexing: split text into units → extract entities, relationships and claims → cluster the graph hierarchically (Leiden) → summarise each community bottom-up. *(GraphRAG docs)*
- Query modes: **Global** (corpus-wide questions, uses community summaries), **Local** (a specific entity and its neighbours), **DRIFT** (local plus community context), **Basic** (plain top-k vector search). *(GraphRAG docs)*
- Beats baseline RAG when answers require **connecting scattered facts** through shared attributes, or **holistic understanding** of a large collection. *(GraphRAG docs)*
- The docs recommend tuning the extraction prompts; defaults may not give the best results. *(GraphRAG docs)*

## Vector RAG vs graph RAG *(general knowledge)*

| | Vector RAG | Graph RAG |
|---|---|---|
| Good at | "Find passages like this question" | Relationships, multi-hop, "summarise the whole corpus" |
| Cost | Cheap to index | Expensive indexing (LLM extraction) |
| Weakness | Misses connections across documents | Extraction errors become graph errors |

## Exam angle
- "Relational reasoning", "multi-hop", "how are X and Y connected" → knowledge graph / GraphRAG.
- "Find similar text" → vector search.

## Sources

- [Microsoft GraphRAG documentation](https://microsoft.github.io/graphrag/)
