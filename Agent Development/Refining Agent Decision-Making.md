---
subtopic: "2.6"
domain: "2. Agent Development"
exam_weight: "15%"
objective: "Evaluate and refine agent decision-making strategies."
---

# Refining Agent Decision-Making

> **Sub-topic 2.6** · Evaluate and refine agent decision-making strategies.

## Comparing orchestration strategies
| Dimension | Structured (fixed agents) | Dynamic (ReAct tools) | Hybrid |
|---|---|---|---|
| Orchestration | Global Agent calls agents in order | LangChain reasoning chooses tools | Fixed agents plus dynamic tools |
| Monitoring | Tracks active agent; updates state by hand | Implicit, through observation and reasoning | Both |
| Error handling | Retry logic with a limit | Memory lets tools be retried | Both |
| Adaptability | Limited | Full | Partial |
| Debugging | Easy | Harder (abstracted logic) | Medium |
*(Design Considerations)*
- Choose by how much **transparency vs flexibility** the use case needs. Static is best for predictable sequences; dynamic for varied inputs. *(Design Considerations)*

## Structured decision logic
- The fraud **Decision Recommender** weighs risk score, confidence thresholds, **customer tier** (high-value clients may skip soft declines) and the **historical false-positive rate** for similar profiles. It then chooses **approve, soft decline (OTP), hard block, or manual review**. *(Catch Me If You Can)*
- The **Feedback Integration Loop** learns from analyst overrides, fraud labels after the event, and dispute outcomes. It tunes each agent's prompts and weights **without full retraining**. Results: **precision +18%, false positives −30%**, and analysts use Agent 4's rationales directly. *(Catch Me If You Can)*
- Next steps planned: real-time embeddings over streaming **Kafka**, real-time feature stores, and **reinforcement-learning** policies for choosing risk actions. *(Catch Me If You Can)*

## Reflection-driven refinement
- Reasoning models (DeepSeek-R1, OpenAI o1) explore several reasoning paths within one chain of thought. **Search methods** such as beam search explore branches scored by a verifiable outcome. *(Improve AI Code Generation)*
- In test-driven code generation, **DeepSeek-R1 reflects on failed tests** and guides the code model. Iteration is limited only by compute, because correctness is verifiable. *(Improve AI Code Generation)*
- Design choice: **flexible** agents (shell, editor, browser, few instructions) vs **structured** agents (predefined steps) vs **flow engineering** in between. *(Improve AI Code Generation)*

## Fixing bad decisions
| Problem | Fix |
|---|---|
| Inconsistent behaviour | Clearer prompts and objectives; split into subtasks across agents |
| Continuous loops | Clear **termination conditions**; a larger reasoning model for complex planning |
| Bad tool use | Validate tools on their own; refine parameters and names |
| Multi-agent inconsistency | Distinct prompts per agent; a **routing or controller agent** |
*(MS Production Patterns)*

## Measuring decisions
- Use the NeMo Agent Toolkit **evaluation system** to validate accuracy and the **profiler** (tokens and timing per agent and tool) to find bottlenecks. *(Agent Toolkit overview)*
- `aiq eval` checks workflows against expected outputs. Swapping models or tools in the config allows quick A/B comparisons. *(Improve AI Code Generation)*

## Sources

- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1)
- [Catch Me If You Can: A Multi-Agent Framework for Financial Fraud Detection](https://medium.com/@mariaprokofieva/catch-me-if-you-can-a-multi-agent-framework-for-financial-fraud-detection-03faa7caba7c) — listed under Domain 1
- [Improve AI Code Generation Using NVIDIA Agent Intelligence Toolkit](https://developer.nvidia.com/blog/improve-ai-code-generation-using-nvidia-agent-intelligence-toolkit/) — listed under Domains 7 and 10; now titled Improve AI Code Generation Using NVIDIA NeMo Agent Toolkit
- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/) — listed under Domain 3
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — now the NeMo Agent Toolkit docs
