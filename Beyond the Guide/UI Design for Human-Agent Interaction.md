---
type: "beyond-the-guide"
related_subtopics: ["1.1", "10.1"]
---

# UI Design for Human-Agent Interaction

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [1.1 Human-Agent Interaction Interfaces](../Agent%20Architecture%20and%20Design/Human-Agent%20Interaction%20Interfaces.md) · [10.1 User-in-the-Loop Interfaces](../Human-AI%20Interaction%20and%20Oversight/User-in-the-Loop%20Interfaces.md)

## Microsoft's 18 Guidelines for Human-AI Interaction
Published at CHI 2019 and validated with 49 design practitioners against 20 AI products. *(Guidelines paper / Microsoft Research)*

| Phase | Guidelines |
|---|---|
| Initially | G1 Make clear what the system can do · G2 Make clear how well it can do it |
| During interaction | G3 Time services based on context · G4 Show contextually relevant information · G5 Match relevant social norms · G6 Mitigate social biases |
| When wrong | G7 Support efficient invocation · G8 Support efficient dismissal · G9 Support efficient correction · G10 Scope services when in doubt · G11 Make clear why the system did what it did |
| Over time | G12 Remember recent interactions · G13 Learn from user behavior · G14 Update and adapt cautiously · G15 Encourage granular feedback · G16 Convey the consequences of user actions · G17 Provide global controls · G18 Notify users about changes |

*(Microsoft Research: Eighteen best practices)*

## Applying them to agents *(general knowledge)*
- **Show the plan** before long tasks, and live status while running (G1, G11).
- **Preview risky actions** (tool name + arguments) with approve / edit / reject (G9, G16; see [Escalation](Escalation%20and%20Human%20Oversight%20in%20Practice.md)).
- **Cite sources** for factual answers so users can check them (G11).
- **Easy correction and undo**, plus a thumbs up/down with a reason (G9, G15).
- **Ask, don't guess**, when a request is ambiguous (G10).

## Exam angle
- "Users don't trust the agent's answers" → explain reasoning and show sources (G11), make limits clear (G2).
- "Agent took an unwanted irreversible action" → confirmation step that shows consequences (G16).

## Sources

- [Guidelines for Human-AI Interaction (Microsoft Research publication)](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)
- [Guidelines for Human-AI Interaction: Eighteen best practices (Microsoft Research)](https://www.microsoft.com/en-us/research/?p=677448)
