---
type: "beyond-the-guide"
related_subtopics: ["9.4", "10.4"]
---

# Escalation and Human Oversight in Practice

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [9.4 Layered Safety Frameworks](../Safety%2C%20Ethics%2C%20and%20Compliance/Layered%20Safety%20Frameworks.md) · [10.4 Human Oversight and Intervention](../Human-AI%20Interaction%20and%20Oversight/Human%20Oversight%20and%20Intervention.md)

## There is no universal confidence threshold *(general knowledge)*
- No standard number says "escalate below 0.7". Thresholds are set per action by **risk**, then checked against eval data (how often the agent is wrong above and below the cut-off).
- Model confidence scores are often poorly calibrated, so combine them with rule-based triggers.

## Common escalation triggers *(general knowledge)*

| Trigger | Example |
|---|---|
| Action risk tier | Read-only → automatic; reversible → automatic + logged; irreversible or high-impact → human approval |
| Low confidence / disagreement | Two models or two samples disagree |
| Guardrail hit | PII, policy topic, jailbreak attempt |
| User request | "Let me talk to a person" |
| Repeated failure | Same tool fails after retries |

## Implementing approval in an agent framework
- In LangGraph, `interrupt()` pauses the graph, saves its state, and waits; the run resumes with the human's input via a `Command`. *(LangGraph docs)*
- A persistence layer (checkpointer) is required, so a paused run can wait indefinitely. *(LangGraph docs)*
- Typical decisions on a pending tool call: **approve**, **edit** the arguments, or **reject**. Interrupts can be conditional, pausing only some calls. *(LangChain HITL docs)*

## Exam angle
- "Agent must not delete records without sign-off" → human-in-the-loop approval on that tool, with state persisted while waiting.
- "Reduce reviewer load" → risk-tiered escalation, not reviewing everything.

## Sources

- [Human-in-the-loop (LangGraph docs)](https://docs.langchain.com/oss/python/langgraph/human-in-the-loop)
- [Add human-in-the-loop (LangGraph docs)](https://docs.langchain.com/oss/python/add-human-in-the-loop)
- [Human-in-the-loop middleware (LangChain docs)](https://docs.langchain.com/oss/python/langchain/human-in-the-loop/index.html)
