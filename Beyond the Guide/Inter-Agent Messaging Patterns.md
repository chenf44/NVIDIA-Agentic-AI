---
type: "beyond-the-guide"
related_subtopics: ["1.3", "1.5", "4.1"]
---

# Inter-Agent Messaging Patterns

> **Beyond the guide.** This note is NOT built from the study guide's readings. It fills a gap flagged in the notes below, using the sources listed at the end. Lines marked *(general knowledge)* are common practice with no single source; treat them with more care.

**Fills gaps in:** [1.3 Agent-to-Agent Communication](../Agent%20Architecture%20and%20Design/Agent-to-Agent%20Communication.md) · [1.5 Multi-Agent Orchestration](../Agent%20Architecture%20and%20Design/Multi-Agent%20Orchestration.md) · [4.1 Production-Scale Multi-Agent Deployment](../Deployment%20and%20Scaling/Production-Scale%20Multi-Agent%20Deployment.md)

## The four patterns exam questions compare

| Pattern | How it works | Reliability | Performance at scale | Verdict for multi-node agents |
|---|---|---|---|---|
| Direct point-to-point (TCP/HTTP between every pair) | Each agent calls the others directly | Low: no buffering or retry if the receiver is down | Connections grow with the square of the agent count | Only for a few agents |
| Centralized broker | One broker routes every message (often by topic) | Single point of failure | One machine becomes the bottleneck | The usual trap answer |
| **Distributed broker cluster / event streaming** | Agents publish events; a cluster of brokers routes and keeps copies | High: messages are retained and replicated | Load spread across brokers; senders don't wait | **Best balance** |
| Shared database with polling | Agents write rows and poll for new ones | Medium | Slow and wasteful polling | Avoid for real-time work |

*(general knowledge, summarising the trade-offs below)*

## What a broker gives you (publish-subscribe)
- Publishers send events to a broker without knowing who subscribes; the broker copies each message to every subscriber's channel. *(Azure pub/sub pattern)*
- **Decoupling and fault isolation:** the broker keeps messages while a receiver is offline, and one failing subscriber doesn't affect the publisher or the others. *(Azure pub/sub pattern)*
- **Responsiveness:** the sender publishes once and goes back to work. *(Azure pub/sub pattern)*

## What you must design for
- **Ordering** isn't guaranteed, so subscribers must cope with any arrival order. *(Azure pub/sub pattern)*
- **Delivery guarantees:** at-most-once can lose messages, at-least-once can duplicate them, exactly-once adds overhead. Make subscribers **idempotent** if the broker doesn't deduplicate. *(Azure pub/sub pattern)*
- **Poison messages** go to a dead-letter queue; put a **correlation ID** on every message for tracing; handle **backpressure** with flow control or competing consumers. *(Azure pub/sub pattern)*
- **When not to use it:** you need an immediate synchronous answer (use request-reply), strict ordering across consumers, or one atomic transaction across services (consider the Saga pattern). *(Azure pub/sub pattern)*

## Agent protocols: A2A and MCP
- **MCP** connects an agent to tools, APIs and data; **A2A** connects an agent to other agents. They are complementary. *(A2A home)*
- A2A concepts: an **Agent Card** (JSON metadata for discovery: endpoint, skills, auth), a **Task** (stateful unit of work), **Messages** made of **Parts**, and **Artifacts** (outputs). *(A2A key concepts)*
- Transport is JSON-RPC 2.0 over HTTP(S); streaming uses Server-Sent Events; long tasks can use push notifications to a client webhook. *(A2A key concepts)*
- A2A is governed by the Linux Foundation and licensed Apache 2.0. *(A2A home)*

## Exam angle
- "Multiple nodes" + "reliability **and** performance" → distributed, event-driven broker cluster.
- "Centralized" or "single" in an option → check for a single point of failure (see the centralized row in [1.5 Multi-Agent Orchestration](../Agent%20Architecture%20and%20Design/Multi-Agent%20Orchestration.md)).
- "Agent discovers and delegates to another vendor's agent" → A2A; "agent calls a tool or data source" → MCP.

## Sources

- [Publisher-Subscriber pattern (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber)
- [A2A Protocol (home)](https://a2a-protocol.org/latest/)
- [A2A Protocol: Key Concepts](https://a2a-protocol.org/latest/topics/key-concepts/)
