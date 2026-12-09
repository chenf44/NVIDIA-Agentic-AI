---
type: "beyond-the-guide"
related_subtopics: ["1.6", "5.2", "5.3"]
---

# Logic Trees and Tree-Search Reasoning

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [1.6 Logic Trees, Prompt Chains, and Stateful Orchestration](../Agent%20Architecture%20and%20Design/Logic%20Trees%2C%20Prompt%20Chains%2C%20and%20Stateful%20Orchestration.md) · [5.2 Chain-of-Thought and Task Decomposition](../Cognition%2C%20Planning%2C%20and%20Memory/Chain-of-Thought%20and%20Task%20Decomposition.md) · [5.3 Multi-Step Planning Strategies](../Cognition%2C%20Planning%2C%20and%20Memory/Multi-Step%20Planning%20Strategies.md)

## Chain → tree → graph

| Structure | What the model does | Cost | Use when |
|---|---|---|---|
| Chain of thought | One line of reasoning steps | Lowest | Most multi-step questions |
| **Tree of Thoughts (ToT)** | Explores several reasoning paths, scores them, backtracks | Many more LLM calls | Problems where an early wrong step ruins the answer |
| **Graph of Thoughts (GoT)** | Thoughts are nodes; they can be merged, refined and fed back | Varies by task | Tasks that combine partial results (sorting, merging, summarising) |

## Tree of Thoughts
- Generalizes chain-of-thought: the model considers multiple reasoning paths ("thoughts"), self-evaluates them, and can look ahead or backtrack. *(ToT paper)*
- Game of 24: GPT-4 with chain-of-thought solved 4% of tasks; with ToT, 74%. *(ToT paper)*

## Graph of Thoughts
- Models LLM reasoning as an arbitrary graph: thoughts are vertices, dependencies are edges. Thoughts can be combined, distilled or refined through feedback loops. *(GoT paper)*
- On sorting, quality rose 62% over ToT while cost fell by more than 31%. *(GoT paper)*

## Hand-written logic trees in agents *(general knowledge)*
- A **logic (decision) tree** is explicit if-then routing that you write: "if refund > $500 → human review; else → auto-approve".
- Use it where behaviour must be **predictable and auditable** (compliance, approvals). Use ToT-style search where the path is unknown and quality matters more than cost.
- Many production agents mix the two: a fixed decision tree for routing, with LLM reasoning inside each branch.

## Exam angle
- "Explore alternatives / backtrack / lookahead" → Tree of Thoughts.
- "Deterministic, auditable routing" → explicit decision tree or state graph, not free LLM reasoning.

## Sources

- [Tree of Thoughts: Deliberate Problem Solving with LLMs (arXiv:2305.10601)](https://arxiv.org/abs/2305.10601)
- [Graph of Thoughts: Solving Elaborate Problems with LLMs (arXiv:2308.09687)](https://arxiv.org/abs/2308.09687)
