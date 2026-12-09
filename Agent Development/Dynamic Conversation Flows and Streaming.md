---
subtopic: "2.5"
domain: "2. Agent Development"
exam_weight: "15%"
objective: "Develop dynamic conversation flows with real-time streaming and feedback mechanisms."
---

# Dynamic Conversation Flows and Streaming

> **Sub-topic 2.5** · Develop dynamic conversation flows with real-time streaming and feedback mechanisms.

## Serving a workflow for chat (NeMo Agent Toolkit)
- Start the server: `aiq serve --config_file=examples/simple_calculator/configs/config.yml`. Uvicorn runs on **`http://localhost:8000`**. At startup the ReAct agent fills its prompt's `tools` and `tool_names` and compiles the ReAct graph. *(Launching the UI)*
- Test it: `POST /generate` with `{"input_message": "...", "use_knowledge_base": true}` returns `{"value": "..."}`. *(Launching the UI)*
- UI: `git submodule update --init --recursive`, then `cd external/aiqtoolkit-opensource-ui && npm install && npm run dev` (needs **Node.js v18+**). Open `http://localhost:3000` (3001 if 3000 is taken). *(Launching the UI)*

## Streaming endpoints and settings
| Setting | Options |
|---|---|
| HTTP URL for chat completion | `/generate`, `/generate/stream`, `/chat`, **`/chat/stream`** (recommended for **streaming intermediate results**) |
| WebSocket URL | Connects to the running server; plus a **WebSocket schema** setting for the workflow |
| Theme | Light or dark |
- UI features: chat history; HTTP or WebSocket; turn intermediate steps **on or off**, expand them by default, or override steps with the same ID. *(Launching the UI)*

## Keeping multi-turn context
- During a conversation, queries and responses are **embedded** and retrieved later as context, so users don't repeat themselves. At the end, the agent **summarizes**, records **sentiment**, and stores the history for future sessions. *(Three Building Blocks)*
- The agent's next step comes from context: the ReAct agent picks tools based on input and observations instead of following a script. *(Design Considerations)*

## Feedback mechanisms
- **Explicit:** 👍/👎, 1–5 stars, text comments. Consistent negative feedback should raise an alert. *(MS Production Patterns)*
- **Implicit:** immediate rephrasing, repeated queries, retry clicks. Users repeating the same question is a sign the agent isn't working. *(MS Production Patterns)*
- The blueprint's operations pipeline gathers **user feedback**, sentiment, chat history and call summaries. Its analytics (average call time, time to resolution, CSAT) are **used as feedback to retrain the LLMs**. *(Three Building Blocks)*
- Online evaluation uses this feedback on live traffic and can run **shadow or A/B tests** that compare a new agent version against the old one in parallel. *(MS Production Patterns)*

## Coverage gap

- None of the Domain 2 readings cover streaming. This note uses Domain 3's toolkit UI page and Domain 1 and 3 readings for feedback.
- Filled in **Beyond the Guide** (outside the guide's readings): [Streaming Responses](../Beyond%20the%20Guide/Streaming%20Responses.md)

## Sources

- [Launching the NVIDIA Agent Intelligence Toolkit API Server and User Interface (1.1)](https://docs.nvidia.com/nemo/agent-toolkit/1.1/quick-start/launching-ui.html) — listed under Domain 3
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/) — listed under Domain 1
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1)
- [AI Agents for Beginners—Production Patterns | Microsoft](https://microsoft.github.io/ai-agents-for-beginners/10-ai-agents-production/) — listed under Domain 3
