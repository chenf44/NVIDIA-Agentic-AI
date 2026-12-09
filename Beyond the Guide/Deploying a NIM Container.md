---
type: "beyond-the-guide"
related_subtopics: ["7.2"]
---

# Deploying a NIM Container

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [7.2 NIM Microservices Deployment](../NVIDIA%20Platform%20Implementation/NIM%20Microservices%20Deployment.md)

## Steps (NIM for LLMs)
1. **Check the GPU runtime:** `docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi` should list your GPUs. *(NIM docs 1.x)*
2. **Get an NGC Personal API key** (legacy keys aren't supported) and export it as `NGC_API_KEY`. *(NIM docs 1.15)*
3. **Log in to the registry:** `docker login nvcr.io` with username `$oauthtoken` and the key as password. *(NIM docs, latest getting started)*
4. **Run the container** with a cache mount and port mapping: *(NIM docs 2.1.5 quickstart)*

```bash
docker run --gpus=all \
  -e NGC_API_KEY=$NGC_API_KEY \
  -v "$LOCAL_NIM_CACHE:/opt/nim/.cache" \
  -p 8000:8000 \
  $NIM_LLM_IMAGE
```

- The **cache mount** stops the model being re-downloaded on every restart. *(NIM docs 2.0.3)*
- Some images can pull models with a Hugging Face token instead; for eligible public-catalog NIMs, the NGC key and Docker login are optional. *(NIM docs 2.x)*
- Once running, send requests to port 8000; NIM exposes an OpenAI-compatible API (e.g. `/v1/chat/completions`). *(general knowledge — check your version's docs)*

## What each flag is for

| Flag | Purpose |
|---|---|
| `--gpus=all` | Give the container the GPUs |
| `-e NGC_API_KEY` | Authenticate the model download |
| `-v …:/opt/nim/.cache` | Persist downloaded weights |
| `-p 8000:8000` | Expose the API port |

## Exam angle
- "Container restarts slowly because it re-downloads the model" → mount a local cache.
- "Fastest way to serve an optimised model behind a standard API" → NIM.

## Sources

- [Get Started with NVIDIA NIM for LLMs (latest)](https://docs.nvidia.com/nim/large-language-models/latest/getting-started.html)
- [NIM for LLMs 2.1.5 quickstart](https://docs.nvidia.com/nim/large-language-models/2.1.5/get-started/quickstart.html)
- [NIM for LLMs 2.0.3 quickstart](https://docs.nvidia.com/nim/large-language-models/2.0.3/get-started/quickstart.html)
- [NIM for LLMs 1.15.0 getting started](https://docs.nvidia.com/nim/large-language-models/1.15.0/getting-started.html)
- [NIM for LLMs 1.1.0 getting started](https://docs.nvidia.com/nim/large-language-models/1.1.0/getting-started.html)
