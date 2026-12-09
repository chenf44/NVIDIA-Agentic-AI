---
subtopic: "3.3"
domain: "3. Evaluation and Tuning"
exam_weight: "13%"
objective: "Collect and integrate structured user feedback for iterative improvements."
---

# Structured User Feedback

> **Sub-topic 3.3** · Collect and integrate structured user feedback for iterative improvements.

## Types of feedback
| Type | Signals | What it tells you |
|---|---|---|
| **Explicit** | 👍/👎, ⭐1–5, text comments | Consistent negatives should **trigger an alert** |
| **Implicit** | Immediate rephrasing, repeated queries, retry clicks | Repeated identical questions mean the agent isn't working |
*(MS Production Patterns)*

## Feeding feedback back in
- Online evaluation collects implicit and explicit feedback. New failure cases go back into the **offline test set**, closing the evaluation loop. *(MS Production Patterns)*
- Observability data supports **continuous improvement**: production insights guide offline experiments and provide data for **fine-tuning**. *(MS Production Patterns)*
- **Feedback and revision → systemic improvement:** agentic systems adjust workflows using feedback and then feed recorded results into a loop "commonly known… as the **data flywheel**", improving accuracy and efficiency over time. *(Oracle)*
- NVIDIA describes the same idea: agents improve through a **data flywheel** in which **human and AI feedback** refine models. *(NVIDIA AI)*
- Scope limits should include **feedback loops** so results keep improving, along with decision thresholds that trigger human intervention. *(Oracle)*

## Feedback for the agent's reasoning
- A "**critical thinker**" model gives feedback on the planner's output and the agents' execution. "The more feedback created… the better the outputs." *(Confluent)*
- It must be trained on data grounded in reality: goals, plans, actions and results, which "can require many iterations", possibly **hundreds or thousands** of plans and results. *(Confluent)*
- LLM output became more consistent through fine-tuning and **human feedback loops**; agentic AI needs the same effort to become predictable. *(Confluent)*

## Feedback from people at work
- **Feed employee feedback into model training** and celebrate early wins. Experimenting with agents and giving feedback on outcomes reduces perceived risk. *(CapTech)*
- UPS (ORION routing) credits **drivers' feedback loops** and training as major factors in about **$300M a year** in savings. *(CapTech)*
- **Co-pilot mode:** the AI makes suggestions while staff watch and learn from its behaviour, then autonomy grows gradually. *(CapTech)*
- **70%** of AI adoption failures come from process or people issues, not technical ones, so engage change champions from pilot to rollout. *(CapTech)*

## Sources

- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/)
- [Agentic AI: The Next Big Thing in Artificial Intelligence | Oracle](https://www.oracle.com/artificial-intelligence/agentic-ai/)
- [Powering the Next Generation of AI Agents | NVIDIA](https://www.nvidia.com/en-us/ai/)
- [Agentic AI: The Top 5 Challenges and How to Overcome Them | Confluent](https://www.confluent.io/blog/agentic-ai-the-top-5-challenges-and-how-to-overcome-them/)
- [Navigating the Challenges: 5 Common Pitfalls in Agentic AI Adoption | CapTech](https://www.captechconsulting.com/articles/navigating-the-challenges-5-common-pitfalls-in-agentic-ai-adoption)
