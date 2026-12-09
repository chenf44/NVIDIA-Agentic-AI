---
subtopic: "8.3"
domain: "8. Run, Monitor, and Maintain"
exam_weight: "7%"
objective: "Continuously benchmark deployed agents against prior versions."
---

# Benchmarking Against Prior Versions

> **Sub-topic 8.3** · Continuously benchmark deployed agents against prior versions.

## Structured evaluation process (IBM)
1. **Define goals and metrics:** purpose, expected outcomes, real-world use.
2. **Collect data:** representative datasets, simulated real-time scenarios, **annotated ground truth**. **Map every workflow step** (API calls, hand-offs to other agents, decisions) and the whole execution path.
3. **Test:** run in different environments, **possibly with different backbone LLMs**, and evaluate each step (e.g. RAG retrieval, API responses).
4. **Analyse:** compare with success criteria, or use **LLM-as-a-judge**. Right tool? Right function? Right context? Factually correct?
5. **Optimize and iterate:** tweak prompts, debug logic, reconfigure the architecture.
*(IBM Agent Evaluation)*
- Methods: **benchmark testing, human-in-the-loop assessment, A/B testing, real-world simulations**. Include **cost and efficiency** so you don't ship capable but expensive agents. *(IBM Agent Evaluation)*

## Comparing versions in production
- Confirm the **correct model version** is in production, and track **version history and predictions**. *(NVIDIA Monitoring Guide)*
- Degradation over time is expected, but **sudden major dips** need immediate investigation. *(NVIDIA Monitoring Guide)*
- Without ground truth, use **proxies** such as prediction drift. *(NVIDIA Monitoring Guide)*

## Running large comparison jobs
- Large eval jobs hit provider **rate limits**. Three remedies:
  1. **Client-side limiter:** `InMemoryRateLimiter(requests_per_second=0.1, check_every_n_seconds=0.1, max_bucket_size=10)` passed to `init_chat_model(..., rate_limiter=...)`.
  2. **Exponential backoff retries:** `.with_retry(stop_after_attempt=6)`, or tenacity / backoff without LangChain.
  3. **Concurrency cap:** `evaluate()/aevaluate(..., max_concurrency=4)`, which splits the dataset across threads.
*(LangSmith Rate Limiting)*

## Coverage gap

- None of the Domain 8 readings describe a specific regression-benchmark harness for comparing agent versions. Domain 3's offline/online evaluation loop and A/B or shadow testing cover this (see 3.1 and 3.2).
- Filled in **Beyond the Guide** (outside the guide's readings): [Comparing Agents with Statistics](../Beyond%20the%20Guide/Comparing%20Agents%20with%20Statistics.md)

## Sources

- [What Is AI Agent Evaluation? | IBM](https://www.ibm.com/think/topics/ai-agent-evaluation)
- [A Guide to Monitoring Machine Learning Models in Production | NVIDIA](https://developer.nvidia.com/blog/a-guide-to-monitoring-machine-learning-models-in-production)
- [Smith LangChain Model Evaluation: Rate Limiting](https://docs.smith.langchain.com/evaluation/how_to_guides/rate_limiting) — redirects to docs.langchain.com/langsmith
