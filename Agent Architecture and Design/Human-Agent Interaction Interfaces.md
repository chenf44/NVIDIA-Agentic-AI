---
subtopic: "1.1"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Design user interfaces for intuitive human-agent interaction."
---

# Human-Agent Interaction Interfaces

> **Sub-topic 1.1** · Design user interfaces for intuitive human-agent interaction.

## The UI's job in an agent stack
- In the layered architecture of an agentic NeMo system, the **User Interface** is the first layer and the end user's main entry point. It can be a chatbot, a web portal, a mobile app or a voice assistant. *(Agentic NeMo)*
- It has two responsibilities: **capture user input securely** and **present the agent's output in a clear, accessible format**. *(Agentic NeMo)*
- Behind the UI sits an **API Gateway** that handles authentication, authorization, request routing, load balancing and traffic management before the query reaches the planning layer. *(Agentic NeMo)*

## The UI in NVIDIA's customer-service blueprint
- The blueprint has three functional parts: a data ingestion and retrieval pipeline, the **AI agent** (which users reach through a UI), and an **operations pipeline**. *(Three Building Blocks)*
- Multi-turn memory exists partly for the user's benefit: earlier queries and responses are embedded and retrieved later, so customers **don't have to repeat information** they've already given. *(Three Building Blocks)*
- The operations pipeline gives **operators** their own view: chat history, user feedback, sentiment analysis, call summaries, and analytics such as average call time, time to resolution and customer satisfaction. *(Three Building Blocks)*
- The blueprint can be connected to the **digital human AI Blueprint** to give the assistant a humanlike interface. *(Three Building Blocks)*

## Interface patterns from partner builds
| Partner | Interface feature |
|---|---|
| Tech Mahindra | Digital-human training system where a **trainee can raise a hand to stop the agent** and ask clarifying questions |
| Deloitte Frontline AI | Digital avatars and LLM agents (ACE, Omniverse, Riva, NIM) |
| Quantiphi | Lifelike digital avatars (Tokkio, ACE). Fine-tuned NIM deployments cut token spending |
| SoftServe Digital Concierge | ACE, Riva and **Audio2Face NIM**; Character Creator gives accurate speech and facial expressions |
| Infosys Cortex | NeMo, Riva and ACE for speech AI and digital humans |
| Accenture AI Refinery | Intent-driven journeys through digital humans or interaction agents |
*(Three Building Blocks)*

## Conversational patterns with several agents
- A single chat experience can be served by **several specialized agents**. Orchestration routes each query to the right skill and aggregates the responses, so the chat can troubleshoot issues end to end instead of only answering questions. *(Multi-Agent Systems)*
- Agents can **ask the user clarifying questions**, for example a bug-triage agent that reduces the effort of reviewing large volumes of bug reports. *(Multi-Agent Systems)*

## Showing the agent's work (NeMo Agent Toolkit)
- The toolkit's chat UI lets users interact with agents, **visualize output** and **debug workflows**. *(Agent Toolkit overview)*
- It keeps **chat history**, talks to the workflow over **HTTP or WebSocket**, and can show, hide or expand **intermediate steps**. `/chat/stream` is recommended for streaming intermediate results. *(Launching the UI)*

## Sources

- [Building Autonomous AI with NVIDIA Agentic NeMo](https://medium.com/@zbabar/building-autonomous-ai-with-nvidia-agentic-nemo-e2992ae58cea)
- [Three Building Blocks for Creating AI Virtual Assistants for Customer Service with an NVIDIA NIM Agent Blueprint](https://developer.nvidia.com/blog/three-building-blocks-for-creating-ai-virtual-assistants-for-customer-service-with-an-nvidia-nim-agent-blueprint/)
- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/)
- [NVIDIA Agent Intelligence Toolkit Overview](https://docs.nvidia.com/aiqtoolkit/latest/index.html) — listed under Domains 2, 3, 7 and 10; now the NeMo Agent Toolkit docs
- [Launching the NVIDIA Agent Intelligence Toolkit API Server and User Interface (1.1)](https://docs.nvidia.com/nemo/agent-toolkit/1.1/quick-start/launching-ui.html) — listed under Domain 3
