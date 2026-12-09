---
type: "beyond-the-guide"
related_subtopics: ["6.2"]
---

# Vector Index Tuning

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [6.2 Vector Database Configuration](../Knowledge%20Integration%20and%20Data%20Handling/Vector%20Database%20Configuration.md)

## Index families

| Index | Idea | Trade-off |
|---|---|---|
| FLAT | Exact brute-force search | Perfect recall, slowest at scale |
| IVF (IVF_FLAT, IVF_SQ8, IVF_PQ) | Cluster vectors, search only nearby clusters | Memory-efficient; suits very large top-K |
| HNSW | Multi-layer proximity graph | Usually higher QPS than IVF, but more memory |
| DiskANN | Graph kept on disk | For data bigger than RAM; disk I/O can bottleneck |
| GPU indexes (GPU_CAGRA, GPU_IVF_FLAT, GPU_IVF_PQ, GPU_BRUTE_FORCE) | Index built and searched on the GPU | For high-throughput search on NVIDIA GPUs |

*(Milvus index guide)*

- **Compression:** SQ8 cuts memory by about 75% versus 32-bit floats; PQ compresses 4–32×. PQ gives better recall than SQ at similar compression; SQ is faster. *(Milvus index guide)*
- **Filtering:** when a filter removes under 85% of data, graph indexes suit; 85–95%, IVF; over 98%, brute force. The guide says to test, since these rules don't always hold. *(Milvus index guide)*

## HNSW parameters

| Parameter | When set | Effect of raising it | Milvus default / recommended |
|---|---|---|---|
| `M` | Build | Better recall; more memory; slower build and search | 30 / 5–100 |
| `efConstruction` | Build | More accurate graph; longer build | 360 / 50–500 |
| `ef` | Search | Better recall; slower search; **no rebuild needed** | max(limit, 16) for kNN |

*(Milvus HNSW)*

## IVF parameters and metrics *(general knowledge)*
- `nlist` = number of clusters built; `nprobe` = clusters searched per query. Raising `nprobe` raises recall and latency.
- Distance metric must match how the embedding model was trained: L2, inner product, or cosine (cosine = inner product on normalised vectors).

## Exam angle
- "Recall too low, latency fine" → raise `ef` (HNSW) or `nprobe` (IVF) first: no rebuild.
- "Index doesn't fit in memory" → quantisation (PQ/SQ) or DiskANN.
- "Need maximum throughput on NVIDIA GPUs" → a GPU index such as CAGRA.

## Sources

- [Index Explained (Milvus docs)](https://milvus.io/docs/index-explained.md)
- [HNSW (Milvus docs)](https://milvus.io/docs/hnsw.md)
