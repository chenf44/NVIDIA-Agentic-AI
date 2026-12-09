---
subtopic: "10.1"
domain: "10. Human-AI Interaction and Oversight"
exam_weight: "5%"
objective: "Build intuitive UIs with user-in-the-loop interaction."
---

# User-in-the-Loop Interfaces

> **Sub-topic 10.1** · Build intuitive UIs with user-in-the-loop interaction.

## From one-time handover to selective engagement
- Older chatbots worked like text IVRs. At some point the conversation was **handed over once** to a live agent, who then owned it until it closed. *(AI Agents With HITL)*
- In agentic apps the context **isn't handed over in full**. Humans are engaged **selectively**, and automation **continues after** their input, so human involvement happens only when needed. *(AI Agents With HITL)*
- **Human as a tool:** the agent's tool list (Arxiv, HuggingFace, Bing or Serp search, etc.) can include a **human-in-the-loop tool**. When the agent doesn't know the next step or conclusion, it asks a live person a specific question. *(AI Agents With HITL)*

## Approval checkpoints in LangGraph
- Add an **interrupt** wherever human input is needed, or on **specific tools** that mustn't run until one or more people approve. *(AI Agents With HITL)*
- Human checks can sit **before** a node (grant approval) or **after** it (check a transaction afterwards). *(AI Agents With HITL)*
- Pattern:
  ```python
  memory = MemorySaver()
  graph = builder.compile(checkpointer=memory, interrupt_before=["step_3"])
  user_approval = input("Do you want to go to Step 3? (yes/no): ")
  ```
  The flow **pauses at the breakpoint** and waits for permission. *(AI Agents With HITL)*
- LangGraph Cloud deploys and scales these apps, and **Studio** helps with prototyping, debugging and sharing. *(AI Agents With HITL)*

## Escalation and control in the interface
- **Tiered oversight:** AI resolves common queries and **escalates sensitive or unresolved issues** to human agents. *(OneReach HITL)*
- Give overseers **intuitive dashboards** and the **authority to intervene or override**. *(OneReach HITL)*
- A platform-level HITL capability means **real-time escalation** from agents to human experts, monitoring and intervening in running automations, and feeding corrections back into future behaviour. *(OneReach HITL)*
- Customer service is the standard example: chatbots handle routine questions and complex ones go to people. *(Holistic AI HITL)*

## A concrete agent chat UI (NeMo Agent Toolkit)
- Run the workflow with `aiq serve` (Uvicorn on `localhost:8000`), then the open-source UI (`npm install && npm run dev`, Node.js 18+) on `localhost:3000`. *(Launching the UI)*
- UI features: **chat history**; HTTP or WebSocket connections; **intermediate steps** that can be shown, hidden, expanded by default or overridden by ID. *(Launching the UI)*
- The toolkit's UI is for chatting with agents, **visualizing output and debugging workflows**. *(Agent Toolkit overview)*

## Coverage gap

- None of the readings cover UI design principles (layout, accessibility, how to word confirmation prompts). The guidance here is about where humans enter the flow and what the UI shows.
- Filled in **Beyond the Guide** (outside the guide's readings): [Streaming Responses](../Beyond%20the%20Guide/Streaming%20Responses.md) · [UI Design for Human-Agent Interaction](../Beyond%20the%20Guide/UI%20Design%20for%20Human-Agent%20Interaction.md)

## Sources

- [AI Agents With Human-in-the-Loop | Medium](https://cobusgreyling.medium.com/ai-agents-with-human-in-the-loop-f910d0c0384b)
- [Human-in-the-Loop Agentic AI Systems | OneReach.ai](https://onereach.ai/blog/human-in-the-loop-agentic-ai-systems/)
- [Human-in-the-Loop AI | Holistic AI](https://www.holisticai.com/blog/human-in-the-loop-ai)
- [Launching the NVIDIA Agent Intelligence Toolkit API Server and User Interface (1.1)](https://docs.nvidia.com/nemo/agent-toolkit/1.1/quick-start/launching-ui.html) — listed under Domain 3
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — now the NeMo Agent Toolkit docs
