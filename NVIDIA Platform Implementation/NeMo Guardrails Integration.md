---
subtopic: "7.1"
domain: "7. NVIDIA Platform Implementation"
exam_weight: "7%"
objective: "Integrate NVIDIA NeMo Guardrails for compliance and safety enforcement."
---

# NeMo Guardrails Integration

> **Sub-topic 7.1** · Integrate NVIDIA NeMo Guardrails for compliance and safety enforcement.

## What it is
- An **open-source library of programmable safety and security controls** for LLM and agentic apps (Apache 2.0, `pip install nemoguardrails`, Python 3.11–3.13). Agents run commands, call APIs, query data and read the web. Conversational apps apply input and output checks, and RAG systems filter retrieved content and check answers against evidence. *(NeMo Guardrails GitHub)*
- **Library vs microservice:** the library is a PyPI package in a self-managed Python environment that scales at the app level. The **microservice** is a container on **Kubernetes with Helm**, scaled by the orchestrator. Both use the **same YAML and Colang** config, so you develop locally and deploy to production. *(NeMo Guardrails docs)*
- Building blocks: **rails** (checks at configured points), **YAML configuration** (models, prompts, rails, tracing), **Colang flows**, **custom actions** (Python functions, tools, APIs) and **runtime interfaces** (Python SDK, API server, hooks server, gateway). *(NeMo Guardrails docs)*

## How rails work (paper)
- Rails control LLM output: avoid harmful topics, follow a dialogue path, use a style, extract structured data. Unlike **embedded rails** from alignment training, programmable rails are added **at runtime**, are **independent of the LLM**, and are **interpretable**. *(arXiv:2310.10501)*
- The runtime acts as a **proxy between the user and the LLM**, working as an event-driven **dialogue manager** that interprets **Colang**. **Canonical forms** (LLM-generated, intent-like meanings) and flows are indexed in a vector DB (Annoy, FAISS) to pick few-shot examples. *(arXiv:2310.10501)*
- **Three runtime stages:** (1) generate the user canonical form → (2) decide next steps (a matching predefined flow, or the LLM generalizes) → (3) generate the bot message. If the next step for a political question is "bot inform cannot answer", the bot deflects. *(arXiv:2310.10501)*
- **Topical rails** steer dialogue. **Execution rails** are custom Python actions on LLM input and output, called from Colang with `execute`. *(arXiv:2310.10501)*

## Built-in safety rails (paper)
| Rail | Mechanism |
|---|---|
| **Fact-checking** | Entailment: is the bot response grounded in the retrieved evidence? (yes/no prompt) |
| **Hallucination** | Self-consistency, SelfCheckGPT-style: sample *n* answers and check agreement |
| **Input moderation (jailbreak)** | A well-aligned LLM checks the user message before the dialogue system |
| **Output moderation** | Checks the response is legal, ethical and not harmful before returning it |
*(arXiv:2310.10501)*

## Current library: two integration modes
| Mode | How it works | APIs |
|---|---|---|
| **Check mode** | Your app or agent calls the LLM and tools; send prompts, responses, **tool calls** or **tool results** for a verdict | `check_async()` (IORails engine, `RailType.TOOL_CALL` / `TOOL_RESULT`), `POST /v1/checks`, hooks server for coding agents |
| **Proxy mode** | Route model requests through the library; input rails can block, output rails check | `generate_async()`, `stream_async()`, `POST /v1/chat/completions` |
- Streaming: the default `stream_first: true` delivers chunks **before** checking. Set `rails.output.streaming.stream_first: false` to check every chunk first. *(NeMo Guardrails GitHub)*
- **v0.25.0 deprecates `LLMRails`** (removal no earlier than 0.27.0). Use `Guardrails` for new integrations. *(NeMo Guardrails GitHub)*

## Guardrail catalog
- Content safety, topic control, **jailbreak detection**, **injection detection** (code, SQL, template and XSS patterns in output), **sensitive data and PII** detect-or-mask, **fact-checking and hallucination**, **tool-call and tool-result validation**, per-tool safety checks, **regex and CEL** rules, LLM self-checks, language detection, and third-party services. *(NeMo Guardrails GitHub)*
- NVIDIA safety models: Nemotron 3.5 Content Safety, Nemotron Content Safety Reasoning 4B, Llama 3.1 Nemotron Safety Guard 8B V3. Scan for vulnerabilities with **garak**. *(NeMo Guardrails GitHub)*
- Quickstart: a **CEL** rule blocks a refund tool call over a **$500 limit**, with no model needed (`$50: passed`, `$5000: blocked`). *(NeMo Guardrails GitHub)*

## Latency
- Benchmarked added latency at concurrency 64: **IORails p50 13 ms vs LLMRails 93 ms** (p99 126 ms vs 2,094 ms). Turn on IORails with `NEMO_GUARDRAILS_IORAILS_ENGINE=true`. *(NeMo Guardrails GitHub)*

## Sources

- [NVIDIA NeMo Guardrails | GitHub](https://github.com/NVIDIA/NeMo-Guardrails) — now NVIDIA-NeMo/Guardrails
- [NeMo Guardrails | NVIDIA Developer](https://developer.nvidia.com/nemo-guardrails) — redirects to the NeMo Guardrails library overview docs
- [Large Language Models Are in Context Learners | arXiv:2310.10501](https://arxiv.org/abs/2310.10501) — listed under Domain 5; link resolves to the paper “NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails”
