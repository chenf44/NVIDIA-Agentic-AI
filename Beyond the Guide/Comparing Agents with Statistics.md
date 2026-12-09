---
type: "beyond-the-guide"
related_subtopics: ["3.2", "3.5", "8.3"]
---

# Comparing Agents with Statistics

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [3.2 Comparing Agent Performance](../Evaluation%20and%20Tuning/Comparing%20Agent%20Performance.md) · [3.5 Analyzing Evaluation Results](../Evaluation%20and%20Tuning/Analyzing%20Evaluation%20Results.md) · [8.3 Benchmarking Against Prior Versions](../Run%2C%20Monitor%2C%20and%20Maintain/Benchmarking%20Against%20Prior%20Versions.md)

## Why a raw score difference isn't enough
- An eval score is an estimate. Report the **standard error of the mean (SEM)**; a 95% confidence interval is mean ± 1.96 × SEM. *(Anthropic: statistical approach to evals)*
- When questions come in related groups (e.g. several questions per passage), use **clustered standard errors**; on popular evals these were over three times the naive ones. *(Anthropic: statistical approach to evals)*
- When comparing two versions on the same questions, analyse the **question-level paired differences**, not two separate averages. *(Adding Error Bars to Evals)*
- Reduce noise by **resampling** answers several times per question. *(Adding Error Bars to Evals)*
- Caution: CLT-based error bars can badly underestimate uncertainty when there are fewer than a few hundred data points. *(Bowyer et al.)*

## A regression harness for agent versions *(general knowledge)*
1. A fixed, versioned **golden set** of tasks with expected outcomes or rubrics.
2. Pin everything that defines a version: model, prompts, tool schemas, retrieval index.
3. Run the old and new versions on the **same items** and compare pairwise.
4. Gate the release: no significant drop on any critical slice, plus cost and latency limits.
5. In production, follow with **shadow** traffic or a **canary** before full rollout.

## Exam angle
- "New agent scores 2 points higher on 100 questions — ship it?" → not without error bars and a paired comparison.
- "Compare versions safely in production" → shadow or canary, then A/B.

## Sources

- [A statistical approach to model evaluations (Anthropic)](https://www.anthropic.com/research/statistical-approach-to-model-evals)
- [Adding Error Bars to Evals (arXiv:2411.00640)](https://arxiv.org/abs/2411.00640)
- [Position: Don't use the CLT in LLM evals with fewer than a few hundred datapoints (arXiv:2503.01747)](https://arxiv.org/abs/2503.01747)
