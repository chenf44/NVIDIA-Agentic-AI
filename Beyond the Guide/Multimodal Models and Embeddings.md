---
type: "beyond-the-guide"
related_subtopics: ["2.2", "6.1", "7.5"]
---

# Multimodal Models and Embeddings

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [2.2 Generative and Multimodal Model Integration](../Agent%20Development/Generative%20and%20Multimodal%20Model%20Integration.md) · [6.1 Retrieval Pipelines (RAG and Hybrid Approaches)](../Knowledge%20Integration%20and%20Data%20Handling/Retrieval%20Pipelines%20%28RAG%20and%20Hybrid%20Approaches%29.md) · [7.5 Multimodal Input Pipelines on NVIDIA Hardware](../NVIDIA%20Platform%20Implementation/Multimodal%20Input%20Pipelines%20on%20NVIDIA%20Hardware.md)

## Multimodal embeddings
- A multimodal embedding model maps text and images into **one shared vector space**, so a sentence and a picture with the same meaning land close together. This enables **cross-modal retrieval** (text query → image result). *(general knowledge)*
- **CLIP** was trained from scratch on 400 million image–text pairs by learning to predict which caption goes with which image. It transfers zero-shot to new tasks and matched ResNet-50's ImageNet accuracy without using ImageNet's training examples. *(CLIP paper)*
- **SigLIP** replaces the softmax-normalised contrastive loss with a pairwise **sigmoid** loss. It needs no global normalisation across the batch, so it scales to larger batches and also does better at small ones; about 32k is described as a sufficient batch size. *(SigLIP paper)*

## Three ways to index mixed text + images *(general knowledge)*

| Strategy | How | Trade-off |
|---|---|---|
| **Shared embedding space** (CLIP/SigLIP) | Embed text chunks and images with the same model | True semantic search across both; best default for diagrams and photos |
| Convert everything to text | OCR, captions, ASR transcripts, then text embeddings | Simple, but loses what the picture shows |
| Separate indexes per modality | One text index, one image index, fuse results | Flexible, but needs a fusion step (see [Hybrid Search](Hybrid%20Search%20and%20Reranking.md)) |

- Audio is usually transcribed with speech recognition first, then handled as text. *(general knowledge)*

## Exam angle
- "Semantic search across text **and** images/diagrams" → multimodal embedding model in a shared vector space.
- Options that throw away the images, rely on keyword metadata, or only classify images are traps.

## Sources

- [Learning Transferable Visual Models From Natural Language Supervision — CLIP (arXiv:2103.00020)](https://arxiv.org/abs/2103.00020)
- [Sigmoid Loss for Language Image Pre-Training — SigLIP (arXiv:2303.15343)](https://arxiv.org/abs/2303.15343)
