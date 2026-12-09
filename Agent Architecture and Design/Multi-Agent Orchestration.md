---
subtopic: "1.5"
domain: "1. Agent Architecture and Design"
exam_weight: "15%"
objective: "Orchestrate multi-agent workflows and coordination."
---

# Multi-Agent Orchestration

> **Sub-topic 1.5** · Orchestrate multi-agent workflows and coordination.

## What orchestration does
- AI agent orchestration lets agents or tools that would otherwise work alone **work toward a common goal**. It acts as the **control framework** for a multi-agent system. *(Multi-Agent Systems)*
- It supports dynamic problem-solving, better use of tools and data, reliability (fewer conflicts), **system access controls** (limiting what agents can do), and **information protection** (only authorized agents see sensitive data). *(Multi-Agent Systems)*

## Orchestration types
| Type | How it works | Advantages | Challenges | Example |
|---|---|---|---|---|
| Centralized | One supervisor agent coordinates tasks, data flow and decisions | Clear control, simple management, consistent decisions | Bottlenecks; less adaptable | CRM |
| Decentralized | Each agent acts autonomously and shares information | Flexible; suits dynamic environments | Needs sophisticated protocols; more complex | Drone swarm deliveries |
| Federated | Agent systems collaborate across organizations | Cross-system collaboration | Depends on interoperability and shared standards | Supply chains between firms |
| Hierarchical | Higher-level agents supervise lower-level ones | Balances flexibility and oversight | Cross-layer coordination; dependency delays | Layered industrial automation |
*(Multi-Agent Systems)*

## System of models and routing
- Using **one model for every agent** can create bottlenecks, raise costs and lower accuracy. Enterprises use a **system of models**: open specialized and proprietary models matched to task, risk, latency and cost. *(Multi-Agent Systems)*
- A **model router** with configurable policies sends each call to the best-fit model. Routing policies should keep improving for accuracy, speed, cost and reliability. *(Multi-Agent Systems)*

## Challenges and fixes
| Challenge | Fix |
|---|---|
| Duplicated or conflicting work | An orchestration layer (a central "command" agent or a hierarchy) that routes tasks, enforces **shared context**, and resolves conflicts before actions reach production |
| Poor observability; quality drift | Telemetry, tracing and evaluation on every step; **guardrail agents** that watch intermediate states and log decisions |
| Safety and governance | Dedicated **safety and policy agents**, **sandboxing** of risky actions, rules on which agent can do what |
| Cost at scale | Model routing with per-request tracking of cost, speed and resources |
*(Multi-Agent Systems)*

## Who orchestrates: an agent or a human?
- The **Global Agent** is the central orchestrator. It manages execution order, monitoring, error handling and deciding the next step. It can run a fixed sequence, choose tools dynamically through ReAct, or mix the two. *(Design Considerations)*
- In the financial crews, a **human expert is the orchestrator** rather than an agent. The expert assigns tasks by persona, helps agents fix errors, and suggests improvements. A **judge agent** (DeepSeek-R1, "Manager" role) reviews the other agents' work and advises the human. The reason given: a **1–10% chance** that output won't match expectations in sensitive financial modeling. *(arXiv:2502.05439)*
- The modeling crew is Data Extraction, EDA, Feature Engineering, Meta-Tuning, Model Training, Model Evaluation, Documentation Writer and Manager/Judge. The MRM crew is Documentation Compliance Checker, Model Replication, Conceptual Soundness, Outcome Analyzer, Documentation Writer and Manager/Judge. *(arXiv:2502.05439)*

## Event-driven orchestration (fraud detection)
- An orchestrated flow is **triggered by every transaction**, running in real time or in batch depending on risk. Benefits: every decision is traceable, **each agent scales independently**, agents can be swapped per region, the system keeps working if one agent fails, and analysts can step in. *(Catch Me If You Can)*

## Sources

- [What Are Multi-Agent Systems? | NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/multi-agent-systems/)
- [Design Considerations of Advanced Agentic AI for Real-World Applications](https://medium.com/@official.indrajit.kar/design-considerations-of-advanced-agentic-ai-for-real-world-applications-c5ef317ba1e1) — listed under Domain 2
- [Agentic AI: Towards Autonomous Artificial Intelligence Agents (arXiv:2502.05439)](https://arxiv.org/abs/2502.05439) — link resolves to the paper “Agentic AI Systems Applied to tasks in Financial Services: Modeling and model risk management crews”
- [Catch Me If You Can: A Multi-Agent Framework for Financial Fraud Detection](https://medium.com/@mariaprokofieva/catch-me-if-you-can-a-multi-agent-framework-for-financial-fraud-detection-03faa7caba7c)
